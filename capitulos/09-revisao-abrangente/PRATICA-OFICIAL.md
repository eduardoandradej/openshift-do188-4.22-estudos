# Prática oficial — Capítulo 9

> Ponte para o laboratório de revisão do curso. **Não** reproduz especificações,
> valores, respostas ou soluções. Execute tudo no ambiente oficial da Red Hat, na
> `workstation`, como usuário `student`.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | Tempo de referência | PDF |
|-------|------|---------------------|-------------|---------------------|-----|
| 9.1 | Revisão de objetivos | — | — | — | p. 267–268 |
| 9.2 | Resumo dos objetivos de aprendizado | — | — | — | p. 269–270 |
| 9.3 | Laboratório (revisão abrangente) | `compreview-beeper` | **Sim** (+ avaliação contínua) | 20 min | p. 271–274 (solução p. 275–278) |

Identificador, avaliação e tempo verificados no PDF do Capítulo 9.

**Como esse laboratório funciona:** você recebe uma **especificação** do resultado, sem
passos. O `lab start` copia o código-fonte de um aplicativo de três camadas (interface,
API e banco) e confere o acesso às imagens. A solução oficial se apoia em scripts e
arquivos prontos no diretório de soluções do curso — tente **sem** abri-los.

---

## 9.3 Laboratório: Laboratório da revisão abrangente

| Campo | Valor |
|-------|-------|
| Identificador `lab` | `compreview-beeper` |
| Avaliação | **`lab grade compreview-beeper`** e script de avaliação contínua |
| Tempo de referência | 20 minutos |
| Referência | PDF p. 271–274 (solução p. 275–278) |

**Competências cobradas (resumo autoral):** executar um contêiner a partir de uma imagem
pública, gerenciar o ciclo de vida, construir imagens eficientes em **vários estágios**
(uma API e uma interface web), gerenciar a comunicação por **duas redes do Podman com
DNS**, usar **armazenamento persistente** para o banco e diagnosticar problemas.

| Competência | Revise |
|-------------|--------|
| Redes com DNS e contêiner em duas redes | [2.3](../02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| Banco com volume nomeado e variáveis | [5.3](../05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| Containerfile em vários estágios, usuário e dono dos arquivos | [4.3](../04-imagens-personalizadas/4.3-instrucoes-avancadas.md), [4.5](../04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| Arquivo de configuração copiado para a imagem | [4.1](../04-imagens-personalizadas/4.1-containerfiles-basicos.md) |
| Porta publicada e teste no navegador | [2.5](../02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| Diagnóstico | [6.1](../06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |

```bash
lab start compreview-beeper
```

```bash
lab grade compreview-beeper
```

```bash
lab finish compreview-beeper
```

**Pontos de atenção:**
- Mantenha o **script de avaliação contínua** num terminal e trabalhe em outro; volte a ele **após cada objetivo**.
- Leia a especificação inteira e anote, numa lista, cada nome (redes, volume, contêineres, imagens e tags).
- Os estágios de build têm requisitos de **usuário** e de **dono** dos arquivos: eles existem porque o build precisa gravar no diretório de trabalho.
- O ponto de entrada de cada imagem é pedido de forma específica: use a forma exec.
- Crie os contêineres na ordem das dependências; se a interface sair logo após iniciar, leia o log dela antes de mexer em qualquer outra coisa.
- O teste final é criar um dado pela interface e confirmar que ele **sobrevive** a reiniciar e recriar os contêineres.
- Se precisar de mais de 20 minutos, revise os capítulos correspondentes e repita os [simulados](REVISAO.md).

---

## Depois do laboratório

Registre no [diário de laboratórios](../../progresso/diario-de-laboratorios.md), com o
tempo gasto, e revise a lista de [dificuldades identificadas](../../progresso/dificuldades-identificadas.md).

---
[← 9.1 Revisão abrangente](9.1-revisao-abrangente.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
