# Resumo — Capítulo 7

Síntese autoral para revisão rápida. Correspondência oficial: seção 7.6 (PDF p. 231).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 7.1 | Um `compose.yaml` declara serviços, redes e volumes; o `podman-compose` cria tudo com nomes previsíveis, isola por rede e serve para desenvolvimento e testes, não para produção |
| 7.3 | Versione o `compose.yaml` com o aplicativo: banco com scripts de carga, ferramenta de administração com `depends_on` e servidores simulados montados do repositório dão um ambiente reproduzível com um único comando |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 7))
    compose.yaml
      services
      networks
      volumes
      configs secrets
      version obsoleta
    Ciclo de vida
      up -d
      ps logs exec
      stop start
      down
      down -v
    Nomes
      PROJETO_default
      PROJETO_SERVIÇO_1
      name e container_name
    Redes
      padrão com DNS
      isolamento por rede
    Ambiente de dev
      scripts de carga
      depends_on
      servidor simulado
      sem daemon
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman-compose up -d` | Criar e iniciar tudo em segundo plano |
| `podman-compose up -d --force-recreate` | Recriar os contêineres |
| `podman-compose ps` / `logs -f` | Estado e logs do projeto |
| `podman-compose exec SERVIÇO cmd` | Executar no contêiner do serviço |
| `podman-compose stop` / `start` | Parar e retomar mantendo tudo |
| `podman-compose down` / `down -v` | Remover contêineres / e volumes do arquivo |
| `podman ps -a --filter label=io.podman.compose.project=P` | Contêineres de um projeto |

## Alertas

- ⚠️ Indentação muda o significado do YAML.
- ⚠️ `depends_on` não espera o serviço ficar pronto.
- ⚠️ Alterar o arquivo não altera contêineres em execução: recrie.
- ⚠️ `down -v` apaga os dados dos volumes declarados.

## Próximo passo

[Capítulo 8 — Orquestração de contêineres com o OpenShift e o Kubernetes](../08-orquestracao-openshift-kubernetes/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 8 →](../08-orquestracao-openshift-kubernetes/README.md)
