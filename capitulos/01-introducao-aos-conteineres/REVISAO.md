# Revisão — Capítulo 1

Questões **autorais** que integram as seções 1.1 e 1.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem os testes oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. Explique em até três frases a relação entre imagem, instância de contêiner e orquestrador.
2. Um colega diz que "contêiner é uma VM leve". O que está certo e o que está errado nessa frase?
3. Classifique como **namespace** ou **cgroup**: (a) o contêiner não vê os processos do host; (b) o contêiner não passa de 512 MiB de RAM; (c) o contêiner tem hostname próprio.
4. Classifique como recurso do **Kubernetes** ou **acrescentado pelo OpenShift**: (a) rotas; (b) autorrecuperação; (c) S2I; (d) DNS único para um conjunto de contêineres; (e) reverter um rollout com problema.
5. Por que contêineres são chamados de efêmeros? Que capítulo do curso trata da alternativa?

## Parte 2 — Cenários

6. A equipe quer que homologação e produção usem exatamente o mesmo Python 3.12. O que garante isso: a imagem, a instância ou o orquestrador? Por quê?
7. Um aplicativo legado exige um módulo de kernel diferente do kernel do host. Contêiner ou VM?
8. Você precisa de três réplicas em nós diferentes, recriadas automaticamente se caírem. Isso é papel do Podman sozinho?
9. Depois de `podman rm` e `podman run` com o mesmo nome, o arquivo gravado ontem sumiu. Um colega diz que "o Podman tem bug". Explique.

## Parte 3 — Comandos e diagnóstico

10. Que comando mostra o que um contêiner alterou em relação à sua imagem, e o que significam `A`, `C` e `D`?
11. Como você provaria, só com comandos, que o contêiner usa o kernel do host?
12. Como descobrir o PID de um contêiner visto pelo host?

---

<details>
<summary>Respostas comentadas</summary>

1. A **imagem** é o artefato imutável; a **instância** é essa imagem em execução, com rede e armazenamento; o **orquestrador** (Kubernetes/OpenShift) distribui e mantém instâncias em vários nós.
2. Certo: ambos isolam um aplicativo com rede virtualizada. Errado: o contêiner **não tem kernel próprio** nem virtualiza hardware; é um processo do host isolado por namespaces e cgroups.
3. (a) namespace de PID; (b) cgroup; (c) namespace UTS.
4. (a) OpenShift; (b) Kubernetes; (c) OpenShift; (d) Kubernetes; (e) Kubernetes (distribuição automatizada).
5. Porque a camada gravável é removida junto com o contêiner. Persistência (volumes) é o **capítulo 5**.
6. A **imagem**: é imutável e carrega o runtime; toda instância criada dela tem a mesma versão.
7. **VM**: o contêiner compartilha o kernel do host.
8. Não. Vários nós e recriação automática são papel do **orquestrador**.
9. `rm` destruiu a camada gravável; `run` criou um contêiner **novo** a partir da imagem. Comportamento esperado, não bug.
10. `podman diff <contêiner>`: `A` adicionado, `C` alterado, `D` removido.
11. `uname -r` no host e `podman exec <c> uname -r` (ou `podman run --rm <img> uname -r`): mesma saída.
12. `podman inspect <c> --format '{{.State.Pid}}'`.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Imagem × instância × orquestrador | [ ] | [ ] |
| Namespaces × cgroups | [ ] | [ ] |
| Contêiner × VM | [ ] | [ ] |
| Camada gravável e efemeridade | [ ] | [ ] |
| Kubernetes × OpenShift | [ ] | [ ] |

Se marcou "Preciso rever", volte à Parte A da lição correspondente e refaça o
[desafio autoral](DESAFIO-AUTORAL.md) sem as pistas.

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
