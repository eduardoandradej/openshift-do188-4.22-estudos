# Prática oficial — Capítulo 7

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`. Nomes, imagens, variáveis e credenciais estão no enunciado de
> cada atividade.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 7.2 | Teste | — | — | p. 207–208 (solução p. 209–210) |
| 7.4 | Exercício orientado | `compose-environments` | Não | p. 213–220 |
| 7.5 | Laboratório | `compose-lab` | **Sim** (+ avaliação contínua) | p. 221–223 (solução p. 224–230) |

Identificadores e `lab grade` verificados no PDF do Capítulo 7.

---

## 7.2 Teste: Visão geral e casos de uso do Compose

| Campo | Valor |
|-------|-------|
| Seção | 7.2 |
| Tipo | Teste de múltipla escolha |
| Referência | PDF p. 207–208 (solução p. 209–210) |

**Competência praticada:** reconhecer o uso adequado do Compose, ler a saída do
`podman-compose up`, raciocinar sobre redes, portas e volumes a partir de um arquivo e
distinguir os comandos do ciclo de vida.

**Domine antes:** [lição 7.1](7.1-visao-geral-do-compose.md), Partes C e D.

**Pontos de atenção:**
- Na saída do `up`, leia `--net` e `--network-alias` de cada `podman create`: é isso que diz quem resolve quem.
- Separe **porta publicada** (acesso do host) de **comunicação entre serviços** (mesma rede, sem mapeamento).
- Lembre o que acontece quando o arquivo **não declara** redes.
- Há questões de "escolha três": confira cada alternativa contra a lição, não pela intuição.

---

## 7.4 Exercício orientado: Compilação de ambientes de desenvolvedor com o Compose

| Campo | Valor |
|-------|-------|
| Seção | 7.4 |
| Tipo | Exercício orientado |
| Identificador | `compose-environments` |
| Referência | PDF p. 213–220 |

**Competência praticada:** escrever um arquivo do Compose com um banco PostgreSQL e uma
interface pgAdmin, subir o ambiente, conferir contêineres, volumes e logs e consultar
os dados pela interface web.

**Domine antes:** [lição 7.3](7.3-ambientes-de-desenvolvedor-com-compose.md) e
[lição 5.3](../05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) (script de carga do banco).

```bash
lab start compose-environments
```

```bash
lab finish compose-environments
```

**Pontos de atenção:**
- Indentação: cada chave nova entra **dentro** do serviço certo; um erro de espaço muda o significado.
- A montagem bind dos scripts usa caminho **relativo** ao `compose.yaml` e o rótulo SELinux.
- No pgAdmin, o host do banco é o **nome do serviço** na rede do Compose, não `localhost`.
- Depois do `up`, liste os volumes: além do declarado, aparecem anônimos.

---

## 7.5 Laboratório: Aplicativos de vários contêineres com Compose

| Campo | Valor |
|-------|-------|
| Seção | 7.5 |
| Tipo | Laboratório de fim de capítulo (avaliável, com avaliação contínua) |
| Identificador | `compose-lab` |
| Referência | PDF p. 221–223 (solução p. 224–230) |

**Competência praticada:** completar um arquivo do Compose de três serviços (interface,
back-end e servidor simulado) com montagens bind, variáveis de ambiente, redes isoladas
e porta publicada, recarregando o arquivo a cada mudança.

**Domine antes:** as duas lições, o exercício 7.4 e a [lição 6.1](../06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md).

```bash
lab start compose-lab
```

```bash
lab grade compose-lab
```

```bash
lab finish compose-lab
```

**Pontos de atenção:**
- O `lab start` deixa um **script de avaliação contínua** rodando: mantenha-o num terminal e trabalhe em outro.
- **Não altere** o campo `name` do arquivo fornecido: o avaliador depende dele.
- O servidor simulado espera dois diretórios de configuração; monte o diretório pai deles no destino que o enunciado indica.
- Desenhe as redes antes: quem precisa falar com quem, e quem **não** deve se enxergar.
- A URL de serviço que o back-end recebe por variável usa **nome do serviço** e **porta do contêiner**, não a porta publicada.
- Após cada alteração, derrube e suba de novo; confira com `podman-compose ps` e os logs.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 7.3 Ambientes de desenvolvedor](7.3-ambientes-de-desenvolvedor-com-compose.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
