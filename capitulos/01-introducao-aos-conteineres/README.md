# Capítulo 1 — Introdução e visão geral dos contêineres

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 12–24

## Objetivo do capítulo

Descrever o que é um contêiner, como ele difere de uma máquina virtual e o que a
orquestração com Kubernetes e OpenShift acrescenta a um engine como o Podman.

Em termos práticos: ao final você distingue **imagem**, **instância** e
**orquestrador** diante de uma situação concreta e prova no terminal que a camada
gravável pertence a um único contêiner.

## Por que este capítulo importa

Todo o resto do curso pressupõe duas ideias daqui: contêiner é **processo isolado do
host** (não uma VM) e contêiner é **efêmero** (a camada gravável morre com ele). Os
capítulos 2 a 7 exploram o Podman em um host; o capítulo 8 volta ao OpenShift.

```mermaid
flowchart LR
    A[1.1 Introdução<br/>aos contêineres] --> B[1.2 Teste]
    B --> C[1.3 Kubernetes<br/>e OpenShift]
    C --> D[1.4 Teste]
    D --> E[Desafio autoral]
    E --> F[Capítulo 2<br/>Noções do Podman]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 1.1 | Conceito | Introdução aos contêineres | [lição](1.1-introducao-aos-conteineres.md) | p. 13–16 |
| 1.2 | Teste | Introdução aos contêineres | [prática](PRATICA-OFICIAL.md#12-teste-introdução-aos-contêineres) | p. 17–18 |
| 1.3 | Conceito | Introdução ao Kubernetes e ao OpenShift | [lição](1.3-introducao-ao-kubernetes-e-openshift.md) | p. 19–21 |
| 1.4 | Teste | Introdução ao Kubernetes e ao OpenShift | [prática](PRATICA-OFICIAL.md#14-teste-introdução-ao-kubernetes-e-ao-openshift) | p. 22–23 |
| 1.5 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 24 |

Este capítulo **não tem atividade com `lab start`**. A prática no terminal é o
[desafio autoral](DESAFIO-AUTORAL.md), feito na `workstation` com recursos `estudo-*`.

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os dois testes oficiais.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): duas instâncias, uma imagem.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 1.1 lida e Parte F respondida
- [ ] 1.2 Teste feito antes de abrir a solução
- [ ] 1.3 lida e Parte F respondida
- [ ] 1.4 Teste feito antes de abrir a solução
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Comece aqui](../../00-comecar-aqui/README.md) | [Índice geral](../../README.md) | [Próximo: 1.1 Introdução aos contêineres →](1.1-introducao-aos-conteineres.md)
