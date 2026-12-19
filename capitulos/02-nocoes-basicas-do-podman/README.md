# 02 – Noções básicas do Podman

Fonte: `02_nocoes_basicas_do_podman.pdf`, capítulo 2, pp. 25–69.

| Seção | Páginas | Tipo | Identificador `lab` |
| --- | ---: | --- | --- |
| 2.1 Criação de contêineres com o Podman | 26–30 | Leitura | |
| 2.2 Exercício orientado: Criação de contêineres | 31–33 | Exercício | `basics-creating` |
| 2.3 Noções básicas de redes de contêineres | 34–36 | Leitura | |
| 2.4 Teste: Noções básicas de redes | 37–39 | Teste | |
| 2.5 Acesso aos serviços de rede conteinerizados | 40–41 | Leitura | |
| 2.6 Exercício orientado: Acesso aos serviços de rede | 42–45 | Exercício | `basics-exposing` |
| 2.7 Acesso aos contêineres | 46–50 | Leitura | |
| 2.8 Exercício orientado: Acesso aos contêineres | 51–53 | Exercício | `basics-accessing` |
| 2.9 Gerenciamento do ciclo de vida de contêineres | 54–60 | Leitura | |
| 2.10 Exercício orientado: Ciclo de vida | 61–63 | Exercício | `basics-lifecycle` |
| 2.11 Laboratório: Noções básicas do Podman | 64–65 (solução 66–68) | Laboratório com avaliação | `basics-podman` |
| 2.12 Sumário | 69 | Leitura | |

## Objetivo

Ao final, você consegue, sem copiar comandos:

- criar contêineres com nome, variáveis de ambiente, execução em segundo plano e porta publicada;
- montar uma rede do Podman em que contêineres se encontram **pelo nome**, e explicar por que isso não funciona na rede padrão;
- decidir em qual endereço do host publicar uma porta;
- entrar em um contêiner em execução, ler e trocar arquivos nele;
- levar um contêiner por todos os estados (execução, parado, reiniciado, removido) e prever o que se perde em cada transição.

Habilidade demonstrável: **colocar um servidor e um cliente em redes do Podman, provar no terminal quem alcança quem, e explicar cada falha pelo código de erro do `curl`.**

## Conceitos

### Podman sem daemon (p. 26)

O Podman não tem um processo central sempre em execução intermediando pedidos. Cada `podman ...` age direto sobre contêineres, imagens e registros. Consequências: não há um ponto único de falha, e o usuário comum pode rodar contêineres sem privilégio elevado (contêineres **sem raiz**, que é como você trabalha na `workstation`). Além da CLI, há uma API RESTful e o Podman Desktop, que complementa a CLI mas não a substitui (p. 30).

### Do pull ao contêiner (pp. 26–29)

| Comando | O que faz | Detalhes que mudam o resultado |
| --- | --- | --- |
| `podman pull IMAGEM:TAG` | Baixa a imagem para o armazenamento local | Opcional: `podman run` faz o pull se a imagem não existir |
| `podman images` | Lista as imagens locais | Mostra repositório, tag, ID e tamanho |
| `podman run IMAGEM [comando]` | Cria **e** inicia um contêiner novo | O comando opcional substitui o padrão da imagem |
| `--name NOME` | Dá um nome fixo | Sem ele, o Podman inventa um nome aleatório |
| `--rm` | Remove o contêiner quando o processo termina | Sem ele, o contêiner fica em `Exited` e aparece em `podman ps -a` |
| `-d` | Executa em segundo plano e devolve o ID | Sem ele, o terminal fica preso aos logs; Ctrl+C para o contêiner |
| `-e VAR=valor` | Define variável de ambiente na criação | Vale por toda a vida do contêiner |
| `-p HOST:CONTEINER` | Publica uma porta | Detalhado em "Encaminhamento de portas" |

Um contêiner vive enquanto o seu processo principal viver. `podman run IMAGEM echo oi` imprime e termina na hora; um servidor web continua em execução porque fica esperando conexões.

