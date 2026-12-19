# Como usar este repositório

## A ideia central

O livro do aluno é longo e cheio de passo a passo. Este repositório reorganiza o
mesmo currículo em lições curtas que respondem sempre às mesmas perguntas: **o que
é, que problema resolve, como se relaciona com o resto, como usar, como verificar e
o que pode dar errado.**

O laboratório continua sendo feito no ambiente da Red Hat. Aqui você chega a ele já
sabendo **por que** cada passo existe, e sai dele com um **desafio autoral** que muda
uma condição do exercício para provar que entendeu.

## Como uma lição está organizada

| Parte | Conteúdo | Use para |
|-------|----------|----------|
| Identificação | Seção oficial, objetivo, pré-requisitos, páginas do PDF | Localizar-se no curso |
| A — Conceito | O problema e a solução, em linguagem própria | Primeira leitura |
| B — Modelo mental | Diagrama ou analogia técnica | Fixar a ideia |
| C — Na prática | Comandos explicados, com resultado esperado e erros comuns | Consulta durante o lab |
| D — Relações | Comparações entre coisas que se confundem | Evitar erros conceituais |
| E — Preparação para o lab | Competências que a atividade oficial exige | Antes do lab |
| F — Fixação | Perguntas com respostas recolhíveis | Autoavaliação |
| G — Essencial | Lista curta para memorizar | Revisão rápida |

## Arquivos de cada capítulo

| Arquivo | Papel |
|---------|-------|
| `README.md` | Índice: seções na ordem oficial, páginas, atividades e checklist |
| `N.M-*.md` | Uma lição por seção conceitual |
| `PRATICA-OFICIAL.md` | Ponte para cada atividade oficial: identificador `lab`, `lab grade`, competência, o que dominar antes e pontos de atenção. **Sem passos nem soluções** |
| `DESAFIO-AUTORAL.md` | Tarefa própria, feita depois do lab, com previsão, critérios de aceite, pistas e resolução recolhíveis |
| `REVISAO.md` | Questões autorais (conceitos, comandos, diagnóstico) com respostas comentadas |
| `RESUMO.md` | Síntese, mapa mental e tabela de comandos |

## O ciclo de estudo de um capítulo

```mermaid
flowchart TD
    A[README do capítulo] --> B[Lições na ordem oficial]
    B --> C[PRATICA-OFICIAL.md]
    C --> D[Exercícios orientados no ambiente Red Hat]
    D --> E[Laboratório com consulta reduzida + lab grade]
    E --> F[DESAFIO-AUTORAL.md]
    F --> G[Registrar no diário de laboratórios]
    G --> H[REVISAO.md]
    H --> I{Acertou quase tudo?}
    I -- Não --> B
    I -- Sim --> J[RESUMO.md + checklist]
```

## Convenções

- `comando` em bloco de código: algo que você digita.
- `<VALOR>` em maiúsculas: substitua pelo seu valor.
- **PDF p. NN**: página do livro do aluno (numeração do rodapé, "Page N | 278").
- 📘 **Fonte externa**: informação que não vem da apostila.
- "Saída esperada": formato do resultado; cada desafio diz onde foi realmente testado.

---
[← Sobre o curso](sobre-o-curso.md) | [Índice](README.md) | [Próximo: Roteiro de estudos →](roteiro-de-estudos.md)
