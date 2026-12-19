# Revisão — Capítulo 7

Questões **autorais** que integram as seções 7.1 e 7.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. Por que o Compose não é indicado para produção? O que usar no lugar?
2. Qual é o nome de arquivo preferido pela Especificação do Compose?
3. Qual a relação entre `podman compose` e `podman-compose`?
4. Em que o Podman Compose difere do Docker Compose na forma de executar?
5. O que garante e o que **não** garante o `depends_on`?
6. Qual a alternativa do próprio Podman, baseada em YAML do Kubernetes?

## Parte 2 — Leitura de arquivos

7. Num arquivo sem `networks:`, rodado em `~/vendas`, quais os nomes da rede e do contêiner do serviço `api`?
8. `ui` está em `web-net`; `api` em `web-net` e `dados-net`; `db` em `dados-net`. Quem resolve quem?
9. O serviço `db` tem `ports: ["5432:5432"]`. Isso é necessário para a `api` alcançá-lo? Que risco isso cria?
10. Escreva a declaração de um volume criado antes com `podman volume create base` e usado em `/var/lib/pgsql/data`.

## Parte 3 — Comandos e diagnóstico

11. Suba o ambiente em segundo plano, veja o estado e acompanhe os logs de todos os serviços.
12. Você alterou uma variável de ambiente no arquivo e nada mudou no contêiner. Por quê, e como aplicar?
13. Depois de `podman-compose down -v`, ainda há volumes com nomes hexadecimais. De onde vieram?
14. O `stop` demora 10 s e o contêiner sai com 137. O que isso indica?

---

<details>
<summary>Respostas comentadas</summary>

1. Não faz balanceamento, não distribui entre nós nem gerencia vários hosts. Kubernetes ou OpenShift.
2. `compose.yaml`.
3. `podman compose` é um *wrapper* do Podman que chama um provedor externo, como o `podman-compose`, que precisa estar instalado.
4. Traduz o arquivo em comandos da CLI do Podman, sem serviço de API nem daemon root; melhor suporte sem raiz.
5. Ordem de início; não garante que o serviço já aceita conexões.
6. Pods do Podman com `podman generate kube` e `podman play kube`.
7. `vendas_default` e `vendas_api_1`.
8. `ui` ↔ `api` (web-net) e `api` ↔ `db` (dados-net); `ui` não resolve `db`.
9. Não; entre serviços na mesma rede não há mapeamento. Publicar expõe o banco no host sem necessidade.
10. No serviço, `- base:/var/lib/pgsql/data`; no topo, `volumes:` → `base:` → `external: true`.
11. `podman-compose up -d`, `podman-compose ps`, `podman-compose logs -f`.
12. O contêiner em execução não lê o arquivo de novo; `podman-compose down` e `up -d` (ou `up -d --force-recreate`).
13. Volumes anônimos, por exemplo da instrução `VOLUME` de uma imagem, não declarados no arquivo.
14. O processo principal ignorou `SIGTERM` e foi morto com `SIGKILL` após o tempo de espera.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Estrutura do `compose.yaml` | [ ] | [ ] |
| Nomes gerados | [ ] | [ ] |
| Redes e isolamento | [ ] | [ ] |
| Volumes (nomeado, externo, bind, anônimo) | [ ] | [ ] |
| Ciclo de vida (`up`, `stop`, `down`, `-v`) | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
