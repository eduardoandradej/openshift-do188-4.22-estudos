# Resumo — Capítulo 1

Síntese autoral para revisão rápida. Correspondência oficial: seção 1.5 (PDF p. 24).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 1.1 | Contêiner é um processo do host isolado por namespaces e cgroups, criado de uma imagem imutável em camadas com uma camada gravável própria e efêmera; é menor e mais portável que uma VM |
| 1.3 | O Kubernetes orquestra pods em vários nós (DNS de serviço, escala, autorrecuperação, rollout, config/segredos, Operators); o OpenShift acrescenta fluxo de dev com S2I, rotas, métricas/logs e interface unificada |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 1))
    Contêiner
      processo do host
      namespaces e cgroups
      camadas imutáveis
      camada gravável efêmera
      OCI image-spec e runtime-spec
    VM
      hipervisor
      kernel próprio
      gigabytes
    Kubernetes
      pod
      DNS de serviço
      escala horizontal
      autorrecuperação
      rollout e rollback
      config e segredos
      Operators
    OpenShift
      registro + CI/CD + S2I
      rotas
      métricas e logs
      interface unificada
```

## Comandos usados para observar os conceitos

| Comando | Para quê |
|---------|----------|
| `podman run -d --name <n> <img> sleep infinity` | Manter um contêiner vivo para observá-lo |
| `podman exec <n> <cmd>` | Rodar um comando dentro do contêiner |
| `podman diff <n>` | Ver o que a camada gravável mudou |
| `podman inspect <n> --format '{{.State.Pid}}'` | PID do contêiner visto pelo host |
| `podman stop -t 0` / `podman rm -f -t 0` | Parar ou remover sem esperar 10 s |

## Alertas

- ⚠️ `stop` preserva a camada gravável; `rm` a destrói; `run` sempre cria contêiner **novo**.
- ⚠️ Mesmo kernel dentro e fora: o `/etc/os-release` diferente não indica outro kernel.
- ⚠️ OpenShift **é** Kubernetes com recursos a mais; não são excludentes.

## Próximo passo

[Capítulo 2 — Noções básicas do Podman](../02-nocoes-basicas-do-podman/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 2 →](../02-nocoes-basicas-do-podman/README.md)
