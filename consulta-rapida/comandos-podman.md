# Comandos Podman e Skopeo por tarefa

Referência rápida dos capítulos 1 a 4. Cada linha aponta para a lição que explica.
`C` = contêiner, `I` = imagem, `R` = rede.

## Contêineres — criar e listar ([2.1](../capitulos/02-nocoes-basicas-do-podman/2.1-criacao-de-conteineres.md))

| Tarefa | Comando |
|--------|---------|
| Criar e iniciar em segundo plano | `podman run -d --name C I` |
| Rodar e remover ao terminar | `podman run --rm I comando` |
| Variável de ambiente | `podman run -e VAR=valor ...` |
| Listar em execução / todos | `podman ps` / `podman ps -a` |
| Campos escolhidos | `podman ps -a --format '{{.Names}} {{.Status}} {{.Ports}}'` |
| Versão | `podman version` |

## Redes e portas ([2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) · [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md))

| Tarefa | Comando |
|--------|---------|
| Criar rede (com DNS) | `podman network create R` |
| Rede isolada | `podman network create -o isolate=true R` |
| DNS habilitado? | `podman network inspect R --format '{{.DNSEnabled}}'` |
| Contêiner em rede(s) | `podman run --net R1,R2 ...` |
| Ligar / desligar rede | `podman network connect R C` / `disconnect R C` |
| Remover redes | `podman network rm R` / `podman network prune` |
| Publicar porta | `podman run -p [IP:]HOST:CONT ...` |
| Mapeamentos | `podman port C` / `podman port --all` |
| IP numa rede | `podman inspect C -f '{{(index .NetworkSettings.Networks "R").IPAddress}}'` |
| Todas as redes e IPs | `podman inspect C -f '{{range $n,$r := .NetworkSettings.Networks}}{{$n}}={{$r.IPAddress}} {{end}}'` |
| Testar por IPv4 | `curl -4 http://localhost:PORTA` |

## Acesso ao contêiner ([2.7](../capitulos/02-nocoes-basicas-do-podman/2.7-acesso-aos-conteineres.md))

| Tarefa | Comando |
|--------|---------|
| Comando no contêiner | `podman exec C comando` |
| Shell | `podman exec -it C /bin/bash` |
| Último contêiner criado | `podman exec -l ...` |
| Copiar do / para | `podman cp C:/caminho .` / `podman cp arq C:/caminho` |
| Alterações em relação à imagem | `podman diff C` |

## Ciclo de vida ([2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md))

| Tarefa | Comando |
|--------|---------|
| Estado | `podman inspect C --format '{{.State.Status}}'` |
| PID no host | `podman inspect C --format '{{.State.Pid}}'` |
| Parar (cortesia N s) | `podman stop --time N C` · todos: `podman stop --all` |
| Forçar | `podman kill C` |
| Pausar / retomar | `podman pause C` / `podman unpause C` |
| Reiniciar / iniciar | `podman restart C` / `podman start C` |
| Remover | `podman rm C` · `rm -f C` · `rm --all` · `rm --force --all` |
| Quadlet de usuário | `~/.config/containers/systemd/N.container` → `systemctl --user daemon-reload` → `systemctl --user start N.service` |
| Manter serviços após logout | `loginctl enable-linger` |

## Registros ([3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md))

| Tarefa | Comando |
|--------|---------|
| Login / quem está logado / sair | `podman login REG` · `podman login --get-login REG` · `podman logout --all` |
| Metadados remotos | `skopeo inspect docker://REG/ORG/REPO:TAG` |
| Digest remoto | `skopeo inspect --format '{{.Digest}}' docker://...` |
| Copiar entre registros | `skopeo copy docker://A docker://B` |
| Copiar para diretório | `skopeo copy docker://A dir:/caminho` |
| Buscar | `podman search TERMO` · `podman search REG/ORG/` |

## Imagens ([3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md))

| Tarefa | Comando |
|--------|---------|
| Baixar / listar | `podman pull I` · `podman images` (`--filter reference=X`) |
| Compilar | `podman build -t REF [-f ARQ] CONTEXTO` |
| Nova tag | `podman image tag SRC DST` |
| Enviar | `podman push REG/ORG/REPO:TAG` |
| Inspecionar | `podman image inspect I --format '{{.Config.Cmd}} {{.Config.Entrypoint}} {{.Config.User}} {{.Config.Env}}'` |
| Remover | `podman rmi I` · `-f` |
| Limpar | `podman image prune` · `-a` · `-af` |
| Quem usa a imagem | `podman ps -a --filter ancestor=ID` |
| Backup de imagem | `podman save -o f.tar I` → `podman load -i f.tar` |
| Backup de contêiner | `podman export -o f.tar C` → `podman import f.tar REF` |

## Build avançada ([4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md) · [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md))

| Tarefa | Comando |
|--------|---------|
| Argumento de build | `podman build --build-arg N=v ...` |
| Juntar camadas | `podman build --squash` · `--squash-all` |
| Ver camadas | `podman image tree I` |
| Trocar executável | `podman run --entrypoint X I` |
| Segredos | `printf '...' \| podman secret create N -` · `podman secret ls` · `podman secret rm N` |
| Segredo como arquivo / variável | `--secret N` (→ `/run/secrets/N`) · `--secret N,type=env,target=VAR` |
| Volumes | `podman volume ls --format '{{.Name}}\t{{.Mountpoint}}'` · `podman volume prune` |

