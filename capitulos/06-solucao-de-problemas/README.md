# Capítulo 6 — Solução de problemas de contêineres

**Status:** ✅ conteúdo concluído · desafio verificado fora do laboratório oficial
**Referência:** PDF p. 169–198

## Objetivo do capítulo

Ler logs de contêineres, resolver problemas comuns (porta, rede, DNS, permissão,
contêiner que nunca inicia) e configurar a depuração remota de um aplicativo em
contêiner.

Em termos práticos: diante de um contêiner quebrado, você sabe **qual comando rodar
primeiro** e como confirmar a causa antes de corrigir.

## Por que este capítulo importa

Tudo o que você montou nos capítulos 2 a 5 pode falhar. Este capítulo organiza o
diagnóstico. O mesmo raciocínio (logs → definição → rede) volta no Compose (cap. 7) e
no OpenShift (cap. 8).

```mermaid
flowchart LR
    A[6.1 Logs e<br/>solução de problemas] --> B[6.2 Ex.]
    B --> C[6.3 Depuração<br/>remota] --> D[6.4 Ex.<br/>VSCodium + Node.js]
    D --> E[6.5 Lab + grade<br/>avaliação contínua]
    E --> F[Desafio autoral]
    F --> G[Capítulo 7]
```

## Seções e atividades (ordem oficial)

| Seção | Tipo | Título no livro | Material | PDF |
|-------|------|-----------------|----------|-----|
| 6.1 | Conceito | Logs e solução de problemas de contêineres | [lição](6.1-logs-e-solucao-de-problemas.md) | p. 170–173 |
| 6.2 | Exercício orientado | Logs e solução de problemas de contêineres | [prática](PRATICA-OFICIAL.md#62-exercício-orientado-logs-e-solução-de-problemas-de-contêineres) | p. 174–179 |
| 6.3 | Conceito | Contêineres de depuração remota | [lição](6.3-depuracao-remota.md) | p. 180–181 |
| 6.4 | Exercício orientado | Contêineres de depuração remota | [prática](PRATICA-OFICIAL.md#64-exercício-orientado-contêineres-de-depuração-remota) | p. 182–188 |
| 6.5 | Laboratório | Solução de problemas de contêineres | [prática](PRATICA-OFICIAL.md#65-laboratório-solução-de-problemas-de-contêineres) | p. 189–197 |
| 6.6 | Sumário | Sumário | [RESUMO.md](RESUMO.md) | p. 198 |

## Arquivos do capítulo

- [PRATICA-OFICIAL.md](PRATICA-OFICIAL.md): ponte com os exercícios e o laboratório.
- [DESAFIO-AUTORAL.md](DESAFIO-AUTORAL.md): três defeitos plantados por você.
- [REVISAO.md](REVISAO.md): questões autorais do capítulo.
- [RESUMO.md](RESUMO.md): síntese para revisão rápida.

## Checklist

- [ ] 6.1 lida e Parte F respondida
- [ ] 6.2 `troubleshooting-logging` concluído (`lab finish` executado)
- [ ] 6.3 lida e Parte F respondida
- [ ] 6.4 `troubleshooting-debugging` concluído
- [ ] 6.5 `troubleshooting-lab` com `lab grade` aprovado e `lab finish` executado
- [ ] [Desafio autoral](DESAFIO-AUTORAL.md) concluído e limpo
- [ ] [REVISAO.md](REVISAO.md) respondida
- [ ] Registro no [diário de laboratórios](../../progresso/diario-de-laboratorios.md)

---
[← Capítulo 5](../05-persistencia-de-dados/README.md) | [Índice geral](../../README.md) | [Próximo: 6.1 Logs e solução de problemas →](6.1-logs-e-solucao-de-problemas.md)
