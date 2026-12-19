# Prática oficial — Capítulo 6

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 6.2 | Exercício orientado | `troubleshooting-logging` | Não | p. 174–179 |
| 6.4 | Exercício orientado | `troubleshooting-debugging` | Não | p. 182–188 |
| 6.5 | Laboratório | `troubleshooting-lab` | **Sim** (+ avaliação contínua) | p. 189–191 (solução p. 192–197) |

Identificadores e `lab grade` verificados no PDF do Capítulo 6.

---

## 6.2 Exercício orientado: Logs e solução de problemas de contêineres

| Campo | Valor |
|-------|-------|
| Seção | 6.2 |
| Tipo | Exercício orientado |
| Identificador | `troubleshooting-logging` |
| Referência | PDF p. 174–179 |

**Competência praticada:** pesquisar logs, verificar a definição de um contêiner,
usar comandos do contêiner e do host no diagnóstico e resolver problemas de rede e de
permissão de arquivo.

**Domine antes:** [lição 6.1](6.1-logs-e-solucao-de-problemas.md) e a
[lição 5.1](../05-persistencia-de-dados/5.1-montagem-de-volumes.md) (montagens bind).

```bash
lab start troubleshooting-logging
```

```bash
lab finish troubleshooting-logging
```

**Pontos de atenção:**
- O `lab start` já deixa um contêiner que falha: **leia os logs antes** de qualquer outra ação.
- Para cada falha, classifique-a (DNS, rede, porta, permissão) antes de corrigir.
- Quando um comando não existir na imagem, lembre de `nsenter` e do PID do contêiner (exige `sudo`).
- Compare a porta do mapeamento com a porta em que o servidor diz escutar no próprio log.

---

## 6.4 Exercício orientado: Contêineres de depuração remota

| Campo | Valor |
|-------|-------|
| Seção | 6.4 |
| Tipo | Exercício orientado |
| Identificador | `troubleshooting-debugging` |
| Referência | PDF p. 182–188 |

**Competência praticada:** iniciar um contêiner com a porta de depuração do Node.js,
anexar o depurador do VSCodium, percorrer o código até o bug e montar o código no
contêiner.

**Domine antes:** [lição 6.3](6.3-depuracao-remota.md).

```bash
lab start troubleshooting-debugging
```

```bash
lab finish troubleshooting-debugging
```

**Pontos de atenção:**
- Confira no log do contêiner **em que endereço** o depurador está escutando antes de tentar anexar.
- No VSCodium, verifique a configuração de *attach* (porta e caminhos) se os pontos de interrupção não pararem.
- Ao final, a imagem corrigida deve rodar **sem** modo de depuração e **sem** a porta de depuração publicada.

---

## 6.5 Laboratório: Solução de problemas de contêineres

| Campo | Valor |
|-------|-------|
| Seção | 6.5 |
| Tipo | Laboratório de fim de capítulo (avaliável, com avaliação contínua) |
| Identificador | `troubleshooting-lab` |
| Referência | PDF p. 189–191 (solução p. 192–197) |

**Competência praticada:** conferir logs, executar comandos em contêineres, resolver
problemas de rede, configurar contêineres por variáveis de ambiente e substituir
arquivos de configuração por arquivos do host.

**Domine antes:** as duas lições, os exercícios 6.2 e 6.4 e a lição 5.1 (bind).

```bash
lab start troubleshooting-lab
```

```bash
lab grade troubleshooting-lab
```

```bash
lab finish troubleshooting-lab
```

**Pontos de atenção:**
- O `lab start` deixa um **script de avaliação contínua** rodando: mantenha-o num terminal e trabalhe em outro.
- O aplicativo começa **quebrado**. Para cada contêiner ausente ou parado, leia o log e classifique o erro (autenticação no registro, argumentos do comando, resolução de nomes).
- Os logs do proxy trazem informações de rede úteis; leia-os antes de editar a configuração.
- Ao substituir um arquivo de configuração por bind, lembre do rótulo SELinux.
- Rode `lab grade` até passar **antes** de abrir a solução e antes de `lab finish`.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 6.3 Depuração remota](6.3-depuracao-remota.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
