# Resumo — Capítulo 8

Síntese autoral para revisão rápida. Correspondência oficial: seção 8.6 (PDF p. 265).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 8.1 | O OpenShift amplia o Kubernetes; você implanta pods num projeto, de forma imperativa (`oc run`) ou declarativa (YAML + `oc create -f`), e os conecta por Services que escolhem pods por rótulo |
| 8.3 | Deployments mantêm réplicas, aplicam mudanças e atualizam sem parada por meio do loop de controle; Services dão acesso interno e Routes, pelo roteador, dão acesso externo |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 8))
    Plataforma
      cluster e nós
      plano de controle
      projeto = namespace
      console web e oc
    Objetos
      kind apiVersion
      metadata e rótulos
      spec x status
      oc explain
    Pod
      oc run
      dry-run -o yaml
      campos imutáveis
    Deployment
      réplicas
      RollingUpdate
      matchLabels no template
    Rede
      Service ClusterIP
      port e targetPort
      selector
      Route e HAProxy
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `oc login -u USUÁRIO URL_DA_API` · `oc project P` · `oc whoami --show-context` | Acesso e contexto |
| `oc get pod\|deployment\|svc\|route` · `-l chave=valor` | Listar |
| `oc run NOME --image=I --env V=x --port=N` | Pod imperativo |
| `oc create deployment NOME --image=I --port=N --replicas=R` | Implantação |
| `... --dry-run=client -o yaml > arq.yaml` · `oc create -f arq.yaml` | Gerar YAML e criar a partir dele |
| `oc expose pod\|deployment X` | Criar Service |
| `oc expose service X` | Criar Route |
| `oc describe svc X` · `oc logs POD` · `oc explain TIPO.campo` | Diagnosticar e consultar |
| `oc delete pod -l app=X` | Reiniciar os pods de uma implantação |

## Alertas

- ⚠️ `matchLabels` precisa estar contido nos rótulos do template.
- ⚠️ `targetPort` é a porta do **contêiner**; `port` é a do serviço.
- ⚠️ Pods vazios não são reagendados quando um nó falha.
- ⚠️ Service ClusterIP não é acessível de fora: crie uma Route.

## Próximo passo

[Capítulo 9 — Revisão abrangente](../09-revisao-abrangente/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 9 →](../09-revisao-abrangente/README.md)
