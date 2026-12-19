# Capítulo 5 — Como tornar dados persistentes

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 140–168

## Objetivo do capítulo

Executar contêineres de banco de dados com persistência: entender o sistema de
arquivos copy-on-write, montar volumes, montagens bind e `tmpfs`, e carregar,
exportar e migrar dados de bancos conteinerizados.

Em termos práticos: ao final você troca o contêiner de um banco sem perder os dados e
explica onde cada dado mora.

## Por que este capítulo importa

Desde o capítulo 1 você sabe que a camada do contêiner é efêmera. Aqui está a
solução. Os volumes reaparecem no Compose (cap. 7) e, como armazenamento
persistente, no OpenShift (cap. 8).

```mermaid
flowchart LR
    A[5.1 Montagem<br/>de volumes] --> B[5.2 Ex.]
    B --> C[5.3 Bancos<br/>de dados] --> D[5.4 Ex.<br/>pgAdmin + migração]
    D --> E[5.5 Lab + grade]
    E --> F[Desafio autoral]
    F --> G[Capítulo 6]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 5.1 | Conceito | Montagem de volumes | [lição](5.1-montagem-de-volumes.md) | p. 141–146 |
| 5.2 | Exercício orientado | Montagem de volumes | [prática](PRATICA-OFICIAL.md#52-exercício-orientado-montagem-de-volumes) | p. 147–149 |
| 5.3 | Conceito | Trabalho com bancos de dados | [lição](5.3-trabalho-com-bancos-de-dados.md) | p. 150–154 |
| 5.4 | Exercício orientado | Trabalho com bancos de dados | [prática](PRATICA-OFICIAL.md#54-exercício-orientado-trabalho-com-bancos-de-dados) | p. 155–162 |
| 5.5 | Laboratório | Como tornar dados persistentes | [prática](PRATICA-OFICIAL.md#55-laboratório-como-tornar-dados-persistentes) | p. 163–167 |
| 5.6 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 168 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): o banco que sobrevive à troca de contêiner.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 5.1 lida e Parte F respondida
- [ ] 5.2 `persisting-mounting` concluído (`lab finish` executado)
- [ ] 5.3 lida e Parte F respondida
- [ ] 5.4 `persisting-databases` concluído
- [ ] 5.5 `persisting-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 4](../04-imagens-personalizadas/README.md) | [Índice geral](../../README.md) | [Próximo: 5.1 Montagem de volumes →](5.1-montagem-de-volumes.md)
