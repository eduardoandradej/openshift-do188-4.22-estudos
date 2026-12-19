# Desafio autoral — Capítulo 6: três defeitos plantados por você

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish troubleshooting-lab` |
| Onde | `workstation`, usuário `student` (o passo com `nsenter` usa `sudo`) |
| Recursos | Rede `estudo-net`, contêineres `estudo-*` |
| O que muda em relação ao lab | Você mesmo cria cada defeito, **prevê o sintoma** e só depois diagnostica com a ferramenta certa; inclui um contêiner que nunca chega a rodar e uma porta de depuração mal configurada |
| Lições relacionadas | [6.1](6.1-logs-e-solucao-de-problemas.md), [6.3](6.3-depuracao-remota.md) |

## Preparação

Imagens do registro do curso confirmadas no Capítulo 4 (`ubi9/python-312` no exemplo
de compilação em vários estágios, PDF p. 117; `nodejs-22-minimal` no exercício 4.2):

```bash
PY=registry.lab.example.com:8443/ubi9/python-312:latest
NODE=registry.lab.example.com:8443/ubi10/nodejs-22-minimal:10.0
podman network create estudo-net
```

## Enunciado

**Parte 1 — servidor com dois defeitos.** Crie `estudo-srv` na rede `estudo-net` com:

```bash
podman run -d --name estudo-srv --net estudo-net -p 127.0.0.1:9100:8000 "$PY" \
  python3 -u -m http.server 9000 --bind 127.0.0.1
```

Antes de testar, escreva: quais são os dois defeitos? Depois verifique e registre o
resultado (e o código de saída) de:

- a. `curl` do host em `127.0.0.1:9100`;
- b. um contêiner cliente efêmero na `estudo-net` acessando `http://estudo-srv:9000`;
- c. `curl` **de dentro** de `estudo-srv` em `127.0.0.1:9000`.

Confirme o diagnóstico com **três** fontes: os logs, `podman port` e as portas abertas
no namespace do contêiner. Corrija recriando o contêiner e repita a e b.

**Parte 2 — contêiner que nunca roda.** Crie `estudo-quebra` a partir de `$PY` com o
comando `/app/inexistente`. Preveja o estado, os logs e onde estará a causa. Encontre a
causa **sem** os logs.

**Parte 3 — porta de depuração.** Crie `estudo-dbg` a partir de `$NODE`, publicando
`127.0.0.1:9229:9229`, com `node --inspect -e "setInterval(()=>{},1000)"`. Preveja se
`curl -s http://127.0.0.1:9229/json/version` funciona. Diagnostique pelo log e corrija.

Limpe tudo no fim.

## Critérios de aceite

- [ ] Você nomeou os dois defeitos da Parte 1 **antes** de testar.
- [ ] a falha (rc 7 ou 56), b falha por conexão recusada, c funciona — e você explica cada resultado.
- [ ] O log mostra `127.0.0.1 port 9000`, `podman port` mostra `8000/tcp`, e o `ss` no namespace mostra `127.0.0.1:9000`.
- [ ] Depois da correção, a e b retornam a listagem de diretórios.
- [ ] `estudo-quebra` fica em `Created`, `podman logs` não mostra nada e `.State.Error` (ou `podman events`) aponta o executável inexistente.
- [ ] Na Parte 3, o log mostra `ws://127.0.0.1:9229` e o `curl` falha; após a correção, mostra `ws://0.0.0.0:9229` e o `curl` devolve um JSON.
- [ ] `podman ps -a --filter name=estudo-` e `podman network ls --filter name=estudo-` terminam vazios.

<details>
<summary>Pista 1</summary>

Compare três números: a porta do contêiner no `-p` (8000), a porta em que o servidor
escuta (9000) e o endereço de escuta (`127.0.0.1`). O mapeamento precisa apontar para a
porta real, e o servidor precisa escutar em `0.0.0.0`.

</details>

<details>
<summary>Pista 2</summary>

A imagem pode não ter `ss`. Use `sudo nsenter -n -t PID ss -pant`, com o PID de
`podman inspect estudo-srv --format '{{.State.Pid}}'`. Para o contêiner que nunca rodou,
`podman inspect --format '{{.State.Error}}'` e `podman events --filter container=... --stream=false`.

</details>

<details>
<summary>Pista 3</summary>

