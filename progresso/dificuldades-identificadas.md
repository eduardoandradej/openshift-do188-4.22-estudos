# Dificuldades identificadas

Lista viva de pontos que costumam travar, com a lição que resolve. Acrescente os
seus ao fazer os laboratórios. Os itens iniciais vêm da verificação dos desafios e
dos alertas do próprio livro.

| # | Dificuldade | Por que acontece | Onde revisar |
|---|-------------|------------------|--------------|
| 1 | Achar que `stop` apaga dados ou que `run` "reabre" o contêiner | `run` sempre cria contêiner novo; `rm` é que destrói a camada gravável | [1.1](../capitulos/01-introducao-aos-conteineres/1.1-introducao-aos-conteineres.md) |
| 2 | Contêineres não se acham pelo nome | Rede padrão `podman` sem DNS, ou redes diferentes | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| 3 | `network connect` falha com `"pasta" is not supported` | Contêiner sem raiz criado sem `--net` | [2.3](../capitulos/02-nocoes-basicas-do-podman/2.3-redes-de-conteineres.md) |
| 4 | "Connection reset by peer" em `localhost` | `localhost` resolveu para IPv6 | [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| 5 | Template de `inspect` falha com `bad character U+002D` | Hífen no nome da rede | [2.5](../capitulos/02-nocoes-basicas-do-podman/2.5-acesso-a-servicos-de-rede.md) |
| 6 | `exec -e` não muda o aplicativo | Vale só para o processo do `exec` | [2.7](../capitulos/02-nocoes-basicas-do-podman/2.7-acesso-aos-conteineres.md) |
| 7 | `rmi` "não apaga" a imagem | Outras tags apontam para o mesmo ID | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| 8 | Imagem importada não sobe | `import` perde `Cmd`/`Entrypoint` | [3.3](../capitulos/03-imagens-de-conteiner/3.3-gerenciamento-de-imagens.md) |
| 9 | Variável vazia apesar do `--build-arg` | `ARG` global não repetido no estágio | [4.3](../capitulos/04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |
| 10 | `cannot setresuid` | Usuário sem intervalos em `/etc/subuid`/`subgid` | [4.5](../capitulos/04-imagens-personalizadas/4.5-podman-sem-raiz.md) |
| 11 | Montagem bind dá "permissão negada" | Rótulo SELinux do diretório (falta `:Z`/`:z`) ou permissões vistas pelo usuário do contêiner | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| 12 | Imagem não diminui após limpar cache | Limpeza num `RUN` separado; os arquivos seguem na camada anterior | [5.1](../capitulos/05-persistencia-de-dados/5.1-montagem-de-volumes.md) |
| 13 | Banco vazio após recriar o contêiner | Diretório de dados sem volume nomeado | [5.3](../capitulos/05-persistencia-de-dados/5.3-trabalho-com-bancos-de-dados.md) |
| 14 | `-p` correto e mesmo assim sem resposta | Aplicativo escutando em `127.0.0.1` dentro do contêiner, ou porta do mapeamento diferente da do aplicativo | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| 15 | `podman logs` vazio | O contêiner nunca executou (ver `.State.Error` e eventos) ou a saída está em buffer (Python sem `-u`) | [6.1](../capitulos/06-solucao-de-problemas/6.1-logs-e-solucao-de-problemas.md) |
| 16 | Depurador não conecta | `--inspect` sem endereço escuta só em `127.0.0.1` | [6.3](../capitulos/06-solucao-de-problemas/6.3-depuracao-remota.md) |
| 17 | Serviços do Compose não se enxergam | Não compartilham nenhuma rede declarada | [7.1](../capitulos/07-aplicativos-com-compose/7.1-visao-geral-do-compose.md) |
| 18 | Mudança no `compose.yaml` "não pega" | Contêineres em execução não releem o arquivo; recrie com `down`/`up` | [7.3](../capitulos/07-aplicativos-com-compose/7.3-ambientes-de-desenvolvedor-com-compose.md) |
| 19 | Deployment recusado com `selector does not match template labels` | `matchLabels` diferente dos rótulos do template | [8.3](../capitulos/08-orquestracao-openshift-kubernetes/8.3-aplicativos-com-varios-pods.md) |
| 20 | Service sem Endpoints ou com conexão recusada | `selector` errado (sem Endpoints) ou `targetPort` errado (recusada) | [8.1](../capitulos/08-orquestracao-openshift-kubernetes/8.1-implantacao-de-aplicativos-no-openshift.md) |
| 21 | Proxy nginx sai com *host not found in upstream* | Interface criada antes da API (ou fora da rede dela); o nginx resolve o destino ao iniciar | [9.1](../capitulos/09-revisao-abrangente/9.1-revisao-abrangente.md) |
| 22 | Build em vários estágios falha ao gravar no diretório de trabalho | A imagem de build roda sem raiz; use `USER root` no estágio ou `COPY --chown` | [9.1](../capitulos/09-revisao-abrangente/9.1-revisao-abrangente.md) |

## Minhas dificuldades

| Data | Atividade | Dificuldade | O que resolveu |
|------|-----------|-------------|----------------|
| | | | |

---
[Índice geral](../README.md)
