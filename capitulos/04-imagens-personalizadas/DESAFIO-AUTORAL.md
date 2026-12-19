# Desafio autoral — Capítulo 4: imagem de relatório em dois estágios

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish custom-lab` |
| Onde | `workstation`, usuário `student` |
| Recursos | Diretório `~/estudo-cap4`, imagens `localhost/estudo-relatorio:*`, segredo `estudo-token`, contêiner `estudo-r` |
| O que muda em relação ao lab | Em vez de completar um Containerfile, você escreve um do zero; a versão vem de um argumento de build; e você mede o efeito de cache, argumentos, variáveis, segredos e mapeamento de usuário |
| Lições relacionadas | [4.1](4.1-containerfiles-basicos.md), [4.3](4.3-instrucoes-avancadas.md), [4.5](4.5-podman-sem-raiz.md) |

## Preparação

```bash
BUILDER=registry.lab.example.com:8443/ubi10/ubi:10.0
FINAL=registry.lab.example.com:8443/ubi9/ubi-minimal:9.5
```

## Enunciado

**Aplicativo** (crie exatamente assim):

```bash
mkdir -p ~/estudo-cap4 && cd ~/estudo-cap4
cat > relatorio.sh <<'EOF'
#!/bin/sh
echo "versao=${APP_VERSION:-indefinida}"
echo "uid=$(id -u)"
echo "args=$*"
if [ -n "$TOKEN" ]; then echo "token=definido (${#TOKEN} caracteres)"; else echo "token=ausente"; fi
cat /app/build-info.txt
EOF
```

**Tarefa**: escreva `~/estudo-cap4/Containerfile` que atenda a todos os requisitos.

1. Argumento de build `APP_VERSION`, com padrão `1.0`.
2. Estágio `builder` a partir de `$BUILDER` que gera `/out/build-info.txt` com a versão e o horário da build (`date -u +%H:%M:%S`).
3. Estágio final a partir de `$FINAL`, com diretório de trabalho `/app`, contendo `build-info.txt` (copiado do `builder`) e `relatorio.sh`.
4. `APP_VERSION` disponível na execução, com o valor usado na build.
5. Processo roda como UID `1001`.
6. `podman run IMAGEM` executa o relatório com o argumento `padrao`; `podman run IMAGEM x y` executa o **mesmo** relatório com os argumentos `x y`.

Depois de construir `localhost/estudo-relatorio:1.0`, escreva a previsão de cada item e só então verifique:

- a. a saída de `podman run --rm` sem argumentos, e com os argumentos `extra um`;
- b. a saída com `-e APP_VERSION=3.0`;
- c. a saída com `--entrypoint id`;
- d. se `/out` existe na imagem final;
- e. recompilando sem mudar nada: quais passos dizem `Using cache`, e se o horário em `build-info.txt` muda;
- f. acrescentando uma linha no fim de `relatorio.sh` e recompilando: a partir de qual passo o cache deixa de valer, e se o horário muda;
- g. compilando `localhost/estudo-relatorio:2.0` com `--build-arg APP_VERSION=2.0`: a versão e o horário;
- h. criando o segredo `estudo-token` e rodando com ele como variável `TOKEN`: o que o relatório mostra, e se o segredo aparece em `.Config.Env`;
- i. com um contêiner `estudo-r` dessa imagem em execução (use `--entrypoint sleep` e o argumento `infinity`): o `HUSER` e o `USER` em `podman top`. Calcule o `HUSER` esperado a partir de `/etc/subuid` antes de rodar.

Limpe tudo no fim: contêineres `estudo-*`, imagens `estudo-relatorio`, o segredo e o diretório.

## Critérios de aceite

- [ ] Sem argumentos aparece `args=padrao`; com `extra um` aparece `args=extra um`, e as demais linhas continuam lá (o relatório rodou nos dois casos).
- [ ] `-e APP_VERSION=3.0` muda `versao`, mas não a linha de `build-info.txt`.
- [ ] `--entrypoint id` mostra `uid=1001`.
- [ ] `/out` não existe na imagem final.
- [ ] Em e, todos os passos usam cache e o horário não muda; em f, o cache cai a partir da cópia de `relatorio.sh` e o horário continua o mesmo; em g, versão e horário mudam.
- [ ] Em h, o relatório mostra `token=definido (N caracteres)` e `.Config.Env` não contém o segredo.
- [ ] Em i, `USER` é `1001` e `HUSER` bate com o seu cálculo.
- [ ] Você explica, com suas palavras, de onde veio cada valor de `versao` e por que o horário só mudou em g.

<details>
<summary>Pista 1</summary>

Requisito 6 é a combinação de `ENTRYPOINT` (o que sempre roda) com `CMD` (o argumento padrão). Use a forma de array nos dois, chamando o script por `/bin/sh` para não depender do bit de execução.

</details>

<details>
<summary>Pista 2</summary>

Declare `ARG APP_VERSION=1.0` antes do primeiro `FROM` e repita `ARG APP_VERSION` dentro de **cada** estágio que usa a variável. No estágio final, copie para um `ENV`.

</details>

<details>
<summary>Pista 3</summary>

Ordem no estágio final: `ARG`, `ENV`, `WORKDIR`, `COPY --from=builder`, `COPY` do script, `USER`, `ENTRYPOINT`, `CMD`. O horário só muda quando o `RUN` do `builder` é refeito, e ele só é refeito quando algo **daquele estágio** muda.

</details>

<details>
<summary>Resolução comentada</summary>

Containerfile:

```dockerfile
ARG APP_VERSION=1.0

