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

## Minhas dificuldades

| Data | Atividade | Dificuldade | O que resolveu |
|------|-----------|-------------|----------------|
| | | | |

---
[Índice geral](../README.md)
