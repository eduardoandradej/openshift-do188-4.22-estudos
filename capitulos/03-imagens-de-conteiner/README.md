# Capítulo 3 — Imagens de contêiner

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 70–95

## Objetivo do capítulo

Navegar em registros de imagens, autenticar, inspecionar e copiar imagens remotas, e
gerenciar imagens locais: compilar, marcar, enviar, remover e fazer backup.

Em termos práticos: ao final você diz para onde vai um `podman push` só de ler a
referência, e faz backup de uma imagem e de um contêiner sabendo o que cada caminho
preserva.

## Por que este capítulo importa

O capítulo 2 usou imagens prontas. Aqui você aprende de onde elas vêm e como
publicá-las, preparando o capítulo 4, em que você mesmo as constrói. O fluxo
build → tag → push também é o caminho até o OpenShift no capítulo 8.

```mermaid
flowchart LR
    A[3.1 Registros] --> B[3.2 Ex.<br/>usa o cluster]
    B --> C[3.3 Gerenciamento<br/>de imagens] --> D[3.4 Ex.]
    D --> E[3.5 Lab + grade<br/>avaliação contínua]
    E --> F[Desafio autoral]
    F --> G[Capítulo 4]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 3.1 | Conceito | Registros de imagens de contêiner | [lição](3.1-registros-de-imagens.md) | p. 71–77 |
| 3.2 | Exercício orientado | Registros de imagens de contêiner | [prática](PRATICA-OFICIAL.md#32-exercício-orientado-registros-de-imagens-de-contêiner) | p. 78–79 |
| 3.3 | Conceito | Gerenciamento de imagens | [lição](3.3-gerenciamento-de-imagens.md) | p. 80–85 |
| 3.4 | Exercício orientado | Gerenciamento de imagens | [prática](PRATICA-OFICIAL.md#34-exercício-orientado-gerenciamento-de-imagens) | p. 86–89 |
| 3.5 | Laboratório | Imagens de contêiner | [prática](PRATICA-OFICIAL.md#35-laboratório-imagens-de-contêiner) | p. 90–94 |
| 3.6 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 95 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): o backup que perde o manual.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 3.1 lida e Parte F respondida
- [ ] 3.2 `images-basics` concluído (`lab finish` executado)
- [ ] 3.3 lida e Parte F respondida
- [ ] 3.4 `images-managing` concluído
- [ ] 3.5 `images-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 2](../02-nocoes-basicas-do-podman/README.md) | [Índice geral](../../README.md) | [Próximo: 3.1 Registros de imagens →](3.1-registros-de-imagens.md)
