# Desafio autoral — Capítulo 8: do YAML gerado à rota, com dois defeitos no caminho

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish openshift-lab` |
| Onde | `workstation`, usuário `student`, logado no cluster com o usuário de desenvolvedor do curso |
| Recursos | Projeto `estudo-cap8`, objetos `estudo-*`, diretório `~/estudo-cap8` |
| O que muda em relação ao lab | Você gera e edita o YAML de uma implantação, **planta** um erro de rótulos e um erro de porta, prevê os sintomas, diagnostica com `oc describe` e um pod cliente, e prova o loop de controle |
| Lições relacionadas | [8.1](8.1-implantacao-de-aplicativos-no-openshift.md), [8.3](8.3-aplicativos-com-varios-pods.md) |

## Preparação

```bash
oc login -u developer https://api.lab.example.com:6443
# a senha é a do enunciado dos exercícios do capítulo
oc new-project estudo-cap8
mkdir -p ~/estudo-cap8 && cd ~/estudo-cap8
IMG=registry.lab.example.com:8443/ubi9/python-312:latest
```

> Se o usuário não puder criar projetos, faça o desafio num projeto que o `lab start`
> de um exercício deste capítulo criou, **antes** do `lab finish`, e apague apenas os
> objetos `estudo-*` no fim.

## Enunciado

1. **YAML gerado.** Gere (sem criar) o YAML de uma implantação `estudo-web` com a imagem
   `$IMG`, porta 8000 e 2 réplicas, salvando em `web.yaml`. Acrescente ao contêiner o
   comando `python3 -m http.server 8000`. Crie a implantação a partir do arquivo.
2. **Defeito de rótulo.** Copie `web.yaml` para `quebrado.yaml`, troque o nome para
   `estudo-quebrado` e altere **só** o rótulo do template para `app: estudo-wb`. Preveja
   o resultado de criá-lo e confirme.
3. **Defeito de porta.** Exponha `estudo-web` com um Service na porta 8000, mas com
   `targetPort` **8080**. Preveja o que `oc describe svc` mostra e o que um pod cliente
   recebe ao chamar `http://estudo-web:8000`. Depois corrija.
4. **Rota.** Exponha o Service para fora do cluster e acesse pelo `curl`.
5. **Loop de controle.** Exclua um dos pods e observe. Depois passe para 3 réplicas.
6. Limpe tudo.

## Critérios de aceite

- [ ] `web.yaml` tem `app: estudo-web` no Deployment, no `selector` e no template, e o `command` no contêiner.
- [ ] `oc get pod -l app=estudo-web` mostra 2 pods `Running`.
- [ ] `quebrado.yaml` é **recusado** com mensagem de que o `selector` não corresponde aos rótulos do template.
- [ ] Com `targetPort` 8080: Endpoints com IPs `:8080` e o cliente recebe *connection refused*; corrigido: Endpoints `:8000` e o cliente imprime `200`.
- [ ] `oc get route` mostra `estudo-web-estudo-cap8.apps.lab.example.com` e o `curl` devolve a listagem de diretórios.
- [ ] Um pod excluído é substituído por outro com nome diferente; com 3 réplicas, há 3 pods.
- [ ] Nada `estudo-*` resta (ou o projeto foi excluído).

<details>
<summary>Pista 1</summary>

`oc create deployment ... --dry-run=client -o yaml > web.yaml`. O `command` é uma lista
no mesmo nível de `image:` e `ports:` do contêiner.

</details>

<details>
<summary>Pista 2</summary>

`oc expose deployment` aceita `--port` e `--target-port`. Para o cliente, um pod de vida
curta: `oc run ... --restart=Never --command -- python3 -c "..."` e depois `oc logs`.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
# 1. YAML gerado e editado
oc create deployment estudo-web --image="$IMG" --port=8000 --replicas=2 \
  --dry-run=client -o yaml > web.yaml
