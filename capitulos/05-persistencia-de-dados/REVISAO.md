# Revisão — Capítulo 5

Questões **autorais** que integram as seções 5.1 e 5.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. O que significa copy-on-write para um arquivo da imagem que o contêiner altera?
2. Por que bancos de dados não devem gravar na camada do contêiner, mesmo quando os dados não precisam persistir?
3. Compare volume, montagem bind e `tmpfs` em três critérios: quem gerencia, persistência e uso típico.
4. O que é um contêiner com estado e quais são seus três desafios?
5. Por que `--mount` é a forma preferida?

## Parte 2 — Comandos

6. Crie o volume `estudo-site`, importe `site.tar.gz` nele e monte-o em `/var/www/html` de um contêiner.
7. Monte `./conf` em `/etc/app` somente leitura, com rótulo SELinux exclusivo.
8. Descubra o caminho do volume `estudo-site` no host.
9. Faça um dump do banco `vendas` do contêiner `estudo-db` e traga-o para o host.
10. Rode um cliente `psql` efêmero na rede `estudo-dbnet` executando `./carga.sql` contra o host `estudo-db`.

## Parte 3 — Diagnóstico

11. Um servidor numa montagem bind responde "permissão negada" ou 404. Que dois comandos você usa, e que correção corresponde a cada causa?
12. Você reduziu o cache de pacotes num `RUN` separado e a imagem não diminuiu. Explique e corrija.
13. Depois de `podman rm` e `podman run`, o banco está vazio. Quais duas causas prováveis?
14. Seu backup por `podman volume export` restaurou um banco que não inicia. Qual a hipótese mais provável?

---

<details>
<summary>Respostas comentadas</summary>

1. O arquivo é copiado da camada mais alta que o contém para a camada do contêiner, onde é alterado; a imagem não muda.
2. O COW é um gargalo para gravação intensa; um volume ou `tmpfs` evita esse custo.
3. Volume: Podman, persiste, dados de aplicativo. Bind: você, persiste no host, testes e configuração. `tmpfs`: memória, não persiste, dados efêmeros sem COW.
4. Precisa manter dados entre recriações. Portabilidade, dimensionamento e disponibilidade.
5. O tipo de montagem fica explícito (`type=bind|volume|tmpfs`).
6. `podman volume create estudo-site`, `podman volume import estudo-site site.tar.gz`, `podman run -v estudo-site:/var/www/html ...`.
7. `-v ./conf:/etc/app:ro,Z`.
8. `podman volume inspect estudo-site --format '{{.Mountpoint}}'`.
9. `podman exec estudo-db pg_dump -Fc vendas -f /tmp/vendas.dump` e `podman cp estudo-db:/tmp/vendas.dump .`.
10. `podman run --rm -e PGPASSWORD=... -v ./carga.sql:/tmp/carga.sql:Z --network estudo-dbnet IMG psql -h estudo-db -U USUARIO -d BANCO -f /tmp/carga.sql`.
11. `podman unshare ls -l` (permissões; ajustar modo ou dono) e `ls -Z` (SELinux; acrescentar `:Z` ou `:z`).
12. Os arquivos continuam na camada anterior. Instalar e limpar na mesma instrução `RUN`.
13. Não havia volume no diretório de dados (dados estavam na camada do contêiner), ou o volume montado foi outro (nome ou destino diferente).
14. O volume foi exportado com o banco em execução e os arquivos ficaram inconsistentes; pare o banco ou use `pg_dump`.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| COW e camadas | [ ] | [ ] |
| Volume × bind × tmpfs | [ ] | [ ] |
| `unshare` e SELinux | [ ] | [ ] |
| Banco em rede, sem `-p` | [ ] | [ ] |
| Carga, dump e migração | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