FROM registry.lab.example.com:8443/ubi10/ubi:10.0 AS builder
ARG APP_VERSION
RUN mkdir /out && \
    echo "build ${APP_VERSION} gerado as $(date -u +%H:%M:%S)" > /out/build-info.txt

FROM registry.lab.example.com:8443/ubi9/ubi-minimal:9.5
ARG APP_VERSION
ENV APP_VERSION=${APP_VERSION}
WORKDIR /app
COPY --from=builder /out/build-info.txt .
COPY relatorio.sh .
USER 1001
ENTRYPOINT ["/bin/sh", "/app/relatorio.sh"]
CMD ["padrao"]
```

Verificação:

```bash
cd ~/estudo-cap4
podman build -t localhost/estudo-relatorio:1.0 .

# a. CMD é o argumento padrão; argumentos do run trocam só o CMD
podman run --rm localhost/estudo-relatorio:1.0
podman run --rm localhost/estudo-relatorio:1.0 extra um

# b. ENV da imagem sobrescrito na execução; build-info.txt não muda
podman run --rm -e APP_VERSION=3.0 localhost/estudo-relatorio:1.0

# c. Trocar o ENTRYPOINT para depurar
podman run --rm --entrypoint id localhost/estudo-relatorio:1.0
# Saída esperada: uid=1001 ...

# d. O estágio builder não está na imagem final
podman run --rm --entrypoint ls localhost/estudo-relatorio:1.0 /out; echo "rc=$?"
# Saída esperada: No such file or directory, rc diferente de 0

# e. Nada mudou: tudo em cache, mesmo horário
podman build -t localhost/estudo-relatorio:1.0 . | grep -E 'STEP|Using cache'
podman run --rm localhost/estudo-relatorio:1.0 | tail -1

# f. Muda só o script: o builder continua em cache
echo 'echo "fim"' >> relatorio.sh
podman build -t localhost/estudo-relatorio:1.0 . | grep -E 'STEP|Using cache'
# Saída esperada: "Using cache" até o COPY --from; o COPY relatorio.sh e os seguintes sem cache
podman run --rm localhost/estudo-relatorio:1.0 | tail -2
# Saída esperada: o mesmo horário de antes e a linha "fim"

# g. Outro valor de ARG refaz o RUN do builder
podman build --build-arg APP_VERSION=2.0 -t localhost/estudo-relatorio:2.0 .
podman run --rm localhost/estudo-relatorio:2.0
# Saída esperada: versao=2.0 e "build 2.0 gerado as" com horário novo

# h. Segredo só na execução
printf 'token-de-estudo' | podman secret create estudo-token -
podman run --rm --secret estudo-token,type=env,target=TOKEN localhost/estudo-relatorio:1.0 | grep token
podman image inspect localhost/estudo-relatorio:1.0 --format '{{.Config.Env}}'
# Saída esperada: token=definido (15 caracteres); Env sem TOKEN

# i. Mapeamento de usuário sem raiz
grep "^$(whoami):" /etc/subuid
# Com student:100000:65536, o esperado é 100000 + 1001 - 1 = 101000
podman run -d --name estudo-r --entrypoint sleep localhost/estudo-relatorio:1.0 infinity
podman top estudo-r huser user
# Saída esperada: HUSER 101000 (ou o valor do seu cálculo), USER 1001

# Limpeza
podman rm -f -t 0 estudo-r
podman rmi localhost/estudo-relatorio:1.0 localhost/estudo-relatorio:2.0
podman image prune -f
podman secret rm estudo-token
cd ~ && rm -rf ~/estudo-cap4
```

Explicação:

- `versao` vem do `ENV`, que recebeu o `ARG` na build; `-e` na execução tem prioridade sobre o `ENV`. A linha de `build-info.txt` foi escrita na build e não muda na execução.
- O horário só mudou em g porque só ali o `RUN` do estágio `builder` teve uma entrada diferente (o valor do `ARG`). Em f, a mudança estava no estágio final, depois do `COPY --from`.
- `/out` não existe porque o estágio final só recebeu o arquivo copiado, não o sistema de arquivos do `builder`.
- O segredo entra como variável apenas no contêiner; a imagem não o conhece.
- `USER 1001` dentro do contêiner corresponde a um UID do intervalo subordinado no host, não ao seu usuário; só o root do contêiner é mapeado para você.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3; `docker.io/redhat/ubi9-minimal` nos dois estágios | ✅ `args=padrao` e `args=extra um`; `-e` sobrescrevendo o `ENV`; `--entrypoint id` com `uid=1001`; `/out` ausente; cache total sem mudanças; cache invalidado a partir de `COPY relatorio.sh` com horário preservado; versão e horário novos com `--build-arg`; segredo como variável fora de `.Config.Env`; e a armadilha do `ARG` não repetido no estágio (`APP_VERSION=` vazio) |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: as imagens `ubi10/ubi:10.0` e `ubi9/ubi-minimal:9.5` do registro do
curso, e o item i (`podman top` com `HUSER`), que depende do modo sem raiz e do
`/etc/subuid` da `workstation`.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
