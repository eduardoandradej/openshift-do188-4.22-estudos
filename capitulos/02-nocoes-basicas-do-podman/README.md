# 02 – Noções básicas do Podman

Fonte: `02_nocoes_basicas_do_podman.pdf`, capítulo 2, pp. 25–69.

| Seção | Páginas | Tipo |
| --- | ---: | --- |
| 2.1 Criação de contêineres com o Podman | 26–30 | Leitura |
| 2.2 Criação de contêineres com o Podman | 31–33 | Exercício orientado (`basics-creating`) |
| 2.3 Noções básicas de redes de contêineres | 34–36 | Leitura |
| 2.4 Noções básicas de redes de contêineres | 37–39 | Teste oficial |
| 2.5 Acesso aos serviços de rede conteinerizados | 40–41 | Leitura |
| 2.6 Acesso aos serviços de rede conteinerizados | 42–45 | Exercício orientado (`basics-exposing`) |
| 2.7 Acesso aos contêineres | 46–50 | Leitura |
| 2.8 Acesso aos contêineres | 51–53 | Exercício orientado (`basics-accessing`) |
| 2.9 Gerenciamento do ciclo de vida de contêineres | 54–60 | Leitura |
| 2.10 Gerenciamento do ciclo de vida de contêineres | 61–63 | Exercício orientado (`basics-lifecycle`) |
| 2.11 Noções básicas do Podman | 64–68 | Laboratório com avaliação (`basics-podman`) |
| 2.12 Sumário | 69 | Leitura |

## Objetivo

Ao final, você consegue, sem consultar este texto:

- criar contêineres com `podman run` combinando `--name`, `--rm`, `-d`, `-e` e `-p`, e prever o estado de cada um em `podman ps -a`;
- montar uma rede do Podman em que contêineres se encontram **pelo nome**, e explicar por que isso não funciona na rede padrão nem no modo `pasta`;
- publicar uma porta só para o host local e conferir o mapeamento com `podman port`;
- entrar em um contêiner em execução com `podman exec` e trocar arquivos com `podman cp`, sabendo o que se perde quando o contêiner é removido;
- conduzir um contêiner pelo ciclo `stop`/`restart`/`pause`/`kill`/`rm` e ler o estado com `podman inspect --format`.

## Conceitos

### Podman sem daemon

O Podman fala direto com contêineres, imagens e registros, sem um processo central sempre ativo (p. 26). Duas consequências:

- não há um ponto único de falha intermediando os pedidos;
- não é preciso um serviço com privilégios elevados, e o usuário comum roda contêineres **sem raiz** (rootless). No laboratório, você é o usuário `student`, então tudo é sem raiz.

Além da CLI, existem a API RESTful e o Podman Desktop (versão Red Hat), uma interface gráfica que complementa a CLI mas não a substitui (p. 30).

### Imagem, `pull` e referência

Uma imagem é referenciada como `NOME:VERSÃO` (por exemplo, `.../ubi10/ubi:10.0`). `podman pull` baixa a imagem; `podman images` lista o que está local. Se você rodar `podman run` com uma imagem que não está local, o Podman faz o `pull` antes (p. 27).

### `podman run`: as opções do capítulo

| Opção | Efeito | Como conferir |
| --- | --- | --- |
| (nenhuma) | O contêiner roda o comando e termina. Fica na lista como `Exited` | `podman ps -a` |
| `--rm` | Remove o contêiner assim que ele termina | Não aparece em `podman ps -a` |
| `--name X` | Nome fixo. Sem ele, o Podman sorteia um | Coluna `NAMES` |
| `-d` | Roda em segundo plano e devolve o ID longo | O terminal fica livre |
| `-e VAR=valor` | Define variável de ambiente para o processo do contêiner | `printenv VAR` dentro dele |
| `-p HOST:CONT` | Encaminha uma porta do host para uma do contêiner | `podman port X` |
| `--net REDE[,REDE2]` | Anexa a uma ou mais redes do Podman | `podman inspect X` |

