# Capítulo 8 — Orquestração de contêineres com o OpenShift e o Kubernetes

**Status:** ✅ conteúdo concluído · desafio parcialmente verificado fora do laboratório oficial (sem cluster)
**Referência:** PDF p. 232–265

## Objetivo do capítulo

Orquestrar aplicativos conteinerizados com o Kubernetes e o OpenShift: implantar um
aplicativo no OpenShift e implantar um aplicativo de vários pods disponível externamente.

Em termos práticos: ao final você leva para o cluster o que fazia com `podman run` e
`compose.yaml` — pods, implantações, serviços e rotas — pela CLI `oc` e pelo console web.

## Por que este capítulo importa

O Compose (cap. 7) para em um host. Aqui o mesmo raciocínio declarativo ganha
controladores que mantêm o estado desejado em vários nós. É a porta de entrada para o
DO180 e o DO280.

```mermaid
flowchart LR
    A[8.1 Implantação<br/>no OpenShift] --> B[8.2 Ex.<br/>console + oc]
    B --> C[8.3 Aplicativos<br/>com vários pods] --> D[8.4 Ex.<br/>Deployment + Route]
    D --> E[8.5 Lab + grade<br/>avaliação contínua]
    E --> F[Desafio autoral]
    F --> G[Capítulo 9]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 8.1 | Conceito | Implantação de aplicativos no OpenShift | [lição](8.1-implantacao-de-aplicativos-no-openshift.md) | p. 233–242 |
| 8.2 | Exercício orientado | Implantação de aplicativos no OpenShift | [prática](PRATICA-OFICIAL.md#82-exercício-orientado-implantação-de-aplicativos-no-openshift) | p. 243–246 |
| 8.3 | Conceito | Aplicativos com vários pods | [lição](8.3-aplicativos-com-varios-pods.md) | p. 247–252 |
| 8.4 | Exercício orientado | Aplicativos com vários pods | [prática](PRATICA-OFICIAL.md#84-exercício-orientado-aplicativos-com-vários-pods) | p. 253–256 |
| 8.5 | Laboratório | Orquestração de contêineres com o Kubernetes e o OpenShift | [prática](PRATICA-OFICIAL.md#85-laboratório-orquestração-de-contêineres-com-o-kubernetes-e-o-openshift) | p. 257–264 |
| 8.6 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 265 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): do YAML gerado à rota, com dois defeitos no caminho.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 8.1 lida e Parte F respondida
- [ ] 8.2 `openshift-applications` concluído (`lab finish` executado)
- [ ] 8.3 lida e Parte F respondida
- [ ] 8.4 `openshift-multipod` concluído
- [ ] 8.5 `openshift-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 7](../07-aplicativos-com-compose/README.md) | [Índice geral](../../README.md) | [Próximo: 8.1 Implantação de aplicativos →](8.1-implantacao-de-aplicativos-no-openshift.md)
