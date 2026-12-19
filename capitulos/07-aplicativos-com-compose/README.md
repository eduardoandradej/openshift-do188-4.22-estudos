# Capítulo 7 — Aplicativos de vários contêineres com Compose

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 199–231

## Objetivo do capítulo

Executar aplicativos de vários contêineres com o Podman Compose: descrever o Compose e
seus casos de uso e configurar um ambiente de desenvolvedor reproduzível.

Em termos práticos: ao final você troca uma sequência de `podman run`, `network create`
e `volume create` por um único `compose.yaml` versionado e sabe ler o que ele vai criar.

## Por que este capítulo importa

Ele junta tudo dos capítulos 2 a 6 — redes, portas, volumes, variáveis, diagnóstico —
num arquivo declarativo. É também a ponte para o Kubernetes (cap. 8), onde a mesma
ideia de "declarar o estado desejado" vale para vários nós.

```mermaid
flowchart LR
    A[7.1 Visão geral<br/>do Compose] --> B[7.2 Teste]
    B --> C[7.3 Ambientes de<br/>desenvolvedor] --> D[7.4 Ex.<br/>PostgreSQL + pgAdmin]
    D --> E[7.5 Lab + grade<br/>avaliação contínua]
    E --> F[Desafio autoral]
    F --> G[Capítulo 8]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 7.1 | Conceito | Visão geral e casos de uso do Compose | [lição](7.1-visao-geral-do-compose.md) | p. 200–206 |
| 7.2 | Teste | Visão geral e casos de uso do Compose | [prática](PRATICA-OFICIAL.md#72-teste-visão-geral-e-casos-de-uso-do-compose) | p. 207–210 |
| 7.3 | Conceito | Compilação de ambientes de desenvolvedor com o Compose | [lição](7.3-ambientes-de-desenvolvedor-com-compose.md) | p. 211–212 |
| 7.4 | Exercício orientado | Compilação de ambientes de desenvolvedor com o Compose | [prática](PRATICA-OFICIAL.md#74-exercício-orientado-compilação-de-ambientes-de-desenvolvedor-com-o-compose) | p. 213–220 |
| 7.5 | Laboratório | Aplicativos de vários contêineres com Compose | [prática](PRATICA-OFICIAL.md#75-laboratório-aplicativos-de-vários-contêineres-com-compose) | p. 221–230 |
| 7.6 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 231 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com o teste, o exercício e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): três serviços, duas redes, um volume.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 7.1 lida e Parte F respondida
- [ ] 7.2 Teste feito (antes de olhar a solução)
- [ ] 7.3 lida e Parte F respondida
- [ ] 7.4 `compose-environments` concluído (`lab finish` executado)
- [ ] 7.5 `compose-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 6](../06-solucao-de-problemas/README.md) | [Índice geral](../../README.md) | [Próximo: 7.1 Visão geral do Compose →](7.1-visao-geral-do-compose.md)
