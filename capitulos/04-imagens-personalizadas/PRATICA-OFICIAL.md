# Prática oficial — Capítulo 4

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 4.2 | Exercício orientado | `custom-containerfiles` | Não | p. 101–106 |
| 4.4 | Exercício orientado | `custom-advanced` | Não | p. 117–120 |
| 4.6 | Exercício orientado | `custom-rootless` | Não | p. 127–129 |
| 4.7 | Laboratório | `custom-lab` | **Sim** (+ avaliação contínua) | p. 130–132 (solução p. 133–138) |

Identificadores e `lab grade` verificados no PDF do Capítulo 4. As atividades usam
espelhos internos de pacotes e de NPM da sala de aula; por isso algumas usam imagens
de `redhattraining/` em vez das UBI públicas.

---

## 4.2 Exercício orientado: Criar imagens com Containerfiles

| Campo | Valor |
|-------|-------|
| Seção | 4.2 |
| Tipo | Exercício orientado |
| Identificador | `custom-containerfiles` |
| Referência | PDF p. 101–106 |

**Competência praticada:** escrever um Containerfile para um aplicativo Node.js,
usar as instruções comuns e otimizar o número de camadas e o tamanho da imagem.

**Domine antes:** [lição 4.1](4.1-containerfiles-basicos.md).

```bash
lab start custom-containerfiles
```

```bash
lab finish custom-containerfiles
```

**Pontos de atenção:**
- Leia o código do aplicativo e os arquivos de configuração de pacotes antes de escrever qualquer instrução.
- Compare `podman image tree` entre as versões da imagem e explique a diferença no número de camadas.
- Pergunte-se o que muda ao trocar uma base genérica por uma que já traz o runtime.

---

## 4.4 Exercício orientado: Compilar imagens com instruções avançadas de Containerfile

| Campo | Valor |
|-------|-------|
| Seção | 4.4 |
| Tipo | Exercício orientado |
| Identificador | `custom-advanced` |
| Referência | PDF p. 117–120 |

**Competência praticada:** build de vários estágios, `USER`, `WORKDIR`, `ENV` e `VOLUME`
com um aplicativo Python.

**Domine antes:** [lição 4.3](4.3-instrucoes-avancadas.md).

```bash
lab start custom-advanced
```

```bash
lab finish custom-advanced
```

**Pontos de atenção:**
- Descubra no código qual variável de ambiente o aplicativo lê e para quê.
- Decida o que copiar do estágio anterior e **quem deve ser dono** do arquivo copiado.
- Localize o volume anônimo do contêiner e leia o arquivo diretamente do host.

---

## 4.6 Exercício orientado: Podman sem raiz

| Campo | Valor |
|-------|-------|
| Seção | 4.6 |
| Tipo | Exercício orientado |
| Identificador | `custom-rootless` |
| Referência | PDF p. 127–129 |

**Competência praticada:** analisar um ambiente sem raiz sem mapeamento de IDs e
corrigi-lo fornecendo os intervalos de usuário e grupo.

**Domine antes:** [lição 4.5](4.5-podman-sem-raiz.md).

```bash
lab start custom-rootless
```

```bash
lab finish custom-rootless
```

**Pontos de atenção:**
- ⚠️ A atividade usa `sudo` e altera `/etc/subuid` e `/etc/subgid`. Faça a etapa de **restauração** indicada no enunciado antes do `lab finish`.
- Compare o mapeamento visto com e sem `sudo` e explique a diferença.
- Explique por que alterar os intervalos não basta sem o comando que faz o Podman reler a configuração.

---

## 4.7 Laboratório: Imagens personalizadas de contêiner

| Campo | Valor |
|-------|-------|
| Seção | 4.7 |
| Tipo | Laboratório de fim de capítulo (avaliável, com avaliação contínua) |
| Identificador | `custom-lab` |
| Referência | PDF p. 130–132 (solução p. 133–138) |

**Competência praticada:** completar o Containerfile de um aplicativo com build de
vários estágios, executar comandos na build, definir variáveis, diretório de trabalho,
ponto de entrada e usuário de execução.

**Domine antes:** as três lições e os exercícios 4.2, 4.4 e 4.6.

```bash
lab start custom-lab
```

```bash
lab grade custom-lab
```

```bash
lab finish custom-lab
```

**Pontos de atenção:**
- O `lab start` deixa um **script de avaliação contínua** rodando: mantenha-o num terminal e trabalhe em outro.
- Antes de cada instrução, decida em **qual estágio** ela vai e o que o estágio final precisa copiar do primeiro.
- Posicione `USER` considerando quais instruções ainda precisam de root.
- Escolha a instrução que garante que argumentos extras no `podman run` **não** troquem o executável.
- Rode `lab grade` até passar **antes** de abrir a solução e antes de `lab finish`.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 4.5 Podman sem raiz](4.5-podman-sem-raiz.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
