# Resumo — Capítulo 4

Síntese autoral para revisão rápida. Correspondência oficial: seção 4.8 (PDF p. 139).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 4.1 | Containerfile = receita; a base (UBI standard/init/minimal/micro ou com runtime) define o ponto de partida; `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `USER`, `EXPOSE`, `LABEL` montam camadas e metadados |
| 4.3 | `ARG` (build) × `ENV` (execução), `VOLUME`, `ENTRYPOINT` (fixo) + `CMD` (padrão substituível), segredos fora da imagem, vários estágios para imagem enxuta e ordem de instruções para aproveitar o cache |
| 4.5 | Sem raiz = processo e runtime sem root do host; o root do contêiner é você, os demais UIDs vêm de `/etc/subuid`; sem intervalos, `usermod` + `podman system migrate` |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 4))
    Base
      UBI standard init minimal micro
      imagens com runtime
    Instruções
      FROM WORKDIR COPY ADD RUN
      ENV USER EXPOSE LABEL
      VOLUME anônimo
    Execução
      ENTRYPOINT fixo
      CMD substituível
      array x texto
      --entrypoint
    Build
      ARG e --build-arg
      ARG repetido no estágio
      vários estágios COPY --from
      cache e ordem
      squash e image tree
    Segredos
      secret create ls rm
      /run/secrets
      type=env target
    Sem raiz
      subuid subgid
      podman top huser user
      usermod + system migrate
      portas < 1024
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman build -t REF [-f ARQ] CONTEXTO` | Construir imagem |
| `podman build --build-arg N=v` | Valor de `ARG` |
| `podman build --squash` / `--squash-all` | Juntar camadas |
| `podman image tree REF` | Ver camadas |
| `podman image inspect REF --format '{{.Config.Entrypoint}} {{.Config.Cmd}} {{.Config.Env}}'` | O que a imagem executa e com que ambiente |
| `podman run --entrypoint X REF` | Trocar o executável |
| `podman secret create N -` / `ls` / `rm` | Gerenciar segredos |
| `podman run --secret N,type=env,target=V` | Segredo como variável |
| `podman volume ls` / `prune` | Volumes, inclusive anônimos |
| `podman top C huser user` | Mapeamento de usuários |
| `podman system migrate` | Aplicar novos intervalos de subuid/subgid |

## Alertas

- ⚠️ `EXPOSE` não publica porta.
- ⚠️ `ARG` global precisa ser repetido em cada estágio; senão, fica vazio sem erro.
- ⚠️ `ENTRYPOINT` em forma de texto ignora argumentos do `run`.
- ⚠️ Nada de senhas em `ENV`/`ARG`.
- ⚠️ Restaure `/etc/subuid` e `/etc/subgid` depois do exercício 4.6.

## Próximo passo

[Capítulo 5 — Como tornar dados persistentes](../05-persistencia-de-dados/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 5 →](../05-persistencia-de-dados/README.md)
