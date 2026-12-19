# Resumo — Capítulo 5

Síntese autoral para revisão rápida. Correspondência oficial: seção 5.6 (PDF p. 168).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 5.1 | As camadas são copy-on-write e a do contêiner é efêmera; volumes (Podman), montagens bind (você, com permissões e SELinux `:z`/`:Z`) e `tmpfs` (memória) tiram os dados dela |
| 5.3 | Bancos são contêineres com estado: dados em volume nomeado, acesso só pela rede do Podman, carga por script de inicialização ou cliente, e saída por dump para backup e migração |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 5))
    COW
      camadas somente leitura
      camada do contêiner efêmera
      limpar no mesmo RUN
      gargalo de gravação
    Montagens
      volume
        create inspect ls rm prune
        import export
      bind
        unshare ls -l
        ls -Z e :z :Z
        ro
      tmpfs
    Bancos
      com estado x sem estado
      portabilidade escala disponibilidade
      VOLUME + volume nomeado
      rede sem -p
      carga e dump
      Ecosystem Catalog
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman volume create V` / `inspect V` / `ls` / `rm V` / `prune` | Gerenciar volumes |
| `podman volume import V arq.tar.gz` / `export V --output arq.tar` | Popular / copiar um volume |
| `podman run -v V:/dest` / `-v ./dir:/dest:ro,Z` | Volume / bind |
| `podman run --mount type=tmpfs,tmpfs-size=512M,destination=/dest` | Montagem em memória |
| `podman unshare ls -l DIR` | Ver permissões como o contêiner vê |
| `ls -Zd DIR` | Ver o rótulo SELinux |
| `podman exec C psql -d BANCO -f arq.sql` | Carregar dados no banco |
| `podman exec C pg_dump -Fc BANCO -f arq.dump` | Backup lógico |

## Alertas

- ⚠️ Limpar cache num `RUN` separado não reduz a imagem.
- ⚠️ Não reetiquete diretórios do sistema com `:z`/`:Z`.
- ⚠️ Exporte o volume de um banco **parado**; com o banco rodando, use o dump.
- ⚠️ `tmpfs` some a cada reinício.

## Próximo passo

[Capítulo 6 — Solução de problemas de contêineres](../06-solucao-de-problemas/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 6 →](../06-solucao-de-problemas/README.md)
