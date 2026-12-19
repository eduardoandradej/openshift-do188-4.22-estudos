# Objetivos de aprendizagem e relação com o EX188

## Como ler este arquivo

| Marca | Significado |
|-------|-------------|
| ✅ **Confirmado** | Verificado no PDF do curso |
| 🔎 **A confirmar** | 📘 Baseado no conhecimento público sobre o EX188; **conferir** na página oficial do exame antes de usar como referência |
| ➕ **Complementar** | Ajuda na prática, mas não é objetivo declarado |

> Não há aqui perguntas reais de exame nem promessa de correspondência com questões
> específicas. A página oficial do exame não foi consultada nesta sessão (rede
> restrita); por isso as áreas do EX188 estão marcadas como 🔎.

## 1. Objetivos dos capítulos (✅ confirmados)

| Cap. | Objetivo (linguagem própria) | PDF | Estudado? |
|------|------------------------------|-----|-----------|
| 1 | Descrever contêineres e como diferem de VMs | p. 12–13 | [ ] |
| 1 | Descrever orquestração e os recursos do OpenShift | p. 12, 19 | [ ] |
| 2 | Executar um serviço conteinerizado com o Podman | p. 26 | [ ] |
| 2 | Descrever como os contêineres se comunicam entre si | p. 34 | [ ] |
| 2 | Expor portas para acessar serviços | p. 40 | [ ] |
| 2 | Explorar contêineres em execução | p. 46 | [ ] |
| 2 | Listar, parar e excluir contêineres | p. 54 | [ ] |
| 3 | Navegar em registros de contêiner | p. 71 | [ ] |
| 3 | Fazer pull e gerenciar imagens de contêiner | p. 80 | [ ] |
| 4 | Criar um Containerfile com comandos básicos | p. 97 | [ ] |
| 4 | Criar um Containerfile com práticas recomendadas | p. 107 | [ ] |
| 4 | Executar contêineres sem raiz | p. 121 | [ ] |
| 5 | Descrever como montar volumes e seus casos de uso comuns | p. 141 | [ ] |
| 5 | Compilar bancos de dados conteinerizados | p. 150 | [ ] |
| 6 | Ler logs e resolver problemas comuns de contêineres | p. 170 | [ ] |
| 6 | Configurar um depurador remoto durante o desenvolvimento | p. 180 | [ ] |
| 7 | Descrever o Compose e seus casos de uso comuns | p. 200 | [ ] |
| 7 | Configurar um ambiente de desenvolvedor reproduzível com o Compose | p. 211 | [ ] |
| 8 | Implantar um aplicativo no OpenShift | p. 233 | [ ] |
| 8 | Implantar um aplicativo de vários pods no OpenShift e torná-lo disponível externamente | p. 247 | [ ] |

### Competências do laboratório de revisão (✅ PDF p. 271)

O laboratório 9.3 é apresentado como validação para o EX188 e cobra, em linguagem própria:

| Competência | Capítulos | Pratiquei? |
|-------------|-----------|------------|
| Executar um contêiner a partir de uma imagem pública | 2, 3 | [ ] |
| Gerenciar o ciclo de vida de um contêiner | 2 | [ ] |
| Construir imagens eficientes (vários estágios) | 4 | [ ] |
| Criar e publicar imagens | 3, 4 | [ ] |
| Comunicação entre contêineres e redes do Podman | 2 | [ ] |
| Solucionar problemas de contêineres | 6 | [ ] |
| Usar armazenamento de contêiner | 5 | [ ] |

Treino: [simulados do capítulo 9](../capitulos/09-revisao-abrangente/REVISAO.md).

## 2. Áreas prováveis do EX188 × capítulos (🔎 a confirmar)

| Área (🔎) | Capítulos do DO188 | Material |
|-----------|--------------------|----------|
| Implementar imagens com Podman (Containerfile, build, tag, push) | 3, 4 | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md), [4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md), [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| Gerenciar imagens (pull, inspect, registros) | 3 | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| Executar e gerenciar contêineres (portas, ambiente, ciclo de vida) | 2 | [2.1](../capitulos/02-nocoes-basicas-do-podman/2.1-criacao-de-conteineres.md), [2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md) |
| Redes de contêineres | 2 | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md), [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| Armazenamento persistente | 5 | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md), [5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| Diagnóstico de contêineres | 6 | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md), [6.3](../capitulos/06-solucao-de-problemas/6.3-depuracao-remota.md) |
| Aplicações de vários contêineres | 7 | [7.1](../capitulos/07-aplicativos-com-compose/7.1-visao-geral-do-compose.md), [7.3](../capitulos/07-aplicativos-com-compose/7.3-ambientes-de-desenvolvedor-com-compose.md) |
| Implantar no OpenShift/Kubernetes | 8 | [8.1](../capitulos/08-orquestracao-openshift-kubernetes/8.1-implantacao-de-aplicativos-no-openshift.md), [8.3](../capitulos/08-orquestracao-openshift-kubernetes/8.3-aplicativos-com-varios-pods.md) |

## 3. Complementares (➕)

- ➕ Quadlets e `loginctl enable-linger` ([2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md)).
- ➕ Skopeo para inspeção e cópia remotas ([3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md)).

---
[Índice geral](../README.md)