Um contêiner vive enquanto o seu processo principal vive. `echo` termina na hora; um servidor HTTP fica esperando conexões, por isso precisa de `-d` para não prender o terminal (pp. 27–29).

O ID tem duas formas: curta (12 caracteres, a de `podman ps`) e longa (64 caracteres, em `podman ps -a --format=json` ou `podman inspect`). Quase todo comando aceita o nome, o ID curto ou o longo.

### Redes do Podman

O subcomando `podman network` tem `create`, `ls`, `inspect`, `rm`, `prune`, `connect` e `disconnect` (pp. 34–35). A ideia de projeto é usar **uma rede por relação permitida**: dois contêineres só se enxergam se compartilham pelo menos uma rede. Um contêiner que precisa falar com dois grupos que não devem se falar entra nas duas redes (`--net a,b`).

O que muda entre redes:

| Situação | DNS pelo nome do contêiner? | Observação |
| --- | --- | --- |
| Rede criada com `podman network create` | Sim (`dns_enabled: true`) | O nome do contêiner vira nome de host na rede |
| Rede padrão `podman` | Não (`dns_enabled: false`) | Só por endereço IP |
| Sem `--net`, sem raiz (Podman 5) | Não se aplica | Modo `pasta`: o contêiner não está em nenhuma rede do Podman |

Pontos que costumam derrubar:

- **Sem raiz, o padrão é `pasta`** (o back-end mudou de `slirp4netns` para `pasta` no Podman 5, p. 36). Um contêiner criado assim **não** pode ser ligado depois a uma rede bridge: `podman network connect` falha com `"pasta" is not supported: invalid network mode`. A saída é recriar o contêiner com `--net` (p. 35).
- Com raiz, contêineres sem `--net` caem na rede padrão `podman`, que existe mas não tem DNS.
- `-o isolate=true` em `podman network create` bloqueia o tráfego entre redes que também estejam isoladas (p. 35).
- Todo contêiner recebe no `/etc/hosts` os nomes `host.containers.internal` e `host.docker.internal`, que apontam para o host. `--add-host=nome:ip` acrescenta outras entradas (p. 36).

### Encaminhamento de portas

O namespace de rede do contêiner é isolado: sem `-p`, o serviço só é alcançado de dentro do contêiner ou de outros contêineres na mesma rede (p. 40).

| Forma | Quem alcança |
| --- | --- |
| `-p 8075:80` | Qualquer interface do host (`0.0.0.0`) |
| `-p 127.0.0.1:8075:80` | Só o próprio host, pelo loopback |

`podman port X` mostra os mapeamentos de um contêiner; `podman port --all`, de todos. A leitura é `PORTA_CONTÊINER/tcp -> IP_HOST:PORTA_HOST`.

Duas portas diferentes no mesmo caminho:

- de fora (host) para dentro: `curl http://127.0.0.1:PORTA_HOST`;
- de contêiner para contêiner, na mesma rede: `curl http://NOME:PORTA_CONTÊINER`. A porta publicada no host **não** entra nesse caminho.

Atenção sem raiz: `curl http://localhost:PORTA` pode dar `Connection reset by peer` se `localhost` resolver para IPv6 e o aplicativo escutar só em IPv4. Use `curl -4` ou `127.0.0.1` (p. 40).

### Entrar e copiar: `podman exec` e `podman cp`

`podman exec [opções] CONTÊINER COMANDO` inicia **um novo processo** em um contêiner que já está rodando (p. 47). Opções do capítulo:

| Opções | Resultado com um shell |
| --- | --- |
| nenhuma | O shell abre, não recebe entrada e sai |
| `-i` | Aceita entrada, mas sem terminal: sem histórico, sem `vim` |
| `-t` | Terminal alocado, mas sem entrada |
| `-it` | Sessão de terminal normal. É a forma que você usa no dia a dia |
| `-e VAR=x` | A variável existe **só nesse processo** |
| `-l` | Usa o último contêiner criado no lugar do nome (não funciona no cliente remoto) |

