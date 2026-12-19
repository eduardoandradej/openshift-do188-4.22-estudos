# Capítulo 2 — Noções básicas do Podman

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 25–69

## Objetivo do capítulo

Gerenciar contêineres com o Podman: criá-los, ligá-los por redes, expor serviços ao
host, entrar neles para diagnosticar e controlar todo o ciclo de vida, inclusive como
serviço do systemd.

Em termos práticos: ao final você coloca um servidor e um cliente em redes do Podman,
prova no terminal quem alcança quem e explica cada falha (nome, rede ou porta).

## Por que este capítulo importa

É o capítulo com mais prática de terminal e a base de todos os seguintes. Os
comandos daqui (`run`, `ps`, `exec`, `cp`, `inspect`, `network`, `port`) aparecem em
todos os laboratórios até o fim do curso e são o núcleo do EX188.

```mermaid
flowchart LR
    A[2.1 Criar<br/>contêineres] --> B[2.2 Ex.]
    B --> C[2.3 Redes] --> D[2.4 Teste]
    D --> E[2.5 Portas] --> F[2.6 Ex.]
    F --> G[2.7 exec e cp] --> H[2.8 Ex.]
    H --> I[2.9 Ciclo de vida<br/>e Quadlets] --> J[2.10 Ex.]
    J --> K[2.11 Lab + grade]
    K --> L[Desafio autoral]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 2.1 | Conceito | Criação de contêineres com o Podman | [lição](2.1-criacao-de-conteineres.md) | p. 26–30 |
| 2.2 | Exercício orientado | Criação de contêineres com o Podman | [prática](PRATICA-OFICIAL.md#22-exercício-orientado-criação-de-contêineres-com-o-podman) | p. 31–33 |
| 2.3 | Conceito | Noções básicas de redes de contêineres | [lição](2.3-redes-de-conteineres.md) | p. 34–36 |
| 2.4 | Teste | Noções básicas de redes de contêineres | [prática](PRATICA-OFICIAL.md#24-teste-noções-básicas-de-redes-de-contêineres) | p. 37–39 |
| 2.5 | Conceito | Acesso aos serviços de rede conteinerizados | [lição](2.5-acesso-a-servicos-de-rede.md) | p. 40–41 |
| 2.6 | Exercício orientado | Acesso aos serviços de rede conteinerizados | [prática](PRATICA-OFICIAL.md#26-exercício-orientado-acesso-aos-serviços-de-rede-conteinerizados) | p. 42–45 |
| 2.7 | Conceito | Acesso aos contêineres | [lição](2.7-acesso-aos-conteineres.md) | p. 46–50 |
| 2.8 | Exercício orientado | Acesso aos contêineres | [prática](PRATICA-OFICIAL.md#28-exercício-orientado-acesso-aos-contêineres) | p. 51–53 |
| 2.9 | Conceito | Gerenciamento do ciclo de vida de contêineres | [lição](2.9-ciclo-de-vida-de-conteineres.md) | p. 54–60 |
| 2.10 | Exercício orientado | Gerenciamento do ciclo de vida de contêineres | [prática](PRATICA-OFICIAL.md#210-exercício-orientado-gerenciamento-do-ciclo-de-vida-de-contêineres) | p. 61–63 |
| 2.11 | Laboratório | Noções básicas do Podman | [prática](PRATICA-OFICIAL.md#211-laboratório-noções-básicas-do-podman) | p. 64–68 |
| 2.12 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 69 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios, o teste e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): duas redes, um servidor.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 2.1 lida e Parte F respondida
- [ ] 2.2 `basics-creating` concluído (`lab finish` executado)
- [ ] 2.3 lida e Parte F respondida
- [ ] 2.4 Teste feito antes de abrir a solução
- [ ] 2.5 lida e Parte F respondida
- [ ] 2.6 `basics-exposing` concluído
- [ ] 2.7 lida e Parte F respondida
- [ ] 2.8 `basics-accessing` concluído
- [ ] 2.9 lida e Parte F respondida
- [ ] 2.10 `basics-lifecycle` concluído
- [ ] 2.11 `basics-podman` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 1](../01-introducao-aos-conteineres/README.md) | [Índice geral](../../README.md) | [Próximo: 2.1 Criação de contêineres →](2.1-criacao-de-conteineres.md)
