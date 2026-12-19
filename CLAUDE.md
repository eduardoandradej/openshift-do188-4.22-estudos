# CLAUDE.md — Regras permanentes do projeto

Este arquivo orienta qualquer sessão futura do Claude Code neste repositório.
Leia-o inteiro antes de criar ou alterar conteúdo. Em seguida leia
[progresso/estado-do-projeto.md](progresso/estado-do-projeto.md) e o README do
último capítulo concluído. **Não dependa da memória da conversa.**

## 1. Propósito

Guia pessoal de estudos do curso **Red Hat OpenShift Development I: Introduction to
Containers with Podman (DO188)**, edição para **OpenShift 4.22** (RHEL 10, Podman 5).
Objetivo: fluência em Podman pela prática, base para o exame **EX188** e ponte para
a parte de OpenShift no fim da trilha.

O repositório **não é uma tradução** da apostila. É material autoral e **não oficial**:
explicações próprias, exemplos originais, desafios autorais, revisões e ponte para os
laboratórios oficiais, que são executados **somente** no ambiente da Red Hat.

## 2. Repositórios de referência

- Referência metodológica: <https://github.com/eduardoandradej/openshift-do180-4.22-estudos>
  e <https://github.com/eduardoandradej/openshift-do280-4.22-estudos> (branch `main`).
  Estrutura de capítulos, modelos, `PRATICA-OFICIAL.md`, `REVISAO.md`, `RESUMO.md`,
  consulta rápida e controle de progresso foram herdados deles e adaptados.
- **Nunca** alterar esses repositórios. Para consultá-los, clonar fora deste projeto.
- Links para eles usam URLs absolutas e **somente caminhos verificados**.

## 3. Regras de conteúdo (obrigatórias)

- Texto didático em **português brasileiro**; comandos, opções, instruções de
  Containerfile, campos JSON/YAML e nomes de recursos permanecem na forma original.
- Respeitar a **cronologia e a numeração oficial** de capítulos e seções.
- **Não** traduzir capítulos ou exercícios integralmente; **não** copiar parágrafos
  extensos, figuras, enunciados, passos, soluções ou gabaritos (inclusive respostas
  dos testes oficiais).
- **Não** versionar PDFs, extrações de texto, credenciais, tokens, dados da
  assinatura, nomes de usuário/e-mail da marca d'água do PDF nem senhas do laboratório.
- Referências a páginas somente após verificação, no formato `PDF p. NN` (numeração
  impressa no rodapé do livro, "Page N | 278").
- Identificadores de `lab` somente se verificados no PDF. Nunca inventar.
- `lab grade` apenas quando a atividade oficial aceitar avaliação.
- Conteúdo de documentação pública ou de conhecimento geral que não está na apostila
  é marcado como 📘 **Fonte externa**.
- Só marcar como executado o que foi realmente executado, dizendo **onde** (laboratório
  oficial ou ambiente de verificação fora dele) e com que versão.
- Regra central: **simplificar a explicação, nunca simplificar incorretamente a tecnologia.**

## 4. Formato

Toda lição conceitual segue [modelos/modelo-licao.md](modelos/modelo-licao.md):
Identificação → Partes A (conceito), B (modelo mental), C (prática), D (relações),
E (preparação para o lab), F (fixação com respostas recolhíveis), G (essencial).
Cada lição termina com a barra `Anterior | Índice do capítulo | Próximo`.

Cada capítulo em `capitulos/NN-nome/` contém:
`README.md` (índice), um arquivo por seção conceitual (`N.M-titulo.md`),
`PRATICA-OFICIAL.md`, `DESAFIO-AUTORAL.md`, `REVISAO.md`, `RESUMO.md`.

`DESAFIO-AUTORAL.md` é a tarefa própria do repositório: muda uma condição das
atividades oficiais, pede previsão antes da execução, traz critérios conferíveis no
terminal e deixa pistas e resolução em seções recolhíveis. Usa apenas recursos com
prefixo `estudo-` e é feito **depois** do `lab finish` da atividade relacionada.

## 5. Proibições operacionais

- Não criar scripts que reproduzam, alterem ou avaliem a infraestrutura do treinamento.
- Não enviar nada ao registro da sala de aula nos desafios autorais.
- Repositório **público**: todo conteúdo precisa ser seguro para leitura pública.

## 6. Fluxo de trabalho por capítulo

1. O usuário envia o PDF do capítulo; extrair texto apenas no scratchpad.
2. Confirmar seções, páginas, identificadores `lab` e quais atividades têm `lab grade`.
3. Produzir as lições seção por seção; depois PRATICA-OFICIAL, DESAFIO-AUTORAL,
   REVISAO, RESUMO.
4. Testar os comandos do desafio em um ambiente de verificação e registrar o resultado.
5. Controle de qualidade: cobertura das seções, ordem, precisão de comandos, links
   relativos e âncoras, português revisado, nenhuma transcrição.
6. Atualizar `progresso/` (checklist, diário, objetivos, estado), `consulta-rapida/`,
   a tabela do README e o README do capítulo.
7. Commit organizado e push direto na `main` (decisão do usuário).

## 7. Metodologia incremental

- **Um capítulo por vez**, conforme os PDFs chegam. Não antecipar capítulos sem PDF.
- Não recriar nem sobrescrever conteúdo anterior sem necessidade comprovada.
- Prioridade: um capítulo bem desenvolvido e correto vale mais que vários superficiais.
- Apenas **uma sessão** deve trabalhar neste repositório por vez.
