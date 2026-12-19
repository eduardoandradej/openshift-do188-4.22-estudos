# Prática oficial — Capítulo 8

> Ponte para as atividades do curso. **Não** reproduz enunciados, passos, respostas
> ou soluções. Execute tudo no ambiente oficial da Red Hat, na `workstation`, como
> usuário `student`. Usuários do cluster, senhas, projetos e imagens estão no
> enunciado de cada atividade.

## Visão geral

| Seção | Tipo | Identificador `lab` | `lab grade` | PDF |
|-------|------|---------------------|-------------|-----|
| 8.2 | Exercício orientado | `openshift-applications` | Não | p. 243–246 |
| 8.4 | Exercício orientado | `openshift-multipod` | Não | p. 253–256 |
| 8.5 | Laboratório | `openshift-lab` | **Sim** (+ avaliação contínua) | p. 257–259 (solução p. 260–264) |

Identificadores e `lab grade` verificados no PDF do Capítulo 8. As três atividades usam
o **cluster** OpenShift do laboratório: se `oc login` falhar logo após iniciar o ambiente,
aguarde o cluster ficar disponível (ver [ambiente oficial](../../00-comecar-aqui/ambiente-oficial-red-hat.md)).

---

## 8.2 Exercício orientado: Implantação de aplicativos no OpenShift

| Campo | Valor |
|-------|-------|
| Seção | 8.2 |
| Tipo | Exercício orientado |
| Identificador | `openshift-applications` |
| Referência | PDF p. 243–246 |

**Competência praticada:** verificar o estado de aplicativos e modificar um Service pelo
console web; verificar e implantar aplicativos pela CLI `oc`.

**Domine antes:** [lição 8.1](8.1-implantacao-de-aplicativos-no-openshift.md), em especial `port` × `targetPort`.

```bash
lab start openshift-applications
```

```bash
lab finish openshift-applications
```

**Pontos de atenção:**
- Confirme o **projeto** e o **contexto** antes de qualquer comando (`oc whoami --show-context`).
- Antes de mudar o Service, leia o Containerfile e o script do cliente: eles dizem qual URL e porta o cliente usa.
- Ao alterar a porta do serviço, pense em **quem** precisa saber da mudança.
- Lembre que variáveis de um pod não se alteram em execução: recrie o pod.

---

## 8.4 Exercício orientado: Aplicativos com vários pods

| Campo | Valor |
|-------|-------|
| Seção | 8.4 |
| Tipo | Exercício orientado |
| Identificador | `openshift-multipod` |
| Referência | PDF p. 253–256 |

**Competência praticada:** criar implantações pela CLI (incluindo gerar e editar o YAML),
configurar a rede entre aplicativo e banco e expor o aplicativo para acesso externo.

**Domine antes:** [lição 8.3](8.3-aplicativos-com-varios-pods.md), Parte C.

```bash
lab start openshift-multipod
```

```bash
lab finish openshift-multipod
```

**Pontos de atenção:**
- Ao editar o YAML gerado, a indentação de `env:` precisa ficar no nível do contêiner.
- O aplicativo encontra o banco pelo **nome do Service**: crie o Service antes de configurar o aplicativo.
- `oc get route` mostra o nome de host a usar no navegador.
- Se um pod ficar em `ContainerCreating`, espere e repita `oc get pod`.

---

## 8.5 Laboratório: Orquestração de contêineres com o Kubernetes e o OpenShift

| Campo | Valor |
|-------|-------|
| Seção | 8.5 |
| Tipo | Laboratório de fim de capítulo (avaliável, com avaliação contínua) |
| Identificador | `openshift-lab` |
| Referência | PDF p. 257–259 (solução p. 260–264) |

**Competência praticada:** verificar e corrigir objetos Service e Deployment escritos por
outra pessoa, implantar objetos e restabelecer um aplicativo de duas camadas.

**Domine antes:** as duas lições, os exercícios 8.2 e 8.4 e a
[lição 6.1](../06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) (método de diagnóstico).

```bash
lab start openshift-lab
```

```bash
lab grade openshift-lab
```

```bash
lab finish openshift-lab
```

**Pontos de atenção:**
- O `lab start` deixa um **script de avaliação contínua** rodando: mantenha-o num terminal e trabalhe em outro.
- Os arquivos YAML fornecidos **podem conter erros**: leia a mensagem do `oc create` com atenção — ela costuma apontar o campo.
- No Service, confira as três peças: nome, `port`/`targetPort` e `selector`; valide com `oc describe svc` (Endpoints).
- A ordem de inicialização importa: se a camada de interface subiu antes da API, reinicie-a pelos pods.
- Se errar um objeto, exclua e recrie a partir do arquivo.

---

## Depois do laboratório

Faça o [desafio autoral](DESAFIO-AUTORAL.md) e registre no
[diário de laboratórios](../../progresso/diario-de-laboratorios.md).

---
[← 8.3 Aplicativos com vários pods](8.3-aplicativos-com-varios-pods.md) | [Índice do capítulo](README.md) | [Próximo: Desafio autoral →](DESAFIO-AUTORAL.md)
