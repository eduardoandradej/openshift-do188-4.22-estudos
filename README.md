# OpenShift DO188 4.22 — Guia de Estudos

> Guia pessoal e autoral, **não oficial**, para estudar o curso **Red Hat OpenShift
> Development I: Introduction to Containers with Podman (DO188)**, edição
> **OpenShift 4.22** (RHEL 10 · Podman 5), com foco na preparação para o **EX188**.

Este repositório é **material complementar**: não substitui nem reproduz o livro do
aluno, as videoaulas ou o laboratório da Red Hat Training. Ele explica os conceitos
com palavras próprias, organiza os comandos com contexto e faz a ponte para os
laboratórios, que continuam sendo executados no ambiente oficial. Não contém
enunciados, soluções oficiais, respostas de testes nem credenciais do laboratório.

| Item | Valor |
|------|-------|
| Livro do aluno de referência | Edição 3 · `DO188-RHOCP4.22-pt-3` (português) |
| Numeração de páginas citada | Rodapé do PDF ("Page N \| 278"), no formato `PDF p. NN` |
| Repositórios irmãos | [DO180 4.22](https://github.com/eduardoandradej/openshift-do180-4.22-estudos) · [DO280 4.22](https://github.com/eduardoandradej/openshift-do280-4.22-estudos) |

---

## Início rápido

1. Leia [Comece aqui](00-comecar-aqui/README.md): sobre o curso, ambiente oficial e comando `lab`.
2. Para cada capítulo: lições → `PRATICA-OFICIAL.md` → atividades oficiais → `DESAFIO-AUTORAL.md` → `REVISAO.md` → `RESUMO.md`.
3. Registre cada atividade no [diário de laboratórios](progresso/diario-de-laboratorios.md).
4. Marque o avanço no [checklist geral](progresso/checklist-geral.md). O estado do repositório está em [estado-do-projeto.md](progresso/estado-do-projeto.md).

## Progressão do aprendizado

```mermaid
flowchart LR
    C0[Comece aqui] --> C1[1. Contêineres<br/>e orquestração]
    C1 --> C2[2. Noções do<br/>Podman]
    C2 --> C3[3. Imagens]
    C3 --> C4[4. Imagens<br/>personalizadas]
    C4 --> C5[5. Persistência]
    C5 --> C6[6. Solução de<br/>problemas]
    C6 --> C7[7. Compose]
    C7 --> C8[8. OpenShift e<br/>Kubernetes]
    C8 --> C9[9. Revisão<br/>abrangente]
    C9 --> EX[EX188]
```

## Conteúdo

| Módulo | Tema | Atividades oficiais | Status |
|--------|------|---------------------|--------|
| [00 — Comece aqui](00-comecar-aqui/README.md) | Sobre o curso, ambiente oficial, comando `lab` | — | ✅ |
| [Capítulo 1](capitulos/01-introducao-aos-conteineres/README.md) | Introdução e visão geral dos contêineres | 2 testes | ✅ |
| [Capítulo 2](capitulos/02-nocoes-basicas-do-podman/README.md) | Noções básicas do Podman | 4 exercícios · 1 teste · lab `basics-podman` | ✅ |
| [Capítulo 3](capitulos/03-imagens-de-conteiner/README.md) | Imagens de contêiner | 2 exercícios · lab `images-lab` | ✅ |
| [Capítulo 4](capitulos/04-imagens-personalizadas/README.md) | Imagens personalizadas de contêiner | 3 exercícios · lab `custom-lab` | ✅ |
| [Capítulo 5](capitulos/05-persistencia-de-dados/README.md) | Como tornar dados persistentes | 2 exercícios · lab `persisting-lab` | ✅ |
| [Capítulo 6](capitulos/06-solucao-de-problemas/README.md) | Solução de problemas de contêineres | 2 exercícios · lab `troubleshooting-lab` | ✅ |
| [Capítulo 7](capitulos/07-aplicativos-com-compose/README.md) | Aplicativos de vários contêineres com Compose | 1 teste · 1 exercício · lab `compose-lab` | ✅ |
| [Capítulo 8](capitulos/08-orquestracao-openshift-kubernetes/README.md) | Orquestração com OpenShift e Kubernetes | 2 exercícios · lab `openshift-lab` | ✅ |
| [Capítulo 9](capitulos/09-revisao-abrangente/README.md) | Revisão abrangente | lab `compreview-beeper` (20 min) · 2 simulados autorais | ✅ |

Legenda: ✅ conteúdo concluído · ⏳ pendente. "Concluído" se refere ao material do
repositório; os desafios foram verificados fora do laboratório oficial (detalhes no
[estado do projeto](progresso/estado-do-projeto.md)).

## Estrutura de cada capítulo

| Arquivo | Papel |
|---------|-------|
| `README.md` | Índice com seções, páginas, atividades e checklist |
| `N.M-*.md` | Uma lição por seção conceitual (Partes A–G) |
| `PRATICA-OFICIAL.md` | Identificador `lab`, `lab grade`, competência e pontos de atenção de cada atividade — sem passos nem soluções |
| `DESAFIO-AUTORAL.md` | Tarefa própria, feita depois do `lab finish`, com previsão, critérios, pistas e resolução recolhíveis |
| `REVISAO.md` | Questões autorais com respostas comentadas |
| `RESUMO.md` | Síntese, mapa mental e tabela de comandos |

## Consulta rápida

| Arquivo | Para que serve |
|---------|----------------|
| [comandos-podman.md](consulta-rapida/comandos-podman.md) | Comandos `podman` e `skopeo` agrupados por tarefa |
| [containerfile.md](consulta-rapida/containerfile.md) | Instruções, `ENTRYPOINT` × `CMD`, `ARG` × `ENV`, modelos comentados |
| [troubleshooting.md](consulta-rapida/troubleshooting.md) | Sintoma → causa provável → como verificar |
| [glossario.md](consulta-rapida/glossario.md) | Termos em ordem alfabética |

## Checklist de conclusão

- [ ] Comece aqui
- [ ] Capítulo 1 — lições, testes, desafio, revisão
- [ ] Capítulo 2 — com `lab grade basics-podman` aprovado
- [ ] Capítulo 3 — com `lab grade images-lab` aprovado
- [ ] Capítulo 4 — com `lab grade custom-lab` aprovado
- [ ] Capítulo 5 — com `lab grade persisting-lab` aprovado
- [ ] Capítulo 6 — com `lab grade troubleshooting-lab` aprovado
- [ ] Capítulo 7 — com `lab grade compose-lab` aprovado
- [ ] Capítulo 8 — com `lab grade openshift-lab` aprovado
- [ ] Capítulo 9 — com `lab grade compreview-beeper` aprovado em até 20 min

> O checklist detalhado está em [progresso/checklist-geral.md](progresso/checklist-geral.md).

## Regras do repositório

As regras permanentes estão em [CLAUDE.md](CLAUDE.md). Em resumo: português do
Brasil; nenhuma transcrição, enunciado, passo ou solução oficial; nenhum PDF,
credencial ou dado da cópia do livro; páginas e identificadores `lab` só depois de
verificados; execução registrada com local e versão.

Modelos para novos capítulos: [modelos/](modelos/).

## Licença

O conteúdo autoral deste repositório é distribuído sob a [Apache License 2.0](LICENSE).
A licença cobre apenas o material próprio do repositório; marcas, cursos e
materiais da Red Hat pertencem aos respectivos titulares e não estão incluídos.
