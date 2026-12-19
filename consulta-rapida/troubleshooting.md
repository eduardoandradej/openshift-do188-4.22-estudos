# Troubleshooting — sintoma → causa → verificação

| Sintoma | Causa provável | Como verificar | Lição |
|---------|----------------|----------------|-------|
| `curl` rc 6 entre contêineres | Rede sem DNS ou redes diferentes | `podman inspect C -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'`; `podman network inspect R --format '{{.DNSEnabled}}'` | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| `curl` rc 7 | Contêiner parado, porta errada ou só no loopback | `podman ps`; `podman port C` | [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| `"pasta" is not supported: invalid network mode` | Contêiner sem raiz criado sem `--net` | Lista de redes vazia no `inspect` → recriar com `--net` | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| "Connection reset by peer" em `localhost` | `localhost` → IPv6 | `curl -4` ou `127.0.0.1` | [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| `bad character U+002D '-'` no `--format` | Hífen no nome da rede | Use `index .NetworkSettings.Networks "nome"` | [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| Nome de contêiner "em uso" com `ps` vazio | Contêiner parado com o mesmo nome | `podman ps -a` | [2.1](../capitulos/02-nocoes-basicas-do-podman/2.1-criacao-de-conteineres.md) |
| `stop` demora 10 s | Processo ignora SIGTERM | Aviso de SIGKILL; use `--time` ou `kill` | [2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md) |
| Serviço de usuário para no logout | Sem linger | `loginctl enable-linger` | [2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md) |
| `rmi` só mostra `Untagged` | Outras tags no mesmo ID | `podman images --format '{{.ID}} {{.Repository}}:{{.Tag}}'` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| `image is in use by a container` | Contêiner (até parado) usa a imagem | `podman ps -a --filter ancestor=ID` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| Imagem "sumiu" | Armazenamento de root × de usuário | Compare `podman images` e `sudo podman images` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| `push` recusado | Registro errado no nome, sem login ou sem permissão | `podman images` (nome completo); `podman login --get-login REG` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| `run` sem comando falha com rc 125 | Imagem sem `Cmd`/`Entrypoint` (ex.: vinda de `import`) | `podman image inspect I --format '{{.Config.Cmd}} {{.Config.Entrypoint}}'` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| Variável vazia apesar de `--build-arg` | `ARG` não repetido no estágio / sem `ENV` | `podman image inspect I --format '{{.Config.Env}}'` | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| Build refaz tudo a cada mudança | Ordem de instruções ruim | Primeira linha sem `Using cache` | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| `cannot setresuid` | Sem intervalos subuid/subgid | `grep USUARIO /etc/subuid /etc/subgid` | [4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| Não abre porta < 1024 sem raiz | Portas privilegiadas | Use porta alta + `-p` | [4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| Bind dá "permissão negada" ou 404 | Rótulo SELinux ou permissões | `ls -Zd DIR`; `podman unshare ls -l DIR` → `:Z`/`:z` ou ajustar modo | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| Imagem não diminuiu após limpar cache | Limpeza em `RUN` separado | `podman image tree I` | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| Banco vazio após recriar o contêiner | Sem volume no diretório de dados | `podman inspect C --format '{{.Mounts}}'` | [5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| Banco restaurado de `volume export` não inicia | Exportado com o banco rodando | Exporte parado ou use `pg_dump` | [5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| `-p` certo e sem resposta | Aplicativo escuta em `127.0.0.1` ou em outra porta | Log do aplicativo; `podman port C`; `nsenter ... ss -pant` | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| Contêiner em `Created` e logs vazios | Comando/entrypoint inválido; nunca executou | `podman inspect C --format '{{.State.Error}}'`; `podman events` | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| Logs vazios com o processo rodando | Saída em buffer (ex.: Python sem `-u`) | `python3 -u` ou `PYTHONUNBUFFERED=1` | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| Depurador não conecta | `--inspect` escuta em `127.0.0.1` | Log: `Debugger listening on ws://...` | [6.3](../capitulos/06-solucao-de-problemas/6.3-depuracao-remota.md) |
| Serviço do Compose não resolve outro | Sem rede em comum | Compare `networks:` dos serviços; `getent hosts NOME` no contêiner | [7.1](../capitulos/07-aplicativos-com-compose/7.1-visao-geral-do-compose.md) |
| Mudança no `compose.yaml` não aparece | Contêiner não foi recriado | `podman-compose down` + `up -d` | [7.3](../capitulos/07-aplicativos-com-compose/7.3-ambientes-de-desenvolvedor-com-compose.md) |
| `podman compose` sem provedor | `podman-compose` não instalado | `podman-compose --version` | [7.3](../capitulos/07-aplicativos-com-compose/7.3-ambientes-de-desenvolvedor-com-compose.md) |
| `selector does not match template labels` | Rótulos do Deployment desalinhados | Compare `spec.selector.matchLabels` e `spec.template.metadata.labels` | [8.3](../capitulos/08-orquestracao-openshift-kubernetes/8.3-aplicativos-com-varios-pods.md) |
| Service com `Endpoints: <none>` | `selector` não bate com os pods | `oc describe svc S`; `oc get pod --show-labels` | [8.1](../capitulos/08-orquestracao-openshift-kubernetes/8.1-implantacao-de-aplicativos-no-openshift.md) |
| Service com Endpoints, mas conexão recusada | `targetPort` diferente da porta do contêiner | `oc describe svc S` (TargetPort) | [8.1](../capitulos/08-orquestracao-openshift-kubernetes/8.1-implantacao-de-aplicativos-no-openshift.md) |
| Pod em `CrashLoopBackOff` | App falha ao iniciar (ex.: dependência ainda ausente) | `oc logs POD`; depois `oc delete pod -l app=X` | [8.3](../capitulos/08-orquestracao-openshift-kubernetes/8.3-aplicativos-com-varios-pods.md) |
| nginx (proxy) sai com *host not found in upstream* | Destino do `proxy_pass` ainda não existe ou está em outra rede | `podman logs UI`; crie a API e reinicie a interface | [9.1](../capitulos/09-revisao-abrangente/9.1-revisao-abrangente.md) |
| `RUN` do estágio de build falha com "permission denied" | Imagem de build roda sem raiz | `podman image inspect I --format '{{.Config.User}}'` → `USER root` ou `COPY --chown` | [9.1](../capitulos/09-revisao-abrangente/9.1-revisao-abrangente.md) |
| `lab start` falha na API / `oc login` dá `error: EOF` | Cluster ainda iniciando | Aguardar até ~20 min e repetir | [Ambiente](../00-comecar-aqui/ambiente-oficial-red-hat.md) |

## Ordem de diagnóstico de conectividade

1. **Contêiner vivo?** `podman ps` / `.State.Status`.
2. **Nome resolve?** Mesma rede, DNS habilitado (rc 6 se não).
3. **Porta certa?** Porta do contêiner no serviço, `podman port` para o host (rc 7 se não).
4. **Interface certa?** Publicado em `127.0.0.1` só atende o próprio host.
5. **IPv4 × IPv6?** `curl -4`.

---
[Índice geral](../README.md)
