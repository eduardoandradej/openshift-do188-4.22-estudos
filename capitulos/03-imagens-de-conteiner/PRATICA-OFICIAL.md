# Prática oficial — Capítulo 3

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`. Credenciais de registro e de cluster estão no enunciado de cada
> atividade e **não** são repetidas aqui.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 3.2 | Exercício orientado | `images-basics` | Não | p. 78–79 |
| 3.4 | Exercício orientado | `images-managing` | Não | p. 86–89 |
| 3.5 | Laboratório | `images-lab` | **Sim** (+ avaliação contínua) | p. 90–91 (solução p. 92–94) |

Identificadores e `lab grade` verificados no PDF do Capítulo 3.

---

## 3.2 Exercício orientado: Registros de imagens de contêiner

| Campo | Valor |
|-------|-------|
| Seção | 3.2 |
| Tipo | Exercício orientado |
| Identificador | `images-basics` |
| Referência | PDF p. 78–79 |

**Competência praticada:** autenticar em registros, mover imagens entre registros e
testar a disponibilidade de uma imagem publicada.

**Domine antes:** [lição 3.1](3.1-registros-de-imagens.md), Partes A e C.

```bash
lab start images-basics
```

```bash
lab finish images-basics
```

**Pontos de atenção:**
- ⚠️ Esta atividade **usa o cluster OpenShift**. Se o ambiente acabou de ligar, aguarde até a API responder (ver [ambiente oficial](../../00-comecar-aqui/ambiente-oficial-red-hat.md#problema-conhecido-cluster-ainda-iniciando-pdf-p-910)).
- Antes de cada `skopeo copy`, liste em quais registros você precisa estar autenticado e por quê.
- Depois do `logout`, explique para si mesmo por que um pull ainda funciona (ou não).

---

## 3.4 Exercício orientado: Gerenciamento de imagens

| Campo | Valor |
|-------|-------|
| Seção | 3.4 |
| Tipo | Exercício orientado |
| Identificador | `images-managing` |
| Referência | PDF p. 86–89 |

**Competência praticada:** compilar, listar, marcar, inspecionar, remover e fazer
backup de imagens locais.

**Domine antes:** [lição 3.3](3.3-gerenciamento-de-imagens.md).

```bash
lab start images-managing
```

```bash
lab finish images-managing
```

**Pontos de atenção:**
- Leia o arquivo de build antes de compilar e preveja o `Cmd` que a imagem terá.
- Observe o prefixo e a tag que o Podman atribui quando você não os informa.
- A cada `rmi`, preveja `Untagged` ou `Deleted` antes de ler a saída.
- Se houver imagens de atividades anteriores, é sinal de `lab finish` esquecido.

---

## 3.5 Laboratório: Imagens de contêiner

| Campo | Valor |
|-------|-------|
| Seção | 3.5 |
| Tipo | Laboratório de fim de capítulo (avaliável, com avaliação contínua) |
| Identificador | `images-lab` |
| Referência | PDF p. 90–91 (solução p. 92–94) |

**Competência praticada:** criar uma imagem a partir de um Containerfile, publicá-la
no repositório de um usuário, acrescentar uma tag e criar um contêiner a partir dela.

**Domine antes:** as duas lições do capítulo e os exercícios 3.2 e 3.4.

```bash
lab start images-lab
```

```bash
lab grade images-lab
```

```bash
lab finish images-lab
```

**Pontos de atenção:**
- O `lab start` deixa um **script de avaliação contínua** rodando: mantenha-o em um terminal e trabalhe em **outro**, voltando a ele após cada objetivo.
- Decida o **nome completo** da imagem antes do `build`, ou marque depois com `podman image tag`.
- Uma tag nova não vai ao registro sozinha: pense no que precisa ser enviado.
- Confira que o contêiner foi criado a partir da **tag pedida**, não de outra.
- Rode `lab grade` até passar **antes** de abrir a solução e antes de `lab finish`.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 3.3 Gerenciamento de imagens](3.3-gerenciamento-de-imagens.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
