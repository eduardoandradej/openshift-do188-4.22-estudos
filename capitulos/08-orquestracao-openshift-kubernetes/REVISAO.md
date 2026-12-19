# Revisão — Capítulo 8

Questões **autorais** que integram as seções 8.1 e 8.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. O que o OpenShift acrescenta ao Kubernetes? Cite três itens.
2. Qual a relação entre projeto e namespace?
3. Explique `spec` × `status` com um exemplo.
4. O que é o loop de controle?
5. Por que um Service ClusterIP não basta para um usuário no navegador?
6. O que a estratégia `RollingUpdate` garante?

## Parte 2 — Comandos

7. Gere o YAML de um pod `teste` com a imagem `IMG`, porta 8080 e a variável `MODO=dev`, sem criá-lo.
8. Crie uma implantação `api` com 2 réplicas e porta 8080 e exponha-a dentro do cluster.
9. Exponha o serviço `api` para fora do cluster e descubra o host.
10. Liste só os pods com o rótulo `app=api` e veja os logs de um deles.
11. Como descobrir onde fica o campo de variáveis de ambiente de um Deployment?

## Parte 3 — Diagnóstico

12. `oc describe svc api` mostra `Endpoints: <none>`. Causa e verificação?
13. O Service tem Endpoints, mas os clientes recebem *connection refused*. Que campo conferir?
14. Um Deployment é recusado com `selector does not match template labels`. O que corrigir?
15. A interface está em `CrashLoopBackOff` porque subiu antes da API, que agora está pronta. Como resolver?
16. Você excluiu um pod de uma implantação e ele "voltou" com outro nome. Isso é erro?

---

<details>
<summary>Respostas comentadas</summary>

1. Gerenciamento remoto, monitoramento e auditoria, mais segurança, ciclo de vida de aplicativos, autoatendimento para desenvolvedores (qualquer três).
2. Projeto é o recurso do OpenShift equivalente ao namespace do Kubernetes.
3. `spec.replicas: 3` é o desejado; `status` mostra quantas réplicas estão de fato prontas.
4. Controladores comparam o estado atual com o desejado e agem até coincidirem.
5. ClusterIP só é alcançável dentro do cluster; para fora é preciso uma Route.
6. Troca gradual dos pods na atualização da imagem, sem indisponibilidade, com reversão possível.
7. `oc run teste --image=IMG --port=8080 --env MODO=dev --dry-run=client -o yaml`.
8. `oc create deployment api --image=IMG --port=8080 --replicas=2` e `oc expose deployment api`.
9. `oc expose service api` e `oc get route api`.
10. `oc get pod -l app=api` e `oc logs NOME-DO-POD`.
11. `oc explain deployment.spec.template.spec.containers.env`.
12. O `selector` não bate com os rótulos dos pods; compare `oc describe svc` (Selector) com `oc get pod --show-labels`.
13. `targetPort`: precisa ser a porta em que o contêiner escuta.
14. Tornar `spec.selector.matchLabels` subconjunto de `spec.template.metadata.labels`.
15. Excluir os pods da interface (`oc delete pod -l app=...`); o Deployment os recria.
16. Não: é o controlador mantendo o número de réplicas.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Arquitetura, pod e projeto | [ ] | [ ] |
| Imperativo × declarativo | [ ] | [ ] |
| Service (`port`, `targetPort`, `selector`) | [ ] | [ ] |
| Deployment e rótulos | [ ] | [ ] |
| Route e acesso externo | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