Para a variável valer durante toda a vida do contêiner, ela tem de ser dada no `podman run -e`, o que significa recriar o contêiner (p. 48).

`podman cp [CONT:]origem [CONT:]destino` copia do contêiner para o host, do host para o contêiner ou entre dois contêineres (p. 49). Serve justamente para imagens enxutas, sem `cat` nem editor: copie o arquivo para o host, edite e devolva.

Tudo o que `exec` e `cp` alteram vai para a **camada do contêiner** (a camada gravável do capítulo 1): sobrevive a `stop`/`restart` e some com `rm`. Mudança permanente se faz na imagem (capítulos 3 e 4).

### Ciclo de vida

| Comando | O que faz | Estado resultante |
| --- | --- | --- |
| `podman stop X` | `SIGTERM`, espera 10 s (`--time` muda), depois `SIGKILL` | `exited` |
| `podman kill X` | `SIGKILL` imediato | `exited` |
| `podman pause X` / `unpause X` | `SIGSTOP` em todos os processos / retoma | `paused` / `running` |
| `podman restart X` | Reinicia, ou inicia um contêiner parado | `running` |
| `podman rm X` | Remove um contêiner parado. Recusa um em execução ou pausado | (sem objeto) |
| `podman rm -f X` | Remove mesmo em execução | (sem objeto) |
| `--all` / `-a` em `stop` e `rm` | Aplica a todos. `rm -a` sozinho pula os que estão rodando | |

Para ler um campo do `podman inspect`, use um template Go: `podman inspect --format='{{.State.Status}}' X`. Os campos são separados por ponto e começam com maiúscula (p. 56). Campos úteis: `.State.Status`, `.State.Running`, `.State.Pid`, `.NetworkSettings.Networks.<rede>.IPAddress`.

Se o nome da rede tiver hífen, `.Networks.minha-rede` quebra o template (`bad character U+002D '-'`). O livro sugere `grep` ou `jq` (p. 44); outra saída é a função `index` do template: `{{(index .NetworkSettings.Networks "minha-rede").IPAddress}}`.

### Quadlets: contêiner como serviço do systemd

Um arquivo `NOME.container` com seções do systemd mais uma seção `[Container]`, cujas chaves correspondem a opções do `podman run` (pp. 59–60). O gerador do Podman transforma esse arquivo em `NOME.service`.

| Tipo | Onde colocar |
| --- | --- |
| Sem raiz (seu caso no laboratório) | `~/.config/containers/systemd/` |
| Com raiz | `/etc/containers/systemd/` |

Fluxo sem raiz: criar o arquivo, `systemctl --user daemon-reload`, `systemctl --user start NOME.service`. Serviços de usuário param quando você sai da sessão; `loginctl enable-linger` evita isso.

Exemplo próprio deste repositório (não é o do livro), equivalente a um `podman run -d --name estudo-web -p 127.0.0.1:8081:8080 IMAGEM`:

```ini
# ~/.config/containers/systemd/estudo-web.container
[Unit]
Description=Servidor HTTP de estudo

[Container]
ContainerName=estudo-web
Image=registry.lab.example.com:8443/ubi9/httpd-24
PublishPort=127.0.0.1:8081:8080

[Install]
WantedBy=default.target
```

O capítulo não tem exercício de Quadlet. Se quiser testar, faça fora de qualquer atividade e remova o arquivo depois, seguido de novo `daemon-reload`.

## Exemplos para decidir

1. **Estado**: você roda `podman run IMG echo oi` três vezes e depois `podman ps`.
   **Decisão**: a lista vem vazia, porque os três terminaram. Eles aparecem em `podman ps -a` como `Exited`.
   **Efeito**: para não acumular contêineres de uso único, use `--rm`.