Identificação: ID curto (12 caracteres), ID longo (64) ou nome. Quase todo comando aceita qualquer um dos três. Para ler campos específicos, use `--format`: `--format=json` ou um template Go, como `--format '{{.Names}} {{.Status}}'`.

### Redes do Podman (pp. 34–36)

Cada contêiner tem seu próprio namespace de rede. Para dois contêineres conversarem, eles precisam estar na mesma **rede do Podman**. Separar redes é também uma decisão de segurança: na figura da p. 34, a interface fala com a API por uma rede, e a API fala com o banco por outra; a interface nunca alcança o banco.

Subcomandos de `podman network`: `create`, `ls`, `inspect`, `rm`, `prune`, `connect` e `disconnect`. Para anexar na criação, use `--net` (ou `--network`) com uma ou várias redes separadas por vírgula: `--net rede-a,rede-b`.

Três fatos que decidem se a comunicação funciona:

1. **Rede padrão `podman` não tem DNS.** Contêineres nela só se alcançam por IP. Redes criadas com `podman network create` vêm com DNS habilitado (`dns_enabled: true` no `inspect`), e aí o **nome do contêiner** vira nome de host.
2. **Sem raiz e sem `--net`, o contêiner usa o modo `pasta`** (padrão desde o Podman 5; antes era `slirp4netns`). Ele não entra em nenhuma rede bridge e não pode ser ligado a uma depois: `podman network connect` falha com `"pasta" is not supported: invalid network mode`. A solução é recriar o contêiner com `--net`.
3. **Um contêiner que já está em uma rede bridge pode ganhar outra** com `podman network connect REDE CONTEINER`, sem recriar.

Outros recursos citados: `podman network create -o isolate=true` bloqueia tráfego para outras redes isoladas; todo contêiner recebe `host.containers.internal` no `/etc/hosts` para alcançar serviços do host; `--add-host nome:ip` acrescenta entradas.

### Encaminhamento de portas (pp. 40–41)

Publicar porta resolve outro problema: deixar o **host** (e o que está fora dele) alcançar o serviço. Contêineres na mesma rede não precisam de porta publicada para conversar entre si.

| Forma | Quem alcança |
| --- | --- |
| `-p 8075:80` | Qualquer interface do host (`0.0.0.0`): o próprio host e outras máquinas |
| `-p 127.0.0.1:8075:80` | Só o próprio host, pelo loopback |

A ordem é sempre **host primeiro, contêiner depois**. `podman port NOME` (ou `--all`) mostra os mapeamentos. O IP privado de um contêiner em uma rede sai de `podman inspect`:

```bash
podman inspect NOME --format '{{.NetworkSettings.Networks.REDE.IPAddress}}'
```

Esse template falha se o nome da rede tiver hífen (p. 44). Uma alternativa que funciona com qualquer nome:

```bash
podman inspect NOME --format '{{(index .NetworkSettings.Networks "minha-rede").IPAddress}}'
```

### Entrar no contêiner e trocar arquivos (pp. 46–50)

A camada do contêiner (gravável, efêmera, exclusiva) recebe logs, temporários e qualquer alteração feita em tempo de execução. Para observar e corrigir um contêiner vivo:

- `podman exec [opções] CONTEINER comando`: inicia **um novo processo** dentro do contêiner em execução.
  - `-e VAR=valor` vale só para aquele processo; o próximo `exec` não vê a variável.
  - `-i` mantém a entrada aberta; `-t` aloca um pseudoterminal; juntos (`-it`) dão um shell normal. Só `-i` funciona, mas sem prompt nem histórico; só `-t` mostra o prompt e não aceita entrada.
  - `-l` usa o último contêiner criado (não existe no cliente remoto do Podman).
- `podman cp ORIGEM DESTINO`, em que um dos lados (ou os dois) tem o formato `CONTEINER:caminho`. Útil quando a imagem não tem `cat` ou um editor.

Alterações feitas assim somem quando o contêiner é removido. Mudança permanente se faz na imagem (capítulo 4).

### Ciclo de vida (pp. 54–60)

