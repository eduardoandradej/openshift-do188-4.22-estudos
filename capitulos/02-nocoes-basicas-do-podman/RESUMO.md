# Resumo — Capítulo 2

Síntese autoral para revisão rápida. Correspondência oficial: seção 2.12 (PDF p. 69).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 2.1 | O Podman, sem daemon, baixa imagens e cria contêineres com `run`; o contêiner vive enquanto o processo principal vive |
| 2.3 | Contêineres se falam pela mesma rede do Podman; redes criadas têm DNS, a padrão não; sem raiz e sem `--net` o modo é `pasta` |
| 2.5 | `-p [IP:]HOST:CONT` deixa o host alcançar o serviço; `podman port` lista; `curl -4` evita o reset do IPv6 |
| 2.7 | `exec` roda processos novos no contêiner vivo e `cp` troca arquivos; tudo fica na camada efêmera do contêiner |
| 2.9 | `stop` (SIGTERM→SIGKILL), `kill`, `pause`, `restart`, `rm`; Quadlets transformam contêineres em serviços do systemd |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 2))
    Criar
      pull / images
      run --name --rm -d -e -p
      ps / ps -a / --format
    Redes
      network create/ls/inspect/rm
      DNS só em redes criadas
      pasta sem --net
      connect / isolate
    Portas
      -p HOST:CONT
      127.0.0.1 só loopback
      podman port --all
      curl -4
    Acesso
      exec -it -e -l
      cp CONT:caminho
    Ciclo de vida
      stop --time / kill
      pause / restart / start
      rm -f / --all
      Quadlets e linger
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman run -d --name N -e V=x -p H:C --net R IMG` | Criar e iniciar contêiner completo |
| `podman ps -a --format '{{.Names}} {{.Status}}'` | Listar todos, com campos escolhidos |
| `podman network create R` / `inspect R` | Rede com DNS / conferir `dns_enabled` |
| `podman network connect R C` | Segunda rede sem recriar (só fora de `pasta`) |
| `podman port C` / `--all` | Mapeamentos de porta |
| `podman inspect C -f '{{(index .NetworkSettings.Networks "r-1").IPAddress}}'` | IP numa rede com hífen |
| `podman exec -it C /bin/bash` | Shell no contêiner |
| `podman cp C:/a .` / `podman cp a C:/b` | Copiar do / para o contêiner |
| `podman stop --time N C` / `kill C` | Parar com cortesia / forçar |
| `podman inspect C -f '{{.State.Status}}'` | Estado atual |
| `podman rm -f C` / `rm --all` | Remover |
| `systemctl --user daemon-reload` | Gerar serviços a partir de Quadlets |

## Alertas

- ⚠️ Rede padrão `podman` **sem DNS**.
- ⚠️ Contêiner em `pasta` não aceita `network connect`: recrie com `--net`.
- ⚠️ `-p` é **host primeiro**.
- ⚠️ `exec -e` não muda o ambiente do aplicativo.
- ⚠️ Parar ≠ remover.

## Próximo passo

[Capítulo 3 — Imagens de contêiner](../03-imagens-de-conteiner/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 3 →](../03-imagens-de-conteiner/README.md)
