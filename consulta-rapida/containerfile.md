# Containerfile — consulta rápida

Lições: [4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md) ·
[4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) ·
[4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md)

## Instruções

| Instrução | Quando age | Efeito em uma linha |
|-----------|-----------|---------------------|
| `FROM I [AS nome]` | Build | Base do estágio |
| `ARG N[=padrão]` | Build | Variável só de build (`--build-arg`) |
| `ENV N=v` | Build e execução | Variável gravada na imagem |
| `WORKDIR /dir` | Build e execução | Diretório de trabalho (cria se preciso) |
| `COPY [--from=est] [--chown=u] src dst` | Build | Copia do contexto ou de outro estágio |
| `ADD src dst` | Build | Como `COPY`, + URL e extração de `tar` |
| `RUN cmd` | Build | Executa e grava camada |
| `USER u` | Build e execução | Usuário das próximas instruções e do processo |
| `EXPOSE p` | Metadado | Documenta porta (não publica) |
| `LABEL k=v` | Metadado | Rótulo (não é variável) |
| `VOLUME /dir` | Execução | Volume anônimo por contêiner |
| `ENTRYPOINT [...]` | Execução | Executável fixo |
| `CMD [...]` | Execução | Comando ou argumentos padrão |

## `ENTRYPOINT` × `CMD`

| Containerfile | `run img` | `run img A B` |
|---------------|-----------|---------------|
| `CMD ["x","y"]` | `x y` | `A B` |
| `ENTRYPOINT ["x","y"]` | `x y` | `x y A B` |
| `ENTRYPOINT ["x"]` + `CMD ["y"]` | `x y` | `x A B` |

Forma texto (`CMD x $VAR`) = `/bin/sh -c`; em `ENTRYPOINT`, ignora argumentos do `run`.

## Modelo: dois estágios, usuário comum, versão parametrizada

```dockerfile
ARG VERSAO=1.0

FROM registry.access.redhat.com/ubi9/ubi AS builder
# repetir o ARG dentro de cada estágio que o usa
ARG VERSAO
RUN mkdir /out && echo "v${VERSAO}" > /out/versao.txt

FROM registry.access.redhat.com/ubi9/ubi-minimal
ARG VERSAO
# ENV leva o valor da build para a execução
ENV VERSAO=${VERSAO}
WORKDIR /app
COPY --from=builder /out/versao.txt .
COPY app.sh .
USER 1001
ENTRYPOINT ["/bin/sh", "/app/app.sh"]
CMD ["padrao"]
```

## Ordem amiga do cache

```dockerfile
# 1. o que muda pouco
COPY package.json package-lock.json ./
# 2. reaproveitado enquanto as dependências não mudam
RUN npm install
# 3. o que muda sempre
COPY . .
```

## Erros frequentes

| Sintoma | Causa |
|---------|-------|
| Variável vazia na imagem | `ARG` não repetido no estágio, ou sem `ENV` |
| Serviço inacessível | Só `EXPOSE`, sem `-p` |
| "permission denied" no `RUN` | Instrução depois de `USER` não root |
| Argumentos ignorados | `ENTRYPOINT` em forma de texto |
| Senha visível no `inspect` | Senha em `ENV`/`ARG`; use `podman secret` |
| `COPY` não acha o arquivo | Arquivo fora do contexto de build |

---
[Índice geral](../README.md)
