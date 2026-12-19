# Preparação para os laboratórios

| Campo | Valor |
|-------|-------|
| Referência | Introdução — *Realização de exercícios de laboratório*, PDF p. 10–11 |

## Tipos de atividade

| Tipo | Como funciona | `lab grade`? |
|------|---------------|--------------|
| **Teste** | Verificação de conhecimento, quando a prática não é viável ou necessária | Não |
| **Exercício orientado** | Prática passo a passo logo após uma seção conceitual | Não |
| **Laboratório de fim de capítulo** | Etapas de alto nível baseadas nos exercícios do capítulo, sem cada comando; há solução comentada | Sim* |
| **Revisão abrangente** (Cap. 9) | Você recebe a orientação do resultado, sem os passos; pode cobrir o curso inteiro | Sim* |

\* A introdução só cita `start` e `finish`. A ação `grade` aparece nos enunciados
dos laboratórios avaliáveis; cada `PRATICA-OFICIAL.md` registra onde ela foi
confirmada no PDF. Os laboratórios 3.5, 4.7 (e outros a confirmar) também trazem um
**script de avaliação contínua**, que mostra o progresso enquanto você trabalha.

## O comando `lab`

Formato: `lab <ação> <atividade>`, executado na `workstation` como `student`.

| Ação | O que faz |
|------|-----------|
| `start` | Verifica e prepara os recursos: configurações, criação de recursos, serviços de pré-requisito e resultados de atividades anteriores. Permite fazer qualquer atividade **sem ter feito as anteriores** |
| `grade` | Avalia o trabalho (só em atividades avaliáveis) e lista critérios com `PASS`/`FAIL` |
| `finish` | Limpa os recursos da atividade. A atividade pode ser repetida quantas vezes quiser |

Ordem segura:

```text
lab start X  ->  fazer a atividade  ->  lab grade X (se houver)  ->  lab finish X
```

⚠️ Rodar `finish` antes de `grade` apaga exatamente o que seria avaliado.

**Tab completion:** `lab start` + Tab duas vezes lista as atividades disponíveis.
Use isso para conferir o identificador indicado em cada `PRATICA-OFICIAL.md`.

## Reconhecimento no primeiro acesso

Não há exercício oficial na introdução. No primeiro acesso à `workstation`, confira:

```bash
hostname; whoami
```

```bash
podman --version
```

```bash
skopeo --version; oc version --client
```

O que observar: a edição de referência usa **Podman 5**. Se a versão for outra,
anote no [diário](../progresso/diario-de-laboratorios.md), porque algumas saídas
mudam entre versões.

## Problemas de rotina

| Sintoma | Causa provável | O que fazer |
|---------|----------------|-------------|
| `lab start` falha ao verificar a API do OpenShift logo após ligar o ambiente | Cluster ainda iniciando (até ~20 min) | Aguardar e repetir; não recriar nada |
| `oc login` responde `error: EOF` | Mesmo caso acima | Idem |
| `podman run` falha com conflito de nome | Contêiner de uma tentativa anterior com o mesmo nome | `podman ps -a`; remover o antigo ou rodar `lab finish` e começar de novo |
| `podman pull` não encontra a imagem | Nome curto ou registro errado | Usar o nome completo (`registry.lab.example.com:8443/...`) |
| Porta já em uso ao publicar com `-p` | Outro contêiner usa a mesma porta do host | `podman ps` e `podman port -a` |

## Checklist de execução

**Antes**
- [ ] Li as lições da seção e o bloco da atividade em `PRATICA-OFICIAL.md`.
- [ ] Sei explicar cada opção de `podman` que a atividade vai usar.
- [ ] `lab start <atividade>` terminou sem erro.

**Durante**
- [ ] Leio a saída de cada comando antes de seguir.
- [ ] Verifico cada mudança (`podman ps`, `podman inspect`, `curl`).
- [ ] Se travar, volto à Parte C da lição antes de abrir a solução.

**Depois**
- [ ] `lab grade <atividade>` com tudo `PASS` (quando aplicável).
- [ ] `lab finish <atividade>` executado.
- [ ] Desafio autoral do capítulo feito, com recursos `estudo-*`, e limpo.
- [ ] Registro no [diário de laboratórios](../progresso/diario-de-laboratorios.md).
- [ ] Dificuldades anotadas em [dificuldades-identificadas.md](../progresso/dificuldades-identificadas.md).

---
[← Ambiente oficial](ambiente-oficial-red-hat.md) | [Índice](README.md) | [Próximo: Capítulo 1 →](../capitulos/01-introducao-aos-conteineres/README.md)