2. **Estado**: o contêiner `api` está na rede `back` e o `web` foi criado sem `--net`, como usuário comum.
   **Decisão**: `web` não resolve `api`, e `podman network connect back web` falha por causa do modo `pasta`.
   **Efeito**: recrie `web` com `--net back`.

3. **Estado**: um banco de dados de teste deve ser acessível só da sua máquina, nunca da rede da sala.
   **Decisão**: publique com `-p 127.0.0.1:PORTA_HOST:PORTA_CONT`.
   **Efeito**: `podman port` mostra `127.0.0.1` no lugar de `0.0.0.0`.

4. **Estado**: você rodou `podman exec -e DEBUG=1 app env` e quer que o aplicativo passe a ler `DEBUG`.
   **Decisão**: não funciona; a variável existiu só no processo `env`. O aplicativo foi iniciado antes, sem ela.
   **Efeito**: recrie o contêiner com `podman run -e DEBUG=1`.

5. **Estado**: `podman stop app` demora exatos 10 segundos e mostra um aviso de `SIGKILL`.
   **Decisão**: o processo ignora `SIGTERM`. O Podman esperou o prazo e forçou.
   **Efeito**: o resultado é o mesmo de `kill`, com 10 s de espera. Ajuste com `--time` ou use `kill` quando a limpeza não importa.

## Atividades oficiais

Faça-as na ordem do livro, cada uma com `lab start` antes e `lab finish` depois.

| Atividade | Identificador `lab` | Páginas | O que observar |
| --- | --- | ---: | --- |
| 2.2 Criação de contêineres | `basics-creating` | 31–33 | Depois de cada `podman run`, preveja se o contêiner aparece em `podman ps`. Repare na diferença entre parar com Ctrl+C um contêiner em primeiro plano e rodar com `-d` |
| 2.4 Teste: redes de contêineres | (sem `lab`) | 37 (solução na 39) | Desenhe primeiro quais contêineres precisam se falar; o número de redes sai do desenho. Responda antes de abrir a solução |
| 2.6 Serviços de rede conteinerizados | `basics-exposing` | 42–45 | Compare `dns_enabled` da rede padrão e da rede nova. Note que o `cities-app` chega ao `times-app` pela porta **do contêiner**, e você chega ao `cities-app` pela porta **publicada** |
| 2.8 Acesso aos contêineres | `basics-accessing` | 51–53 | O diagnóstico parte do log, não de suposições: `podman cp` do log, leitura, depois `podman exec ls` para confirmar o caminho. Após corrigir, o servidor precisa de recarga para ler a configuração nova |
| 2.10 Ciclo de vida | `basics-lifecycle` | 61–63 | Leia `.State.Status` e `.State.Running` depois de cada transição. No contêiner que ignora `SIGTERM`, cronometre o `stop --time=5` |
| 2.11 Laboratório | `basics-podman` | 64–65 (solução em 66–68) | Faça com consulta reduzida: só a tabela de opções e a de redes deste capítulo. Rode `lab grade basics-podman` **antes** de `lab finish` |

## Armadilha típica: "o outro contêiner não acha o meu pelo nome"

Sintoma: `curl http://servidor:8080` de dentro de um contêiner responde `Could not resolve host` (código de saída 6 do `curl`), mesmo com `servidor` rodando.

Causas possíveis, da mais comum à menos comum:

1. O cliente foi criado sem `--net` (modo `pasta`, sem raiz) e não está em rede do Podman nenhuma.
2. Os dois estão em redes diferentes.
3. Estão na rede padrão `podman`, que não tem DNS.

Como confirmar no terminal antes de mudar qualquer coisa:

```bash
podman inspect servidor cliente --format '{{.Name}}: {{range $rede, $_ := .NetworkSettings.Networks}}{{$rede}} {{end}}'
podman network inspect <rede> --format '{{.Name}} dns={{.DNSEnabled}}'
```

