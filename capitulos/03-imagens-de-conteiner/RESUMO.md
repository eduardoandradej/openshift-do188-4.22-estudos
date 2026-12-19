# Resumo — Capítulo 3

Síntese autoral para revisão rápida. Correspondência oficial: seção 3.6 (PDF p. 95).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 3.1 | Imagens vêm de registros e são identificadas por `REGISTRO/ORG/REPO:TAG` e digest; nomes curtos dependem de `registries.conf`; `login` grava base64 no `auth.json`; Skopeo inspeciona e copia remotamente |
| 3.3 | Localmente você compila, marca (mesmo ID), envia ao registro do nome, inspeciona `.Config`, remove referências (só apaga na última) e faz backup por `save`/`load` (imagem) ou `export`/`import` (contêiner) |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 3))
    Registros
      Quay.io, Red Hat, Docker Hub
      access.redhat.com sem login
      registry.redhat.io com login
      UBI redistribuível
    Referência
      registro/org/repo:tag
      latest é móvel
      digest = conteúdo
      registries.conf
    Credenciais
      podman login/logout
      auth.json base64
    Skopeo
      inspect docker://
      copy docker:// dir:
    Local
      build tag push
      image inspect .Config
      rmi Untagged x Deleted
      prune -a -f
    Backup
      save/load imagem
      export/import contêiner
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman login REG` / `logout --all` | Autenticar / sair de tudo |
| `skopeo inspect docker://REF` | Metadados e tags remotos |
| `skopeo copy docker://A docker://B` | Copiar entre registros |
| `podman search TERMO` | Procurar imagens |
| `podman build -t REF .` | Compilar |
| `podman image tag SRC DST` | Nova referência |
| `podman push REF` | Enviar ao registro do nome |
| `podman image inspect REF --format '{{.Config.Cmd}}'` | O que a imagem executa |
| `podman rmi REF` / `-f` | Remover referência / forçar |
| `podman image prune -af` | Limpar imagens sem uso |
| `podman save -o f.tar REF` / `load -i f.tar` | Backup de imagem |
| `podman export -o f.tar CTR` / `import f.tar REF` | Backup de contêiner |

## Alertas

- ⚠️ `auth.json` é base64, não criptografia.
- ⚠️ `push` vai ao registro **do nome**; sem registro → `localhost/`.
- ⚠️ `rmi` só apaga na última referência; contêiner **parado** também bloqueia.
- ⚠️ `import` perde `Cmd`/`Entrypoint`.
- ⚠️ O exercício 3.2 depende do cluster estar disponível.

## Próximo passo

[Capítulo 4 — Imagens personalizadas de contêiner](../04-imagens-personalizadas/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 4 →](../04-imagens-personalizadas/README.md)
