# Capítulo 4 — Imagens personalizadas de contêiner

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial (exceto item sem raiz)
**Referência:** PDF p. 96–139

## Objetivo do capítulo

Construir imagens próprias com Containerfiles: escolher a base, usar instruções
básicas e avançadas, separar build e execução com vários estágios, aproveitar o cache,
entregar segredos sem gravá-los e rodar tudo sem privilégios de root.

Em termos práticos: ao final você escreve do zero uma imagem de dois estágios que
roda como usuário comum e prova no terminal de onde veio cada valor.

## Por que este capítulo importa

É o salto de **usar** imagens para **produzir** imagens. Tudo o que vem depois — dados
persistentes (cap. 5), diagnóstico (cap. 6), Compose (cap. 7) e implantação no
OpenShift (cap. 8) — parte de imagens que você constrói. O OpenShift, por padrão, roda
contêineres com UIDs arbitrários e sem root: a seção 4.5 prepara esse terreno.

```mermaid
flowchart LR
    A[4.1 Containerfiles] --> B[4.2 Ex.]
    B --> C[4.3 Instruções<br/>avançadas] --> D[4.4 Ex.]
    D --> E[4.5 Sem raiz] --> F[4.6 Ex.<br/>usa sudo]
    F --> G[4.7 Lab + grade<br/>avaliação contínua]
    G --> H[Desafio autoral]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 4.1 | Conceito | Criar imagens com Containerfiles | [lição](4.1-containerfiles-basicos.md) | p. 97–100 |
| 4.2 | Exercício orientado | Criar imagens com Containerfiles | [prática](PRATICA-OFICIAL.md#42-exercício-orientado-criar-imagens-com-containerfiles) | p. 101–106 |
| 4.3 | Conceito | Compilar imagens com instruções avançadas de Containerfile | [lição](4.3-instrucoes-avancadas.md) | p. 107–116 |
| 4.4 | Exercício orientado | Compilar imagens com instruções avançadas de Containerfile | [prática](PRATICA-OFICIAL.md#44-exercício-orientado-compilar-imagens-com-instruções-avançadas-de-containerfile) | p. 117–120 |
| 4.5 | Conceito | Podman sem raiz | [lição](4.5-podman-sem-raiz.md) | p. 121–126 |
| 4.6 | Exercício orientado | Podman sem raiz | [prática](PRATICA-OFICIAL.md#46-exercício-orientado-podman-sem-raiz) | p. 127–129 |
| 4.7 | Laboratório | Imagens personalizadas de contêiner | [prática](PRATICA-OFICIAL.md#47-laboratório-imagens-personalizadas-de-contêiner) | p. 130–138 |
| 4.8 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 139 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): imagem de relatório em dois estágios.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 4.1 lida e Parte F respondida
- [ ] 4.2 `custom-containerfiles` concluído (`lab finish` executado)
- [ ] 4.3 lida e Parte F respondida
- [ ] 4.4 `custom-advanced` concluído
- [ ] 4.5 lida e Parte F respondida
- [ ] 4.6 `custom-rootless` concluído, com `/etc/subuid` e `/etc/subgid` restaurados
- [ ] 4.7 `custom-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 3](../03-imagens-de-conteiner/README.md) | [Índice geral](../../README.md) | [Próximo: 4.1 Containerfiles →](4.1-containerfiles-basicos.md)