| Comando | Sinal ou efeito | Estado seguinte |
| --- | --- | --- |
| `podman stop` | SIGTERM; depois de 10 s, SIGKILL (`--time N` muda a espera) | `exited` |
| `podman kill` | SIGKILL direto | `exited` |
| `podman pause` / `unpause` | SIGSTOP / retomada | `paused` / `running` |
| `podman restart` | Para (se preciso) e inicia de novo; serve também para contêiner parado | `running` |
| `podman start` | Inicia um contêiner existente parado | `running` |
| `podman rm` | Remove contêiner parado; em execução, exige `-f` | deixa de existir |
| `podman rm -a` / `-af` | Remove todos os parados / todos, inclusive em execução | |

Parar não é remover: o contêiner parado continua em `podman ps -a`, com sua camada gravável. Para consultar estado: `podman inspect --format '{{.State.Status}}' NOME` (`running`, `exited`, `paused`) ou `{{.State.Running}}` (`true`/`false`). Depois de `rm`, o `inspect` responde `no such object`.

### Quadlets (pp. 59–60)

Para um contêiner subir no boot e ser gerenciado como serviço, sem orquestrador, o Podman gera unidades do systemd a partir de arquivos `NOME.container`. Para usuário comum, eles ficam em `~/.config/containers/systemd/`. A seção `[Container]` traduz opções do `podman run` (por exemplo, `Image=` e `Exec=`), e `[Install]` com `WantedBy=default.target` habilita o serviço. Depois de criar ou mudar o arquivo, rode `systemctl --user daemon-reload` e controle com `systemctl --user start|stop|status NOME.service`. Serviços de usuário param no logout, a menos que você rode `loginctl enable-linger`.

## Exemplos comentados

1. **Estado**: você roda `podman run --name web -p 8080:8080 IMAGEM` e o terminal fica preso aos logs. Pressiona Ctrl+C.
   **Decisão**: o Ctrl+C mandou o sinal de parada ao processo principal; sem `--rm`, o contêiner existe, parado.
   **Efeito**: um novo `podman run --name web ...` falha porque o nome já está em uso. Remova o antigo ou use `-d` desde o início.

2. **Estado**: `api` e `db` foram criados sem `--net`, na sua conta da `workstation`. A `api` não encontra `db`.
   **Decisão**: sem raiz e sem `--net`, ambos usam `pasta`, fora de qualquer rede compartilhada. Não adianta `podman network connect`.
   **Efeito**: crie uma rede, recrie os dois com `--net` e use o nome `db` como host.

3. **Estado**: um painel administrativo deve ser acessível só de dentro da própria máquina.
   **Decisão**: publique em `127.0.0.1:PORTA_HOST:PORTA_CONTEINER`.
   **Efeito**: `curl http://127.0.0.1:PORTA_HOST` funciona no host; o acesso pelo IP da máquina, não.

4. **Estado**: você roda `podman exec -e DEBUG=1 app env` e vê `DEBUG=1`. Depois o aplicativo continua sem modo debug.
   **Decisão**: `exec -e` só afeta o processo do `exec`. O processo principal foi iniciado com o ambiente do `run`.
   **Efeito**: para mudar o ambiente do aplicativo, recrie o contêiner com `-e` no `podman run`.

## Prática orientada

Faça os exercícios na ordem, na `workstation`, como o usuário padrão do curso. Cada um começa com `lab start` e termina com `lab finish` usando o identificador da tabela inicial. As imagens vêm do registro do curso, `registry.lab.example.com:8443`.

| Exercício | Prepare | Decisões a tomar | Observe no terminal |
| --- | --- | --- | --- |
| 2.2 `basics-creating` (pp. 31–33) | Nada além do `lab start` | Quando usar `--rm`; quando usar `-d` | `podman ps` vazio depois de um comando curto; a porta `0.0.0.0:8080->8080/tcp` no `podman ps` do servidor em segundo plano |
| 2.6 `basics-exposing` (pp. 42–45) | Leia os `Containerfile` e o `main.go` dos dois apps para descobrir as portas | Qual rede usar; como o app `cities` descobre o endereço do `times` | `dns_enabled` falso na rede `podman` e verdadeiro na rede criada; a mesma resposta por IP e por nome |
| 2.8 `basics-accessing` (pp. 51–53) | Navegador ou `curl` na `workstation` | Ler o log no host ou dentro do contêiner | O 404 inicial; a linha do log que aponta o caminho errado; o conteúdo do diretório real |
| 2.10 `basics-lifecycle` (pp. 61–63) | Nada além do `lab start` | `stop` com tempo de espera ou `kill` | `.State.Status` mudando de `running` para `exited`; o erro de `rm` sem `-f`; o aviso de SIGKILL no contêiner que ignora SIGTERM |

