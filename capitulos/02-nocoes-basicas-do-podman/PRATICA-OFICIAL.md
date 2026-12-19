# Prática oficial — Capítulo 2

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`. Os nomes de contêineres, redes e arquivos estão no enunciado de
> cada atividade.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 2.2 | Exercício orientado | `basics-creating` | Não | p. 31–33 |
| 2.4 | Teste | — (sem comando `lab`) | — | p. 37–39 |
| 2.6 | Exercício orientado | `basics-exposing` | Não | p. 42–45 |
| 2.8 | Exercício orientado | `basics-accessing` | Não | p. 51–53 |
| 2.10 | Exercício orientado | `basics-lifecycle` | Não | p. 61–63 |
| 2.11 | Laboratório | `basics-podman` | **Sim** | p. 64–65 (solução p. 66–68) |

Identificadores e `lab grade` verificados no PDF do Capítulo 2. As imagens das
atividades vêm de `registry.lab.example.com:8443`.

---

## 2.2 Exercício orientado: Criação de contêineres com o Podman

| Campo | Valor |
|-------|-------|
| Seção | 2.2 |
| Tipo | Exercício orientado |
| Identificador | `basics-creating` |
| Referência | PDF p. 31–33 |

**Competência praticada:** criar contêineres com `podman run` usando combinações de
nome, remoção automática, segundo plano, variáveis de ambiente e porta publicada.

**Domine antes:** [lição 2.1](2.1-criacao-de-conteineres.md), Partes C e D.

```bash
lab start basics-creating
```

```bash
lab finish basics-creating
```

**Pontos de atenção:**
- Depois de cada `podman run`, preveja se o contêiner aparece em `podman ps`, em `podman ps -a` ou em nenhum dos dois.
- Observe a coluna de portas de um servidor em segundo plano e relacione com a opção `-p` usada.

---

## 2.4 Teste: Noções básicas de redes de contêineres

| Campo | Valor |
|-------|-------|
| Seção | 2.4 |
| Tipo | Teste |
| Referência | PDF p. 37–39 |

**Competência praticada:** escolher o comando `podman network` certo para cada
situação e prever o efeito de redes isoladas, DNS e `network connect`.

**Domine antes:** [lição 2.3](2.3-redes-de-conteineres.md).

**Pontos de atenção:** atenção à sintaxe exata das opções de `podman network create`
e à ordem dos argumentos de `podman network connect` (rede antes do contêiner).

---

## 2.6 Exercício orientado: Acesso aos serviços de rede conteinerizados

| Campo | Valor |
|-------|-------|
| Seção | 2.6 |
| Tipo | Exercício orientado |
| Identificador | `basics-exposing` |
| Referência | PDF p. 42–45 |

**Competência praticada:** fazer dois aplicativos conversarem por uma rede do Podman,
por IP e por nome, e expor o resultado ao host.

**Domine antes:** [lição 2.3](2.3-redes-de-conteineres.md) e [lição 2.5](2.5-acesso-a-servicos-de-rede.md).

```bash
lab start basics-exposing
```

```bash
lab finish basics-exposing
```

**Pontos de atenção:**
- Antes de criar os contêineres, leia os arquivos de código e de build da atividade para descobrir em que porta cada aplicativo escuta e como um descobre o outro.
- Compare o campo de DNS da rede padrão com o da rede criada.
- Se o template de `inspect` falhar, lembre do problema do hífen e da forma com `index`.

---

## 2.8 Exercício orientado: Acesso aos contêineres

| Campo | Valor |
|-------|-------|
| Seção | 2.8 |
| Tipo | Exercício orientado |
| Identificador | `basics-accessing` |
| Referência | PDF p. 51–53 |

**Competência praticada:** investigar um serviço que não responde como esperado
lendo configuração e logs **dentro** do contêiner e corrigindo em tempo de execução.

**Domine antes:** [lição 2.7](2.7-acesso-aos-conteineres.md).

```bash
lab start basics-accessing
```

```bash
lab finish basics-accessing
```

**Pontos de atenção:**
- Use os logs como fonte primária: eles costumam apontar o caminho que o servidor tentou usar.
- Decida conscientemente entre `podman exec` e `podman cp` para cada leitura ou alteração.
- Lembre que a correção vive na camada do contêiner.

---

## 2.10 Exercício orientado: Gerenciamento do ciclo de vida de contêineres

| Campo | Valor |
|-------|-------|
| Seção | 2.10 |
| Tipo | Exercício orientado |
| Identificador | `basics-lifecycle` |
| Referência | PDF p. 61–63 |

**Competência praticada:** levar contêineres por todos os estados e consultar cada
estado com `podman inspect`.

**Domine antes:** [lição 2.9](2.9-ciclo-de-vida-de-conteineres.md).

```bash
lab start basics-lifecycle
```

```bash
lab finish basics-lifecycle
```

**Pontos de atenção:**
- Cronometre um `podman stop` em um processo que ignora SIGTERM e relacione o tempo com a cortesia padrão.
- Observe a mensagem de erro de `podman rm` em um contêiner em execução antes de usar `-f`.

---

## 2.11 Laboratório: Noções básicas do Podman

| Campo | Valor |
|-------|-------|
| Seção | 2.11 |
| Tipo | Laboratório de fim de capítulo (avaliável) |
| Identificador | `basics-podman` |
| Referência | PDF p. 64–65 (solução p. 66–68) |

**Competência praticada:** gerenciar contêineres locais, copiar arquivos nos dois
sentidos, conectar contêineres de aplicativo por uma rede do Podman e publicar uma
porta para o host.

**Domine antes:** as quatro lições do capítulo e os exercícios 2.2, 2.6, 2.8 e 2.10.

```bash
lab start basics-podman
```

```bash
lab grade basics-podman
```

```bash
lab finish basics-podman
```

**Pontos de atenção:**
- Trabalhe com **consulta reduzida**: leia o enunciado, feche o livro e use só as lições e a [consulta rápida](../../consulta-rapida/comandos-podman.md).
- Antes de cada `podman cp`, decida a direção e qual lado leva o prefixo `CONTEINER:`.
- Pense no que precisa existir **antes** de criar um contêiner com `--net`.
- Se o cliente não falar com o servidor, diagnostique na ordem: nome → rede → porta.
- Rode `lab grade` até passar **antes** de abrir a solução e **antes** de `lab finish`.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre tudo no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 2.9 Ciclo de vida](2.9-ciclo-de-vida-de-conteineres.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