A primeira linha lista as redes de cada contêiner (vazio indica `pasta`). A segunda mostra se a rede em comum tem DNS. Correção: os dois na mesma rede criada com `podman network create`; se o cliente está em `pasta`, recrie-o com `--net`.

## Desafio autoral: servidor e cliente por nome

**Onde**: `workstation`, usuário `student`. Faça **depois** de `lab grade basics-podman` e `lab finish basics-podman`, ou fora de qualquer atividade. Use só nomes com prefixo `estudo-` e a porta 8081 do host, para não colidir com a 8080 usada nas atividades.

**Imagem**: `registry.lab.example.com:8443/ubi9/httpd-24`, a mesma do exercício 2.10 e do laboratório 2.11. Ela serve `/var/www/html` na porta 8080 e traz `curl`.

```bash
IMG=registry.lab.example.com:8443/ubi9/httpd-24
```

**Tarefa**:

1. Crie a rede `estudo-net` e confira se o DNS está habilitado nela e na rede padrão `podman`.
2. Crie `estudo-web` em segundo plano, na rede `estudo-net`, publicando a porta 8080 do contêiner **somente** em `127.0.0.1:8081` do host.
3. Crie no host um `index.html` com um texto seu e copie-o para `/var/www/html/` dentro de `estudo-web`. Acesse pelo host.
4. Crie `estudo-cli` com a mesma imagem, em segundo plano, **sem** `--net`.
5. Antes de cada verificação, **escreva sua previsão**:
   - `estudo-cli` consegue `curl http://estudo-web:8080`?
   - `podman network connect estudo-net estudo-cli` funciona?
   - `podman inspect estudo-web -f '{{.NetworkSettings.Networks.estudo-net.IPAddress}}'` funciona?
   - depois de recriar `estudo-cli` com `--net estudo-net`, o `curl` pelo nome funciona? E `curl http://estudo-web:8081`?
   - uma variável passada com `podman exec -e` aparece em um segundo `podman exec`?
   - depois de `podman stop` e `podman restart` em `estudo-web`, seu `index.html` ainda é servido?
   - `podman rm estudo-web` com o contêiner rodando funciona?
6. Execute cada verificação e compare com a previsão.
7. Limpe tudo: contêineres, rede e o `index.html` do host.

**Critérios de aceite** (conferíveis no terminal):

- [ ] `podman network inspect` mostra DNS habilitado em `estudo-net` e desabilitado em `podman`.
- [ ] `podman port estudo-web` mostra `8080/tcp -> 127.0.0.1:8081`.
- [ ] `curl -4 http://localhost:8081` no host devolve o seu texto.
- [ ] Com `estudo-cli` sem `--net`, o `curl` pelo nome falha e o `network connect` é recusado; você explica por quê.
- [ ] Você obtém o IP de `estudo-web` em `estudo-net` com um template que funciona com hífen.
- [ ] Com `estudo-cli` recriado em `estudo-net`, `curl http://estudo-web:8080` devolve o seu texto.
- [ ] O texto continua sendo servido depois de `stop`/`restart`.
- [ ] `podman ps -a --filter name=estudo-` e `podman network ls --filter name=estudo-` terminam vazios.

<details>
<summary>Pista 1</summary>

Publicação limitada ao host: `-p 127.0.0.1:8081:8080`. Para copiar para dentro: `podman cp index.html estudo-web:/var/www/html/`. O cliente precisa de um processo que não termine: a própria imagem `httpd-24` já roda o servidor indefinidamente, então basta `podman run -d`.

</details>

<details>
<summary>Pista 2</summary>

O `curl` dentro do cliente sai por `podman exec estudo-cli curl -s -m 3 URL`. O `-m 3` evita esperar muito quando a conexão não vai dar certo. Para o IP com hífen no nome da rede: `{{(index .NetworkSettings.Networks "estudo-net").IPAddress}}`.