O Node.js aceita `--inspect=ENDEREÇO:PORTA`.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
# Parte 1 — testes com os defeitos
curl -s --max-time 3 http://127.0.0.1:9100; echo "a rc=$?"
# Saída esperada: rc diferente de 0 (7 ou 56): nada escuta na porta 8000 do contêiner.
podman run --rm --net estudo-net "$PY" curl -s --max-time 3 http://estudo-srv:9000; echo "b rc=$?"
# Saída esperada: rc=7 — o nome resolve, mas o servidor só aceita conexões do loopback.
podman exec estudo-srv curl -s --max-time 3 http://127.0.0.1:9000 | head -2; echo "c ok"
# Saída esperada: a listagem de diretórios — de dentro, o loopback funciona.

# Três fontes de diagnóstico
podman logs estudo-srv
# Serving HTTP on 127.0.0.1 port 9000 ...
podman port estudo-srv
# 8000/tcp -> 127.0.0.1:9100
sudo nsenter -n -t "$(podman inspect estudo-srv --format '{{.State.Pid}}')" ss -pant
# LISTEN ... 127.0.0.1:9000 ... python3

# Correção: porta real no mapeamento e escuta em todas as interfaces
podman rm -f estudo-srv
podman run -d --name estudo-srv --net estudo-net -p 127.0.0.1:9100:9000 "$PY" \
  python3 -u -m http.server 9000 --bind 0.0.0.0
curl -s http://127.0.0.1:9100 | head -2
podman run --rm --net estudo-net "$PY" curl -s http://estudo-srv:9000 | head -2

# Parte 2 — sem execução, sem logs
podman run -d --name estudo-quebra "$PY" /app/inexistente; echo "run rc=$?"
podman ps -a --filter name=estudo-quebra --format '{{.Names}} {{.Status}}'
# estudo-quebra Created
podman logs estudo-quebra
# (nada)
podman inspect estudo-quebra --format 'exit={{.State.ExitCode}} erro={{.State.Error}}'
# erro=... executable file not found ... (o texto exato depende do runtime)
podman events --filter container=estudo-quebra --since 10m --stream=false

# Parte 3 — depurador preso ao loopback
podman run -d --name estudo-dbg -p 127.0.0.1:9229:9229 "$NODE" \
  node --inspect -e "setInterval(()=>{},1000)"
podman logs estudo-dbg | head -1
# Debugger listening on ws://127.0.0.1:9229/...
curl -s --max-time 3 http://127.0.0.1:9229/json/version; echo "rc=$?"
# rc diferente de 0
podman rm -f estudo-dbg
podman run -d --name estudo-dbg -p 127.0.0.1:9229:9229 "$NODE" \
  node --inspect=0.0.0.0:9229 -e "setInterval(()=>{},1000)"
podman logs estudo-dbg | head -1
# Debugger listening on ws://0.0.0.0:9229/...
curl -s http://127.0.0.1:9229/json/version
# JSON com "Browser": "node.js/v22..."

# Limpeza
podman rm -f estudo-srv estudo-quebra estudo-dbg
podman network rm estudo-net
```

Explicação:

- **a** falhou na **porta**: o `-p` apontava para 8000, e o servidor escutava em 9000.
- **b** falhou no **endereço de escuta**: o DNS resolveu `estudo-srv`, mas o servidor
  só aceitava conexões de `127.0.0.1` dentro do próprio contêiner.
- **c** funcionou porque estava dentro do mesmo namespace de rede.
- Um contêiner que nunca executou não tem logs; a causa fica no estado do contêiner e
  nos eventos do Podman.
- O depurador do Node.js tem o mesmo problema do servidor da Parte 1: por padrão escuta
  no loopback.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3 (runtime `runc`); `docker.io/library/python:3.12-alpine` (com `wget` no lugar de `curl` no cliente) e `docker.io/library/node:22-alpine` | ✅ a rc 7; b conexão recusada; c OK; log `127.0.0.1 port 9000` (com `-u`); `podman port` 8000/tcp; `ss` via `nsenter` com `127.0.0.1:9000`; tudo OK após a correção; `estudo-quebra` em `Created`, sem logs, `.State.Error` com o executável inexistente e evento `create`; depurador em `ws://127.0.0.1:9229` com `curl` rc 7 e, corrigido, JSON da versão |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: as imagens `ubi9/python-312:latest` (presença de `curl`) e
`nodejs-22-minimal:10.0` do curso; o texto de erro do `crun`; o código de saída do `curl`
no modo `pasta` (pode ser 56 em vez de 7); o `nsenter` com `sudo` num contêiner sem raiz.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