Depois dos quatro exercícios, faça o **laboratório 2.11 (`basics-podman`, pp. 64–65) com consulta reduzida**: leia só o enunciado, feche o livro e trabalhe. Não abra a solução (pp. 66–68) antes de rodar `lab grade basics-podman`. Pontos de decisão a resolver sozinho:

- em que direção vai cada `podman cp` e qual lado leva o prefixo `CONTEINER:`;
- o que precisa existir antes de criar um contêiner com `--net`;
- por que o cliente consegue falar com o servidor pelo nome, e o que você checaria se não conseguisse.

Ciclo: `lab start basics-podman`, laboratório, `lab grade basics-podman` (repita até passar), `lab finish basics-podman`. Rode o desafio autoral abaixo só depois do `lab finish`.

## Armadilhas típicas e como confirmar a causa

### "Could not resolve host" entre contêineres

Sintoma: `curl http://outro-conteiner:PORTA` falha, e o `curl -s` retorna código 6.

Confirme:

```bash
podman inspect CONTEINER --format '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

```bash
podman network inspect REDE --format '{{.DNSEnabled}}'
```

Se os dois contêineres não aparecem em uma rede em comum, ou se a rede comum é a `podman` (DNS `false`), a causa é a rede, não o aplicativo. Se a lista de redes vier vazia, o contêiner está em `pasta` e precisa ser recriado com `--net`.

### "Connection reset by peer" em `curl http://localhost:PORTA`

Em contêiner sem raiz, `localhost` pode resolver para IPv6. O `pasta` aceita a conexão IPv6, mas o aplicativo só escuta IPv4, e a conexão é reiniciada (p. 40). Confirme repetindo com `curl -4 http://localhost:PORTA` ou `curl http://127.0.0.1:PORTA`: se funcionar, era isso.

### Códigos de saída do `curl` como diagnóstico

| Código | Significado | Causa provável neste capítulo |
| --- | --- | --- |
| 6 | Nome não resolvido | Rede sem DNS ou contêineres em redes diferentes |
| 7 | Conexão recusada ou sem rota | Contêiner parado, porta errada, ou porta publicada só no loopback |
| 0 | Sucesso | |

Use `echo $?` logo depois do `curl -s`.

## Desafio autoral: duas redes, um servidor

**Quando**: depois de `lab finish basics-podman` (as imagens já estarão no cache local). Não há `lab start`; nada avaliado é afetado. Use só nomes com prefixo `estudo-`.

**Onde**: `workstation`, usuário padrão do curso.

**Imagens** (confirmadas nos exercícios 2.6 e 2.11):

```bash
WEB=registry.lab.example.com:8443/ubi9/httpd-24
CLI=registry.lab.example.com:8443/ubi9/ubi-minimal:9.5
```

O que muda em relação ao laboratório: a porta do host é outra e está presa ao loopback, há duas redes em vez de uma, e você vai ligar um contêiner já em execução a uma segunda rede.

**Tarefa**:

1. Crie as redes `estudo-back` e `estudo-front`.
2. Crie o servidor `estudo-web` com `$WEB`, em segundo plano, **só** na rede `estudo-back`, publicando a porta 8080 do contêiner na porta **9080 do host, apenas no loopback**.
3. Coloque no servidor uma página `index.html` com um texto seu, criada na `workstation`. A raiz de documentos dessa imagem é a mesma do laboratório 2.11.
4. Antes de cada teste, escreva a previsão (funciona ou não, e qual código de saída do `curl -s`):
   - a. do host, por `127.0.0.1:9080`;
   - b. do host, pelo IP da `workstation` na porta 9080;
   - c. de um contêiner temporário (`--rm`) com `$CLI` na rede `estudo-back`, por `http://estudo-web:8080`;
   - d. o mesmo, na rede `estudo-front`;
   - e. o mesmo, sem `--net`.