</details>

<details>
<summary>Pista 3</summary>

Entre contêineres não existe a porta 8081: ela só existe no host. Na rede `estudo-net`, `estudo-web` escuta na 8080.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
IMG=registry.lab.example.com:8443/ubi9/httpd-24

# 1. Rede com DNS
podman network create estudo-net
podman network inspect podman estudo-net --format '{{.Name}} dns={{.DNSEnabled}}'
# Saída esperada: "podman dns=false" e "estudo-net dns=true".

# 2. Servidor publicado só no loopback
podman run -d --name estudo-web --net estudo-net -p 127.0.0.1:8081:8080 "$IMG"
podman port estudo-web
# Saída esperada: 8080/tcp -> 127.0.0.1:8081

# 3. Conteúdo copiado para a camada do contêiner
echo '<h1>estudo do capitulo 2</h1>' > ~/estudo-index.html
podman cp ~/estudo-index.html estudo-web:/var/www/html/index.html
curl -4 -s http://localhost:8081
# Saída esperada: <h1>estudo do capitulo 2</h1>

# 4. Cliente sem --net (modo pasta, sem raiz)
podman run -d --name estudo-cli "$IMG"

# 5a. Nome não resolve
podman exec estudo-cli curl -s -m 3 http://estudo-web:8080; echo "rc=$?"
# Saída esperada: rc=6 (Could not resolve host). O cliente não está em estudo-net.

# 5b. Não dá para ligar um contêiner pasta a uma rede bridge
podman network connect estudo-net estudo-cli
# Saída esperada: Error: "pasta" is not supported: invalid network mode

# 5c. Template e hífen
podman inspect estudo-web -f '{{.NetworkSettings.Networks.estudo-net.IPAddress}}'
# Saída esperada: erro de template (bad character U+002D '-').
podman inspect estudo-web -f '{{(index .NetworkSettings.Networks "estudo-net").IPAddress}}'
# Saída esperada: um IP privado da rede, por exemplo 10.89.x.y.

# 5d. Recriar o cliente na rede certa
podman rm -f estudo-cli
podman run -d --name estudo-cli --net estudo-net "$IMG"
podman exec estudo-cli curl -s -m 3 http://estudo-web:8080
# Saída esperada: <h1>estudo do capitulo 2</h1>
podman exec estudo-cli curl -s -m 3 http://estudo-web:8081; echo "rc=$?"
# Saída esperada: rc diferente de 0 (conexão recusada). A 8081 só existe no host.

# 5e. Variável de exec vale só para aquele processo
podman exec -e FASE=teste estudo-cli printenv FASE
podman exec estudo-cli printenv FASE; echo "rc=$?"
# Saída esperada: "teste" na primeira; nada e rc=1 na segunda.

# 5f. stop/restart preserva a camada do contêiner
podman stop estudo-web
podman inspect estudo-web --format '{{.State.Status}} {{.State.Running}}'
# Saída esperada: exited false
podman restart estudo-web
curl -4 -s http://localhost:8081
# Saída esperada: o seu texto. É o mesmo contêiner, com a mesma camada.

# 5g. rm recusa contêiner em execução
podman rm estudo-web
# Saída esperada: Error: cannot remove container ... as it is running ...