```

Trecho de `web.yaml` depois da edição (o nome do contêiner vem da imagem):

```yaml
    spec:
      containers:
      - image: registry.lab.example.com:8443/ubi9/python-312:latest
        name: python-312
        command: ["python3", "-m", "http.server", "8000"]
        ports:
        - containerPort: 8000
```

```bash
oc create -f web.yaml
oc get pod -l app=estudo-web
# 2 pods Running

# 2. Defeito de rótulo
sed -e 's/name: estudo-web/name: estudo-quebrado/' web.yaml > quebrado.yaml
# edite à mão: em spec.template.metadata.labels, app: estudo-wb
oc create -f quebrado.yaml
# The Deployment "estudo-quebrado" is invalid: ... `selector` does not match template `labels`

# 3. Defeito de porta
oc expose deployment estudo-web --port=8000 --target-port=8080
oc describe svc estudo-web | grep -E 'Selector|TargetPort|Endpoints'
# TargetPort: 8080/TCP — Endpoints: IP1:8080,IP2:8080 (o selector está certo; a porta não)
oc run estudo-cliente --image="$IMG" --restart=Never --command -- \
  python3 -c "import urllib.request as u; print(u.urlopen('http://estudo-web:8000', timeout=5).status)"
oc logs estudo-cliente
# ... Connection refused
oc delete pod estudo-cliente
oc delete svc estudo-web
oc expose deployment estudo-web            # usa a containerPort 8000 nas duas pontas
oc describe svc estudo-web | grep Endpoints
oc run estudo-cliente --image="$IMG" --restart=Never --command -- \
  python3 -c "import urllib.request as u; print(u.urlopen('http://estudo-web:8000', timeout=5).status)"
oc logs estudo-cliente
# 200

# 4. Rota
oc expose service estudo-web
oc get route estudo-web
curl -s http://estudo-web-estudo-cap8.apps.lab.example.com | head -5

# 5. Loop de controle
oc get pod -l app=estudo-web
oc delete pod "$(oc get pod -l app=estudo-web -o name | head -1 | cut -d/ -f2)"
oc get pod -l app=estudo-web
# um pod novo, com outro sufixo, já foi criado
oc scale deployment estudo-web --replicas=3
oc get pod -l app=estudo-web

# 6. Limpeza
oc delete project estudo-cap8
# ou, num projeto do curso: oc delete all -l app=estudo-web && oc delete pod estudo-cliente
```

Explicação:

- O gerador põe o mesmo rótulo nas três posições; quebrar **uma** delas torna o
  Deployment inválido antes mesmo de existir — o API server recusa.
- Um Service com `selector` certo e `targetPort` errado **tem** Endpoints: o sintoma
  é conexão recusada, não "sem destino". Endpoints vazios apontariam para o `selector`.
- O pod cliente faz o papel do "contêiner na mesma rede" do capítulo 6: só de dentro do
  cluster o nome do Service resolve.
- Excluir um pod não reduz as réplicas: o controlador recria. `oc scale` (📘 comando não
  mostrado no capítulo) muda o estado desejado.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | `kubectl` 1.38 (só geradores, sem cluster); Podman 4.9.3 `kube play` com `docker.io/library/python:3.12-alpine` | ✅ o YAML gerado tem `app: estudo-web` nas três posições e nomeia o contêiner pela imagem; o Deployment editado com `command` subiu no `podman kube play` (que limitou a 1 réplica) e respondeu `200` na porta 8000; o gerador de Service produz `selector` `app: estudo-web` e o `targetPort` informado |
| Laboratório oficial (OpenShift 4.22) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: nenhum comando contra um cluster real (um cluster `kind` local não
inicializou neste ambiente). Em especial: permissão do usuário para `oc new-project`,
o texto exato das mensagens, o nome do contêiner gerado pelo `oc`, o comportamento da
imagem `ubi9/python-312` com UID aleatório e o nome de host da rota.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
