# Glossário

| Termo | Definição curta | Onde |
|-------|-----------------|------|
| `auth.json` | Arquivo de credenciais do `podman login`, em base64 (não criptografado) | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| Build de vários estágios | Containerfile com vários `FROM`; só o último vira a imagem | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| Camada do contêiner | Camada gravável, efêmera e exclusiva sobre a imagem | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| cgroups | Recurso do kernel que limita CPU e memória de processos | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| Containerfile | Receita de construção de imagem (equivalente ao Dockerfile) | [4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md) |
| Contêiner com estado | Contêiner que precisa manter dados entre recriações (ex.: banco de dados) | [5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| Contexto de build | Diretório passado ao `podman build`; origem dos `COPY` | [4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md) |
| Copy-on-write (COW) | Arquivo da imagem só é copiado para a camada do contêiner quando alterado | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| Depuração remota | Anexar um depurador a um processo que roda em outro ambiente, por uma porta de rede | [6.3](../capitulos/06-solucao-de-problemas/6.3-depuracao-remota.md) |
| Digest | Hash `sha256:` que identifica o conteúdo exato de uma imagem | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| Engine de contêiner | Software que cria e executa contêineres (ex.: Podman) | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| Imagem de contêiner | Artefato imutável em camadas com aplicativo e bibliotecas (`image-spec`) | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| Imagem pendente | Imagem sem tag e não referenciada; alvo de `image prune` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| Instância de contêiner | Imagem em execução com rede e armazenamento (`runtime-spec`) | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| Linger | Mantém serviços de usuário do systemd após o logout | [2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md) |
| Montagem bind | Diretório ou arquivo do host montado no contêiner; você gerencia permissões e SELinux | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| Namespace | Recurso do kernel que isola o que um processo enxerga | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| `nsenter` | Executa um comando do host dentro dos namespaces de um processo (ex.: rede do contêiner) | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| OCI | Open Container Initiative: padrões de imagem e de runtime | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| Operator | Aplicativo empacotado que traz o conhecimento de operação para o Kubernetes | [1.3](../capitulos/01-introducao-aos-conteineres/1.3-introducao-ao-kubernetes-e-openshift.md) |
| `pasta` | Modo de rede sem raiz padrão do Podman 5 | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| Pod | Menor unidade do Kubernetes: 1+ contêineres, armazenamento e um IP | [1.3](../capitulos/01-introducao-aos-conteineres/1.3-introducao-ao-kubernetes-e-openshift.md) |
| `podman events` | Histórico de ações do Podman (create, start, died, remove...) gravado conforme `events_logger` | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| Quadlet | Arquivo `.container` que vira serviço do systemd | [2.9](../capitulos/02-nocoes-basicas-do-podman/2.9-ciclo-de-vida-de-conteineres.md) |
| `registries.conf` | Configura registros de busca para nomes curtos e bloqueios | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| Registro | Serviço que guarda e distribui imagens | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| Rota | Recurso do OpenShift que expõe serviços fora do cluster | [1.3](../capitulos/01-introducao-aos-conteineres/1.3-introducao-ao-kubernetes-e-openshift.md) |
| S2I | Source-to-Image: gera imagens a partir do código-fonte no OpenShift | [1.3](../capitulos/01-introducao-aos-conteineres/1.3-introducao-ao-kubernetes-e-openshift.md) |
| Segredo do Podman | Dado sigiloso entregue só na execução (`/run/secrets` ou variável) | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| Sem raiz (rootless) | Contêiner em que nem processo nem runtime são root do host | [4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| Skopeo | Ferramenta para inspecionar e copiar imagens sem o armazenamento local | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| subuid/subgid | Intervalos de IDs subordinados usados no mapeamento sem raiz | [4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| Tag | Rótulo móvel que aponta para uma imagem | [3.1](../capitulos/03-imagens-de-conteiner/3.1-registros-de-imagens.md) |
| `tmpfs` | Montagem em memória; some quando o contêiner para | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| UBI | Universal Base Image: base RHEL redistribuível (standard, init, minimal, micro) | [4.1](../capitulos/04-imagens-personalizadas/4.1-containerfiles-basicos.md) |
| Volume anônimo | Volume com nome aleatório criado por `VOLUME` | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| Volume nomeado | Volume criado e gerenciado pelo Podman, independente do ciclo de vida do contêiner | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |

---
[Índice geral](../README.md)