# 7. Limpeza
podman rm -f estudo-web estudo-cli
podman network rm estudo-net
rm ~/estudo-index.html
podman ps -a --filter name=estudo-
podman network ls --filter name=estudo-
# Saída esperada: só os cabeçalhos.
```

Explicação: a resolução por nome é um serviço da rede criada com `podman network create`, não do Podman em geral. Um contêiner sem raiz criado sem `--net` usa `pasta`, fica fora de qualquer rede do Podman e não pode ser ligado a uma depois. A porta publicada (`8081`) é um encaminhamento do host para o contêiner; entre contêineres vale a porta em que o serviço escuta (`8080`). O `index.html` copiado mora na camada do contêiner: resiste a `stop`/`restart` e sumiria com `rm`. Variáveis de `exec -e` pertencem ao processo do `exec`, não ao contêiner.

</details>

## Perguntas de recuperação

1. Por que `podman ps` vem vazio logo depois de `podman run IMG echo oi`, e onde esse contêiner aparece?
2. Qual a diferença de alcance entre `-p 8080:8080` e `-p 127.0.0.1:8080:8080`?
3. Por que dois contêineres na rede padrão `podman` não se acham pelo nome?
4. O que acontece ao tentar `podman network connect` em um contêiner sem raiz criado sem `--net`, e qual é a correção?
5. Qual combinação de opções do `podman exec` dá um shell que se comporta como terminal normal, e o que falta em cada opção isolada?
6. Um arquivo copiado com `podman cp` para dentro do contêiner sobrevive a `restart`? E a `rm` seguido de `run`?
7. Que sinais `stop` e `kill` enviam, e quanto tempo `stop` espera por padrão?
8. Em que diretório fica um arquivo Quadlet de usuário, e qual comando faz o systemd enxergá-lo?

## Critérios de domínio

- [ ] Resolve as cinco situações de "Exemplos para decidir" sem reler os conceitos.
- [ ] Acerta o teste 2.4 antes de consultar a solução e justifica o número de redes.
- [ ] Faz o laboratório 2.11 com `lab grade` passando, usando só as tabelas deste capítulo.
- [ ] Completa o desafio autoral sem abrir as pistas, com todas as previsões registradas.
- [ ] Diagnostica "nome não resolve" com os dois comandos da armadilha antes de mudar qualquer coisa.

Se travar:

- opções do `podman run` e estado em `ps -a`: releia a tabela de opções (livro pp. 27–29) e refaça os passos 1 e 2 do exercício 2.2;
- DNS e redes: releia "Redes do Podman" (livro pp. 34–36), refaça os passos 2 e 3 do exercício 2.6 e os passos 5a a 5d do desafio;
- portas: releia "Encaminhamento de portas" (livro p. 40) e compare `podman port` com e sem `127.0.0.1`;
- `exec` e `cp`: releia a tabela de `exec` (livro pp. 47–49) e refaça o exercício 2.8;
- ciclo de vida: releia a tabela de ciclo de vida (livro pp. 57–58) e refaça o passo 7 do exercício 2.10.

## Registro de execução

- Desafio autoral: sequência verificada fora do laboratório oficial, como root, com Podman 4.9.3 em Ubuntu 24.04. Como `registry.lab.example.com` só existe no laboratório, o servidor foi substituído por `docker.io/library/busybox` (`httpd` na porta 8080) e o cliente por `docker.io/redhat/ubi9`. Observado: DNS `false` na rede `podman` e `true` na rede criada; `podman port` com `127.0.0.1:8081`; `curl` pelo nome com código 6 fora da rede e com sucesso dentro dela; erro de template com hífen e IP obtido com `index`; variável de `exec -e` ausente no `exec` seguinte; conteúdo preservado após `stop`/`restart`; `rm` recusado com o contêiner rodando; limpeza completa.
- Diferença de ambiente: como root, o contêiner sem `--net` caiu na rede padrão `podman`, e `podman network connect` **funcionou**. O erro `"pasta" is not supported: invalid network mode` foi confirmado como usuário comum, com um contêiner em modo `pasta`. No laboratório (Podman 5, sem raiz) espera-se o comportamento descrito na resolução; confira lá e registre em [PROGRESSO.md](../../PROGRESSO.md).
- Quadlet: exemplo não executado (o ambiente de verificação não tinha systemd de usuário).
- Exercícios 2.2, 2.6, 2.8, 2.10 e laboratório 2.11: **não executados** pelo autor do material; dependem do ambiente do curso.
