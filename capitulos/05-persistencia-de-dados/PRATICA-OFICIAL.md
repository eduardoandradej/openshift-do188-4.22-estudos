# Prática oficial — Capítulo 5

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`. Nomes, variáveis e credenciais de banco estão no enunciado de
> cada atividade.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 5.2 | Exercício orientado | `persisting-mounting` | Não | p. 147–149 |
| 5.4 | Exercício orientado | `persisting-databases` | Não | p. 155–162 |
| 5.5 | Laboratório | `persisting-lab` | **Sim** | p. 163–164 (solução p. 165–167) |

Identificadores e `lab grade` verificados no PDF do Capítulo 5. Diferente dos
capítulos 3 e 4, o laboratório 5.5 **não** menciona avaliação contínua.

---

## 5.2 Exercício orientado: Montagem de volumes

| Campo | Valor |
|-------|-------|
| Seção | 5.2 |
| Tipo | Exercício orientado |
| Identificador | `persisting-mounting` |
| Referência | PDF p. 147–149 |

**Competência praticada:** injetar arquivos num contêiner por montagem bind e por
volume; diagnosticar permissões com `podman unshare`; criar e popular volume nomeado.

**Domine antes:** [lição 5.1](5.1-montagem-de-volumes.md), Partes A e C.

```bash
lab start persisting-mounting
```

```bash
lab finish persisting-mounting
```

**Pontos de atenção:**
- Leia o Containerfile da imagem usada: descubra **com que usuário** o servidor roda e qual diretório ele serve.
- Quando o servidor responder com erro, leia os logs antes de mexer em qualquer coisa.
- Compare `ls -l` normal e `podman unshare ls -l` no mesmo diretório e explique a diferença.

---

## 5.4 Exercício orientado: Trabalho com bancos de dados

| Campo | Valor |
|-------|-------|
| Seção | 5.4 |
| Tipo | Exercício orientado |
| Identificador | `persisting-databases` |
| Referência | PDF p. 155–162 |

**Competência praticada:** banco PostgreSQL com dados efêmeros e depois persistentes,
carga de esquema na criação, uso do `psql`, acesso por outro contêiner (pgAdmin) na
rede e migração para uma versão mais nova do PostgreSQL.

**Domine antes:** [lição 5.3](5.3-trabalho-com-bancos-de-dados.md).

```bash
lab start persisting-databases
```

```bash
lab finish persisting-databases
```

**Pontos de atenção:**
- Descubra em que diretório a imagem procura scripts de inicialização e que tipo de arquivo ela executa.
- Depois de cada recriação do contêiner, preveja se os dados ainda estarão lá.
- A parte com pgAdmin usa o **navegador** da `workstation`; o pgAdmin alcança o banco pelo nome, na rede.
- Na migração, valide os dados no banco novo **antes** de remover o antigo e seu volume.

---

## 5.5 Laboratório: Como tornar dados persistentes

| Campo | Valor |
|-------|-------|
| Seção | 5.5 |
| Tipo | Laboratório de fim de capítulo (avaliável) |
| Identificador | `persisting-lab` |
| Referência | PDF p. 163–164 (solução p. 165–167) |

**Competência praticada:** criar um volume, importar dados nele e usá-lo num
aplicativo de três contêineres (banco, back-end e front-end).

**Domine antes:** as duas lições e os exercícios 5.2 e 5.4.

```bash
lab start persisting-lab
```

```bash
lab grade persisting-lab
```

```bash
lab finish persisting-lab
```

**Pontos de atenção:**
- Os contêineres se encontram **pelo nome**: respeite os nomes pedidos e a rede comum.
- A **ordem de início** importa (banco → back-end → front-end); se o aplicativo parar de responder, recomece nessa ordem.
- Se um contêiner sair logo após iniciar, `podman logs` é o primeiro passo (capítulo 6).
- Confira os dados importados pelo aplicativo, não só pelo banco.
- Rode `lab grade` até passar **antes** de abrir a solução e antes de `lab finish`.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 5.3 Bancos de dados](5.3-trabalho-com-bancos-de-dados.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
