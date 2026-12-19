# Resumo — Capítulo 9 e visão final do DO188

Síntese autoral. O Capítulo 9 não tem seção de sumário própria; este resumo fecha o curso.

## O curso em uma tabela

| Cap. | Tema | Em uma frase |
|------|------|--------------|
| 1 | Introdução aos contêineres | Contêineres isolam processos com recursos do kernel; o Kubernetes os orquestra e o OpenShift amplia o Kubernetes |
| 2 | Noções básicas do Podman | `run`, variáveis, redes com DNS, portas publicadas, `exec`/`cp` e ciclo de vida |
| 3 | Imagens de contêiner | Registros, login, `skopeo`, tags, `push`, `rmi` e backups de imagem |
| 4 | Imagens personalizadas | Containerfile com boas práticas, vários estágios, cache e execução sem raiz |
| 5 | Persistência de dados | Volumes, montagens bind com SELinux, `tmpfs` e bancos com dados fora da camada do contêiner |
| 6 | Solução de problemas | `ps -a` → logs → definição → rede/DNS; eventos, `nsenter` e depurador remoto |
| 7 | Compose | Um `compose.yaml` declara serviços, redes e volumes de um ambiente reproduzível |
| 8 | OpenShift e Kubernetes | Pods, Deployments, Services e Routes com `oc` |
| 9 | Revisão | Tudo junto, por especificação e com tempo |

## Mapa final

```mermaid
mindmap
  root((DO188 4.22))
    Rodar
      podman run
      redes com DNS
      -p e 0.0.0.0
      exec cp logs
      stop rm Quadlet
    Imagens
      registros e login
      skopeo
      tag push rmi
      Containerfile
      vários estágios
      sem raiz
    Dados
      COW
      volume bind tmpfs
      :Z e unshare
      banco sem -p
    Diagnóstico
      ps -a logs
      inspect events
      nsenter ss
      --inspect=0.0.0.0
    Compor
      compose.yaml
      up down -v
      redes isoladas
    Orquestrar
      Pod Deployment
      Service Route
      oc expose
```

## 25 comandos essenciais do curso

| # | Comando | Cap. |
|---|---------|------|
| 1 | `podman run -d --name C -e V=x -p H:C --net R IMAGEM` | 2 |
| 2 | `podman ps -a` | 2 |
| 3 | `podman network create R` · `podman network connect R C` | 2 |
| 4 | `podman port C` | 2 |
| 5 | `podman exec -it C sh` · `podman cp` | 2 |
| 6 | `podman stop` · `start` · `restart` · `rm -f` | 2 |
| 7 | `podman login REG` | 3 |
| 8 | `skopeo inspect docker://REG/ORG/REPO:TAG` | 3 |
| 9 | `podman pull` · `podman images` | 3 |
| 10 | `podman tag SRC DST` · `podman push DST` | 3 |
| 11 | `podman rmi` · `podman image prune` | 3 |
| 12 | `podman build -t NOME:TAG DIR` | 4 |
| 13 | `podman image inspect I --format '{{.Config.Entrypoint}}'` | 4 |
| 14 | `podman top C huser user` | 4 |
| 15 | `podman volume create V` · `inspect` · `rm` | 5 |
| 16 | `podman run -v V:/dados` · `-v ./dir:/dest:Z` | 5 |
| 17 | `podman unshare ls -l DIR` | 5 |
| 18 | `podman logs -f C` | 6 |
| 19 | `podman inspect C --format '{{.State.Error}}'` | 6 |
| 20 | `podman events --stream=false --since 10m` | 6 |
| 21 | `sudo nsenter -n -t PID ss -pant` | 6 |
| 22 | `podman-compose up -d` · `down [-v]` | 7 |
| 23 | `oc create deployment N --image=I --port=P` | 8 |
| 24 | `oc expose deployment N` · `oc expose service N` | 8 |
| 25 | `oc get pod,svc,route` · `oc describe` · `oc logs` | 8 |

## Próximos passos

- Como continuação natural: **DO180 — Red Hat OpenShift Administration I** (implantação,
  configuração, armazenamento e confiabilidade no OpenShift) e, depois, **DO280**. Os
  repositórios irmãos estão no [README](../../README.md).
- Para a certificação **EX188**, confira os objetivos oficiais do exame e use
  [objetivos-de-aprendizagem.md](../../progresso/objetivos-de-aprendizagem.md) como mapa.
- Revise periodicamente a [consulta rápida](../../consulta-rapida/comandos-podman.md) e a
  lista de [dificuldades identificadas](../../progresso/dificuldades-identificadas.md).

---
[← Revisão integrada](REVISAO.md) | [Índice do capítulo](README.md) | [Índice geral →](../../README.md)