## Sem raiz ([4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md))

| Tarefa | Comando |
|--------|---------|
| Ver intervalos | `grep "^$(whoami):" /etc/subuid /etc/subgid` |
| Mapeamento | `podman top C huser user` · `podman exec C cat /proc/self/uid_map` |
| Criar intervalos | `sudo usermod --add-subuids A-B --add-subgids A-B USUARIO` |
| Aplicar | `podman system migrate` |

## Volumes e montagens ([5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md))

| Tarefa | Comando |
|--------|---------|
| Criar / listar / detalhes | `podman volume create V` · `podman volume ls` · `podman volume inspect V --format '{{.Mountpoint}}'` |
| Popular / copiar | `podman volume import V arq.tar.gz` · `podman volume export V --output arq.tar` |
| Remover | `podman volume rm V` · `podman volume prune` |
| Volume | `-v V:/dest` · `--mount type=volume,source=V,destination=/dest` |
| Montagem bind | `-v ./dir:/dest:Z` (exclusivo) · `:z` (compartilhado) · `:ro,Z` |
| `tmpfs` | `--mount type=tmpfs,tmpfs-size=512M,destination=/dest` |
| Permissões como o contêiner vê | `podman unshare ls -l DIR` |
| Rótulo SELinux | `ls -Zd DIR` (esperado `container_file_t`) |

## Bancos de dados ([5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md))

| Tarefa | Comando |
|--------|---------|
| Carregar SQL no contêiner | `podman cp arq.sql C:/tmp/` → `podman exec C psql -d BANCO -f /tmp/arq.sql` |
| Cliente efêmero na rede | `podman run --rm --network R -v ./arq.sql:/tmp/arq.sql:Z IMG psql -h C ...` |
| Backup lógico | `podman exec C pg_dump -Fc BANCO -f /tmp/b.dump` → `podman cp C:/tmp/b.dump .` |

## Diagnóstico ([6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) · [6.3](../capitulos/06-solucao-de-problemas/6.3-depuracao-remota.md))

| Tarefa | Comando |
|--------|---------|
| Estado e código de saída | `podman ps -a` |
| Logs | `podman logs C` · `-f` · `--tail N` |
| Erro de quem nunca iniciou | `podman inspect C --format '{{.State.Error}}'` |
| Redes do contêiner | `podman inspect C --format '{{.NetworkSettings.Networks}}'` |
| DNS da rede | `podman network inspect R --format '{{.DNSEnabled}}'` |
| Portas em escuta sem `ss` na imagem | `sudo nsenter -n -t "$(podman inspect C --format '{{.State.Pid}}')" ss -pant` |
| Eventos | `podman events --stream=false --filter type=container --filter event=create --since 10m` |
| Onde ficam os eventos | `podman info --format '{{.Host.EventLogger}}'` |
| Depurador Node.js acessível | `-p 127.0.0.1:9229:9229 ... node --inspect=0.0.0.0:9229 app.js` |

## Compose ([7.1](../capitulos/07-aplicativos-com-compose/7.1-visao-geral-do-compose.md) · [7.3](../capitulos/07-aplicativos-com-compose/7.3-ambientes-de-desenvolvedor-com-compose.md))

| Tarefa | Comando |
|--------|---------|
| Subir em segundo plano | `podman-compose up -d` · `podman compose up -d` (exige `podman-compose` instalado) |
| Recriar após mudar o arquivo | `podman-compose down` + `up -d` · `up -d --force-recreate` |
| Estado / logs / executar | `podman-compose ps` · `podman-compose logs -f` · `podman-compose exec SERVIÇO cmd` |
| Parar e retomar | `podman-compose stop` · `podman-compose start` |
| Remover | `podman-compose down` · `down -v` (também os volumes do arquivo) |
| Contêineres de um projeto | `podman ps -a --filter label=io.podman.compose.project=PROJETO` |
| YAML do Kubernetes no Podman | `podman generate kube C` · `podman play kube arq.yaml` |

## OpenShift — `oc` ([8.1](../capitulos/08-orquestracao-openshift-kubernetes/8.1-implantacao-de-aplicativos-no-openshift.md) · [8.3](../capitulos/08-orquestracao-openshift-kubernetes/8.3-aplicativos-com-varios-pods.md))

| Tarefa | Comando |
|--------|---------|
| Entrar / contexto / projeto | `oc login -u USUÁRIO URL_DA_API` · `oc whoami --show-context` · `oc project P` |
| Listar | `oc get pod\|deployment\|svc\|route` · `-l app=X` · `--show-labels` |
| Pod imperativo | `oc run NOME --image=I --env V=x --port=N` |
| Implantação | `oc create deployment NOME --image=I --port=N --replicas=R` |
| Gerar YAML | acrescente `--dry-run=client -o yaml > arq.yaml` |
| Criar / excluir de arquivo | `oc create -f arq.yaml` · `oc delete -f arq.yaml` |
| Service / Route | `oc expose deployment NOME` · `oc expose service NOME` · `oc get route` |
| Diagnóstico | `oc describe svc\|deployment X` · `oc logs POD` · `oc explain TIPO.campo` |
| Reiniciar pods de uma implantação | `oc delete pod -l app=NOME` |

---
[Índice geral](../README.md)