5. Ligue `estudo-web` também à rede `estudo-front`, sem recriá-lo, e repita o teste d.
6. Mostre os IPs de `estudo-web` nas duas redes em um único comando.
7. Pare `estudo-web`, repita o teste a; inicie de novo e repita. A página continua lá?
8. Limpe: remova o contêiner e as duas redes.

**Critérios de aceite**:

- [ ] `podman port estudo-web` mostra `8080/tcp -> 127.0.0.1:9080`.
- [ ] Teste a retorna seu texto; teste b falha com código 7.
- [ ] Teste c retorna seu texto; testes d e e falham com código 6 (antes do passo 5).
- [ ] Depois do passo 5, o teste d retorna seu texto.
- [ ] Um único `podman inspect` lista as duas redes com dois IPs diferentes.
- [ ] Com o contêiner parado, o teste a falha com 7; depois do `start`, a página continua lá.
- [ ] `podman ps -a --filter name=estudo-` e `podman network ls --filter name=estudo-` terminam vazios.
- [ ] Você explica cada falha com suas palavras: qual camada (nome, rede ou porta) impediu a conexão.

<details>
<summary>Pista 1</summary>

O formato de porta com endereço tem três partes: `IP_HOST:PORTA_HOST:PORTA_CONTEINER`. A raiz de documentos do `httpd-24` é `/var/www/html/`. Para descobrir o IP da `workstation`, use `hostname -I` (no laboratório, a tabela da p. 8 também informa).

</details>

<details>
<summary>Pista 2</summary>

Um contêiner temporário que só roda o `curl` é `podman run --rm --net REDE $CLI curl -s URL`. Para ver o código de saída, rode `echo $?` em seguida. Para uma segunda rede, use `podman network connect`.

</details>

<details>
<summary>Pista 3</summary>

Para listar todas as redes e IPs de uma vez, percorra o mapa com `range` no template Go: `{{range $nome, $rede := .NetworkSettings.Networks}}...{{end}}`.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
WEB=registry.lab.example.com:8443/ubi9/httpd-24
CLI=registry.lab.example.com:8443/ubi9/ubi-minimal:9.5

# 1. Redes com DNS habilitado
podman network create estudo-back
podman network create estudo-front

# 2. Servidor só na rede de trás, porta presa ao loopback
podman run -d --name estudo-web --net estudo-back \
  -p 127.0.0.1:9080:8080 "$WEB"
podman port estudo-web
# Saída esperada: 8080/tcp -> 127.0.0.1:9080

# 3. Página própria
echo '<h1>estudo DO188 cap 2</h1>' > ~/estudo-index.html
podman cp ~/estudo-index.html estudo-web:/var/www/html/index.html

# 4a. Host pelo loopback: funciona
curl -s http://127.0.0.1:9080; echo " rc=$?"

# 4b. Host pelo IP da máquina: a porta não escuta ali
curl -s --max-time 3 http://$(hostname -I | awk '{print $1}'):9080; echo " rc=$?"
# Saída esperada: rc=7

# 4c. Mesma rede: o nome resolve
podman run --rm --net estudo-back "$CLI" curl -s http://estudo-web:8080; echo " rc=$?"

# 4d. Outra rede: o nome não existe ali
podman run --rm --net estudo-front "$CLI" curl -s --max-time 3 http://estudo-web:8080; echo " rc=$?"
# Saída esperada: rc=6

# 4e. Sem --net (pasta): também sem DNS de contêineres
podman run --rm "$CLI" curl -s --max-time 3 http://estudo-web:8080; echo " rc=$?"
# Saída esperada: rc=6

# 5. Segunda rede sem recriar (funciona porque estudo-web já está em uma bridge)
podman network connect estudo-front estudo-web
podman run --rm --net estudo-front "$CLI" curl -s http://estudo-web:8080; echo " rc=$?"

