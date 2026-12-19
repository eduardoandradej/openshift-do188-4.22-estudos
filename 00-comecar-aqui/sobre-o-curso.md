# Sobre o curso DO188 (OpenShift 4.22)

| Campo | Valor |
|-------|-------|
| Curso | Red Hat OpenShift Development I: Introduction to Containers with Podman (DO188) |
| Edição | Red Hat OpenShift Container Platform 4.22 · Livro do aluno, edição 3 (data de edição 2026-09-29) |
| Base técnica | RHEL 10, Podman 5, OpenShift 4.22 |
| Referência | Introdução, PDF p. 1–11 (sumário p. 3–4; apresentação do curso p. 7) |

## Foco do curso

O DO188 ensina a **criar, executar e gerenciar contêineres com o Podman** e a dar o
primeiro passo para levá-los ao OpenShift. É um curso de desenvolvedor: o centro é
conteinerizar aplicações, não administrar o cluster. As habilidades valem para todas
as variantes do OpenShift (OpenShift Container Platform, ROSA na AWS e ARO no Azure).

## Objetivos oficiais, em linguagem própria (PDF p. 7)

| # | Objetivo | Onde no curso |
|---|----------|---------------|
| 1 | Criar e gerenciar contêineres com o Podman, pensando em implantá-los em Kubernetes e OpenShift 4 | Cap. 1 a 8 |
| 2 | Preparar-se para o exame **EX188** (Red Hat Certified Specialist in Containerized Applications) | Curso inteiro; ver [objetivos de aprendizagem](../progresso/objetivos-de-aprendizagem.md) |

## Público-alvo

Desenvolvedores e engenheiros de confiabilidade de sites (SRE) que estão começando com contêineres.

## Pré-requisitos declarados

- Alguma experiência com arquiteturas de aplicações web e suas tecnologias.
- Recomendável: uso de terminal Linux, comandos do sistema operacional e noções de shell script.
- A Red Hat oferece uma avaliação gratuita para conferir a adequação do curso.

## Estrutura oficial

| Capítulo | Tema | Neste repositório |
|----------|------|-------------------|
| 1 | Introdução e visão geral dos contêineres | [✅](../capitulos/01-introducao-aos-conteineres/README.md) |
| 2 | Noções básicas do Podman | [✅](../capitulos/02-nocoes-basicas-do-podman/README.md) |
| 3 | Imagens de contêiner | [✅](../capitulos/03-imagens-de-conteiner/README.md) |
| 4 | Imagens personalizadas de contêiner | [✅](../capitulos/04-imagens-personalizadas/README.md) |
| 5 | Como tornar dados persistentes | [✅](../capitulos/05-persistencia-de-dados/README.md) |
| 6 | Solução de problemas de contêineres | [✅](../capitulos/06-solucao-de-problemas/README.md) |
| 7 | Aplicativos de vários contêineres com Compose | [✅](../capitulos/07-aplicativos-com-compose/README.md) |
| 8 | Orquestração de contêineres com OpenShift e Kubernetes | [✅](../capitulos/08-orquestracao-openshift-kubernetes/README.md) |
| 9 | Revisão abrangente | [✅](../capitulos/09-revisao-abrangente/README.md) |

## Convenções da apostila (PDF p. 6)

| Destaque | Significado | Consequência de ignorar |
|----------|-------------|-------------------------|
| Referências | Onde encontrar documentação externa | Nenhuma |
| Observação | Dica, atalho ou alternativa | Nada grave, mas você perde algo útil |
| Importante | Detalhe fácil de perder (vale só para a sessão, exige reinício etc.) | Irritação e retrabalho |
| Aviso | Risco real | Provável perda de dados |

Neste repositório: ⚠️ marca alertas; 📘 marca conteúdo de fonte externa à apostila.

---
[← Índice](README.md) | [Índice](README.md) | [Próximo: Como usar este repositório →](como-usar-este-repositorio.md)