# 6. Todas as redes e IPs
podman inspect estudo-web \
  --format '{{range $nome, $rede := .NetworkSettings.Networks}}{{$nome}}={{$rede.IPAddress}} {{end}}'
# Saída esperada: estudo-back=10.89.x.y estudo-front=10.89.z.w

# 7. stop/start preserva a camada do contêiner
podman stop estudo-web
curl -s --max-time 3 http://127.0.0.1:9080; echo " rc=$?"     # rc=7
podman start estudo-web
curl -s http://127.0.0.1:9080; echo " rc=$?"                  # sua página, rc=0

# 8. Limpeza
podman rm -f estudo-web
podman network rm estudo-back estudo-front
rm -f ~/estudo-index.html
podman ps -a --filter name=estudo-
podman network ls --filter name=estudo-
```

Explicação:

- 4b falha na **porta**: ela só escuta no loopback.
- 4d e 4e falham no **nome**: o DNS de uma rede do Podman só conhece contêineres daquela rede, e o modo `pasta` não participa de nenhuma.
- O passo 5 funciona porque `estudo-web` já estava em uma rede bridge. Um contêiner criado sem `--net` (em `pasta`) daria o erro de modo de rede não suportado.
- A página sobrevive ao `stop`/`start` porque está na camada do contêiner, que só some com `rm` (capítulo 1).

Se a página de teste do Apache aparecer em vez da sua, confira o destino do `podman cp`.

</details>

## Perguntas de recuperação

1. Qual a diferença prática entre `podman run --rm` e `podman run` sem `--rm` depois que o processo termina?
2. Por que dois contêineres na rede padrão `podman` não se encontram pelo nome?
3. Você criou um contêiner sem `--net` na sua conta de usuário. O que acontece se tentar `podman network connect`, e qual a solução?
4. Em `-p 127.0.0.1:9080:8080`, o que cada parte significa, e quem consegue acessar?
5. Uma variável passada em `podman exec -e` fica visível para o aplicativo principal? Por quê?
6. Qual a diferença entre `podman stop` e `podman kill`, e quando o `stop` acaba mandando SIGKILL?
7. Onde fica um arquivo Quadlet de usuário, e qual comando o systemd precisa depois de você criá-lo?

## Critérios de domínio

- [ ] `lab grade basics-podman` passa sem você ter aberto a solução.
- [ ] O desafio autoral é concluído com todas as previsões escritas antes e no máximo uma pista consultada.
- [ ] Diante de um `curl` falhando entre contêineres, você diz se o problema é nome, rede ou porta usando o código de saída e um `inspect`.
- [ ] Você cria, para, reinicia e remove um contêiner e diz o estado em cada passo sem rodar `podman ps`.

Se travar:

- rede e DNS: releia "Redes do Podman" (livro pp. 34–36) e refaça o exercício 2.6;
- portas: releia "Encaminhamento de portas" (pp. 40–41) e o exemplo 3;
- `exec` e `cp`: refaça o exercício 2.8;
- estados e sinais: refaça o exercício 2.10 e confira a tabela "Ciclo de vida".

## Registro de execução

- Desafio autoral: sequência verificada **fora** do laboratório oficial, como root, com Podman 4.9.3 em Ubuntu 24.04, usando `docker.io/library/busybox` (servidor `httpd` na porta 8080) e `docker.io/redhat/ubi9-minimal` (cliente) no lugar das imagens do curso. Observados: `dns_enabled` falso na rede `podman` e verdadeiro nas redes criadas; códigos 0, 6 e 7 nos testes previstos; `network connect` sem recriar; os dois IPs no `inspect` com `range`; a falha do template com hífen e a alternativa com `index`; `exec -e` sem efeito no `exec` seguinte; página preservada após `stop`/`start`.
- **Não verificado**: comportamento sem raiz com `pasta` (Podman 5) e as imagens `httpd-24` e `ubi-minimal:9.5` do registro do curso. Confira no laboratório e registre em [PROGRESSO.md](../../PROGRESSO.md).
- Exercícios 2.2, 2.6, 2.8, 2.10 e laboratório 2.11: dependem do ambiente oficial; não executados pelo autor.
