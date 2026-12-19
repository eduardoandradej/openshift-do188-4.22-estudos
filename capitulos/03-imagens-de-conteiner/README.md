# 03 – Imagens de contêiner

Fonte: `03_imagens_de_conteiner.pdf`, capítulo 3, pp. 70–95.

| Seção | Páginas | Tipo | Identificador `lab` |
| --- | ---: | --- | --- |
| 3.1 Registros de imagens de contêiner | 71–77 | Leitura | |
| 3.2 Exercício orientado: Registros de imagens | 78–79 | Exercício | `images-basics` |
| 3.3 Gerenciamento de imagens | 80–85 | Leitura | |
| 3.4 Exercício orientado: Gerenciamento de imagens | 86–89 | Exercício | `images-managing` |
| 3.5 Laboratório: Imagens de contêiner | 90–91 (solução 92–94) | Laboratório com avaliação | `images-lab` |
| 3.6 Sumário | 95 | Leitura | |

## Objetivo

Ao final, você consegue, sem copiar comandos:

- ler uma referência de imagem e dizer de qual registro ela vem, e quando o Podman precisa adivinhar;
- autenticar em um registro, enviar uma imagem com mais de uma tag e saber onde ficou a credencial;
- extrair de uma imagem o comando padrão, a porta, o usuário e as variáveis, local ou remotamente;
- distinguir **remover uma tag** de **remover uma imagem**;
- escolher entre `save`/`load` e `export`/`import` sabendo o que cada um preserva.

Habilidade demonstrável: **fazer backup de uma imagem e de um contêiner, restaurar os dois e provar no terminal o que cada caminho preservou e o que perdeu.**

## Conceitos

### Registro, repositório e tag (pp. 71–75, 80)

Um registro guarda e distribui imagens: Quay.io, Red Hat Registry, Docker Hub, Amazon ECR. No laboratório, o registro das atividades de Podman é `registry.lab.example.com:8443`.

Anatomia de uma referência:

```text
registry.access.redhat.com / ubi9 / nodejs-18 : latest
└──── registro ──────────┘   └ org┘ └ repositório┘ └ tag ┘
```

- **Tag** é um rótulo móvel que aponta para uma imagem. Sem tag, o Podman assume `latest`. Uma imagem pode ter várias tags; todas mostram o mesmo `IMAGE ID`.
- `latest` é má prática para implantação: muda sem aviso e pode trazer alterações incompatíveis. Prefira versões semânticas `MAJOR.MINOR.PATCH` (incompatível, compatível, correção).
- **Digest** (`sha256:...`) identifica o conteúdo exato. Se o digest é igual, a imagem é a mesma, qualquer que seja a tag.

Registros da Red Hat (p. 71): `registry.access.redhat.com` não exige login; `registry.redhat.io` exige. Os dois são pesquisáveis no Red Hat Ecosystem Catalog. As **UBI** (Universal Base Images) são imagens base com um subconjunto do RHEL, livres para usar e redistribuir; o suporte completo vale quando rodam em plataforma Red Hat (p. 73). O Quay.io aceita imagens próprias, públicas sem custo (p. 73).

### Nomes curtos e `registries.conf` (pp. 74–75)

Com um nome não qualificado (`ubi9/python-39`, `nginx`), o Podman consulta `unqualified-search-registries` em `~/.config/containers/registries.conf` (do usuário, tem prioridade) ou `/etc/containers/registries.conf` (global). Se o nome existir em mais de um registro, ele pergunta qual usar. O mesmo arquivo permite bloquear registros (`blocked=true`).

Risco: um nome curto pode trazer uma imagem de um registro que você não pretendia, possivelmente incompatível ou maliciosa. **Use sempre o nome totalmente qualificado.**

### Credenciais (pp. 76–77)

`podman login REGISTRO` guarda a credencial em `${XDG_RUNTIME_DIR}/containers/auth.json`. Ela fica em **base64, que é codificação e não criptografia**: qualquer um que leia o arquivo recupera usuário e senha com `base64 -d`. O Skopeo usa o mesmo arquivo. `podman logout REGISTRO` ou `podman logout --all` remove as credenciais.

### Skopeo: imagens remotas sem baixar (pp. 75–76)

O `skopeo` trabalha com imagens sem passar pelo armazenamento local. Ele usa referências com transporte: `docker://registro/imagem:tag`, `dir:/caminho`, `oci:/caminho:tag`.

- `skopeo inspect docker://IMAGEM`: metadados e tags disponíveis no registro, sem pull.
- `skopeo copy ORIGEM DESTINO`: copia entre registros, ou de registro para diretório, sem pull nem push locais.

### Operações locais com imagens (pp. 80–85)

| Operação | Comando | Detalhe que muda o resultado |
| --- | --- | --- |
| Buscar | `podman search TERMO` ou `podman search REGISTRO/org/` | Sem registro, consulta a lista de `unqualified-search-registries` |
| Baixar | `podman pull` ou `podman image pull` | Sem raiz, as imagens ficam em `~/.local/share/containers`; como root, em `/var/lib/containers`. Uma não enxerga a outra |
| Listar | `podman images` ou `podman image ls` | `--filter reference=NOME` e `--format '{{.Repository}}:{{.Tag}} {{.ID}}'` |
| Compilar | `podman build --file Containerfile --tag REF` | Sem registro no nome, a imagem fica como `localhost/NOME:latest` |
| Marcar | `podman image tag ORIGEM NOVA_REF` | Cria outra referência para o mesmo `IMAGE ID`; nada é copiado |
| Enviar | `podman push REF` | Exige `podman login` no registro da referência; o registro de destino **é o que está no nome** |
| Inspecionar | `podman image inspect REF --format '{{.Config.Cmd}}'` | Campos úteis em `.Config`: `User`, `ExposedPorts`, `Env`, `Entrypoint`, `Cmd`, `WorkingDir`, `Labels` |
| Remover | `podman image rm REF` ou `podman rmi REF` | Ver abaixo |
| Limpar | `podman image prune` (pendentes) / `-a` (sem contêiner) / `-f` (sem perguntar) | Imagem pendente: sem tag e sem outra imagem que a referencie |

**Remover tag versus remover imagem.** `podman image rm REF` tira **aquela referência**. Se outras tags apontam para a mesma imagem, a saída é só `Untagged:` e a imagem continua. Ela só é apagada (`Deleted:`) quando sai a última referência. Se a última referência pertence a uma imagem usada por algum contêiner, mesmo parado, o Podman recusa (`image is in use by a container`). Com `-f`, ele para e remove esses contêineres e depois a imagem.

### Backup: `save`/`load` versus `export`/`import` (pp. 84–85)

| | `podman save` → `podman load` | `podman export` → `podman import` |
| --- | --- | --- |
| Origem | **Imagem** | **Contêiner** (inclui a camada gravável) |
| Camadas | Preservadas | Achatadas em uma só |
| Metadados (`Cmd`, `Entrypoint`, `Env`, rótulos, histórico) | Preservados | **Perdidos** |
| Nome ao restaurar | Volta o nome salvo | Você informa o nome em `import` |
| Alterações feitas no contêiner | Não entram | Entram |

Consequência prática: uma imagem criada por `import` não tem comando padrão. `podman run` sem comando falha, e você precisa informar o que executar.

## Exemplos comentados

1. **Estado**: um colega roda `podman pull ubi9/ubi-minimal:9.5` em uma máquina cuja lista de busca começa por `docker.io`.
   **Decisão**: o nome curto depende de `registries.conf`; ali, o primeiro registro que tiver esse nome vence.
   **Efeito**: ele pode obter uma imagem de origem desconhecida. Correção: nome completo, `registry.access.redhat.com/ubi9/ubi-minimal:9.5`.

2. **Estado**: você compilou com `--tag minha-app` e rodou `podman push minha-app`.
   **Decisão**: a referência é `localhost/minha-app:latest`; não há registro remoto no nome.
   **Efeito**: o push não vai para o registro que você imaginava. Marque com o nome completo (`podman image tag minha-app registry.lab.example.com:8443/developer/minha-app:1.0`) e envie essa referência.

3. **Estado**: `minha-app:latest` e `minha-app:0.1` apontam para a mesma imagem; um contêiner usa `minha-app:0.1`. Você roda `podman rmi minha-app`.
   **Decisão**: sem tag, a referência é `minha-app:latest`, e ainda resta a `0.1`.
   **Efeito**: só `Untagged: localhost/minha-app:latest`. Um segundo `rmi minha-app:0.1` falha por imagem em uso, até você remover o contêiner ou usar `-f`.

4. **Estado**: você precisa levar para outra máquina, sem registro, uma imagem com o comando padrão intacto.
   **Decisão**: `save`/`load`, porque `export`/`import` descarta os metadados.
   **Efeito**: `podman load -i arquivo.tar` recria a imagem com o mesmo ID e a mesma tag.

## Prática orientada

Todas na `workstation`, como o usuário padrão do curso. Credenciais do registro e do cluster estão nas próprias páginas das atividades (pp. 78–79 e 90) e não são repetidas aqui.

| Atividade | Prepare | Decisões a tomar | Observe no terminal |
| --- | --- | --- | --- |
| 3.2 `images-basics` (pp. 78–79) | O exercício faz login no OpenShift. Se o cluster acabou de ligar, espere ficar disponível (ver [capítulo 00](../00-ambiente-de-laboratorio/README.md#armadilha-típica-cluster-ainda-iniciando)) | Em quais registros você precisa estar logado para o `skopeo copy`; por que o pull final funciona depois do `logout --all` | O `skopeo copy` sem pull local; o repositório tornado público na interface web do registro; o pull anônimo dando certo |
| 3.4 `images-managing` (pp. 86–89) | Leia o `Containerfile` fornecido antes de compilar | Que tag usar ao remover; quando é preciso `-f` | `localhost/` e `latest` atribuídos sem você pedir; o `Cmd` vindo da instrução `CMD`; o mesmo `IMAGE ID` nas duas tags; `Untagged` versus `Deleted`; a imagem de volta depois do `load` |

**Laboratório 3.5 (`images-lab`, pp. 90–91) com consulta reduzida.** Este laboratório é diferente: o `lab start` deixa um **script de avaliação contínua** rodando no terminal. Deixe-o aberto, trabalhe em **outro terminal** e volte a ele depois de cada objetivo. Leia só o enunciado e não abra a solução (pp. 92–94) antes do `lab grade`. Pontos de decisão:

- que nome completo a imagem precisa ter para o `podman push` ir ao repositório do usuário pedido;
- como dar uma segunda tag sem recompilar, e se é preciso enviar de novo;
- qual referência o `podman run` deve usar para criar o contêiner a partir da tag pedida.

Ciclo: `lab start images-lab` (deixe rodando), objetivos em outro terminal, `lab grade images-lab` até passar, `lab finish images-lab`. Faça o desafio autoral só depois do `finish`.

## Armadilhas típicas e como confirmar a causa

### "Removi a imagem, mas ela continua aí"

Sintoma: `podman rmi NOME` responde `Untagged:`, e `podman images` ainda mostra o mesmo `IMAGE ID` com outra tag.

Confirme quantas referências apontam para o ID e quais contêineres o usam:

```bash
podman images --format '{{.ID}} {{.Repository}}:{{.Tag}}' | grep ID_CURTO
```

```bash
podman ps -a --filter ancestor=ID_CURTO --format '{{.Names}} {{.Status}}'
```

Se aparecem outras tags, a imagem só some quando a última sair. Se aparece um contêiner, ele bloqueia a remoção da última referência.

### Imagem "sumiu" depois de usar `sudo`

Sintoma: `sudo podman images` não mostra o que `podman images` mostra (ou o contrário). Causa: armazenamentos separados para root (`/var/lib/containers`) e para o usuário (`~/.local/share/containers`). Confirme rodando os dois comandos e comparando. No curso, trabalhe sempre sem `sudo`.

### `podman push` recusado

Confira, nesta ordem: o registro no nome da imagem (`podman images` mostra a referência completa?), o login nesse registro (`podman login --get-login REGISTRO` mostra o usuário se houver sessão) e o namespace (o usuário pode escrever naquela organização?).

## Desafio autoral: o backup que perde o manual

**Quando**: depois de `lab finish images-lab`. Sem `lab start`; nada avaliado é afetado. Use só referências `localhost/estudo-web:*`, contêineres `estudo-*` e arquivos `~/estudo-*.tar`. Não envie nada ao registro do curso.

**Onde**: `workstation`, usuário padrão do curso.

```bash
BASE=registry.lab.example.com:8443/ubi9/httpd-24
```

O que muda em relação ao laboratório: em vez de compilar e enviar, você investiga uma imagem existente, cria tags locais e compara os dois caminhos de backup.

**Tarefa**:

1. Compare o digest de `$BASE` **no registro**, sem baixar, com o digest da cópia local (faça o pull se não tiver). Preveja: iguais ou diferentes?
2. Extraia de `$BASE` o `Entrypoint`, o `Cmd`, as portas expostas e o usuário, em um único comando.
3. Crie as tags `localhost/estudo-web:1.0.0` e `localhost/estudo-web:1.0` a partir de `$BASE`. Preveja os `IMAGE ID`.
4. Crie o contêiner `estudo-src` a partir de `estudo-web:1.0.0`, em segundo plano, com a porta 8080 publicada em `127.0.0.1:9081`. Coloque nele uma página `index.html` com um texto seu e confirme com `curl`.
5. Faça os dois backups: a **imagem** `estudo-web:1.0.0` em `~/estudo-img.tar` e o **contêiner** `estudo-src` em `~/estudo-ctr.tar`.
6. Preveja e verifique:
   - a. `podman rmi localhost/estudo-web:1.0`: `Untagged` ou `Deleted`?
   - b. `podman rmi localhost/estudo-web:1.0.0` com `estudo-src` ainda rodando: erro ou não? Por quê?
7. Remova `estudo-src`. Restaure a imagem com `load` e crie `estudo-load` com porta em `127.0.0.1:9082`. A página servida é a sua ou a padrão?
8. Importe o contêiner como `localhost/estudo-web:import`. Preveja e verifique:
   - a. o `Cmd` e o `Entrypoint` dessa imagem;
   - b. o resultado de `podman run --rm localhost/estudo-web:import` sem comando;
   - c. se a sua página está no sistema de arquivos dessa imagem.
9. Limpe contêineres, tags `estudo-web:*` e arquivos `~/estudo-*`. Não remova `$BASE`.

**Critérios de aceite**:

- [ ] Os dois digests do passo 1 são iguais, e você explica por quê.
- [ ] As duas tags `estudo-web` mostram o mesmo `IMAGE ID` de `$BASE`.
- [ ] 6a e 6b terminam em `Untagged`, sem erro, e você explica por que o contêiner em execução não impediu a remoção da tag.
- [ ] Depois do `load`, a página servida é a padrão do Apache, não a sua.
- [ ] A imagem importada tem `Cmd` e `Entrypoint` vazios, `podman run` sem comando falha com código 125, e a sua página está no sistema de arquivos dela.
- [ ] `podman ps -a --filter name=estudo-` e `podman images --filter reference=estudo-web` terminam vazios; `$BASE` continua presente.
- [ ] Você resume, em duas frases suas, o que `save` guarda que `export` não guarda, e o contrário.

<details>
<summary>Pista 1</summary>

`skopeo inspect` aceita `--format` com template Go, como o Podman. O campo do digest é `.Digest` nos dois. Se o `skopeo` reclamar de certificado nesse registro, acrescente `--tls-verify=false`, como o exercício 3.2 faz para o mesmo registro.

</details>

<details>
<summary>Pista 2</summary>

Vários campos no mesmo template: `'{{.Config.Entrypoint}} {{.Config.Cmd}} {{.Config.ExposedPorts}} {{.Config.User}}'`. A raiz de documentos do `httpd-24` é `/var/www/html/` (capítulo 2).

</details>

<details>
<summary>Pista 3</summary>

No passo 6b, pense em quantas referências ainda apontam para aquele `IMAGE ID` depois de 6a. A recusa por "imagem em uso" só acontece quando você tenta tirar a **última** referência.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
BASE=registry.lab.example.com:8443/ubi9/httpd-24

# 1. Remoto versus local
skopeo inspect --format '{{.Digest}}' "docker://$BASE"
podman pull -q "$BASE"
podman image inspect --format '{{.Digest}}' "$BASE"
# Saída esperada: o mesmo sha256 nas duas linhas. O digest identifica o conteúdo;
# a cópia local é a mesma imagem do registro.

# 2. Metadados de execução
podman image inspect "$BASE" \
  --format 'ep={{.Config.Entrypoint}} cmd={{.Config.Cmd}} portas={{.Config.ExposedPorts}} user={{.Config.User}}'
# Anote os valores: são eles que vão sumir no passo 8.

# 3. Duas tags, nenhuma cópia
podman image tag "$BASE" localhost/estudo-web:1.0.0
podman image tag "$BASE" localhost/estudo-web:1.0
podman images --format '{{.Repository}}:{{.Tag}} {{.ID}}' | grep -E 'estudo-web|httpd-24'
# Saída esperada: três linhas com o mesmo ID.

# 4. Contêiner com alteração própria
podman run -d --name estudo-src -p 127.0.0.1:9081:8080 localhost/estudo-web:1.0.0
echo '<h1>estudo cap 3</h1>' > ~/estudo-index.html
podman cp ~/estudo-index.html estudo-src:/var/www/html/index.html
curl -s http://127.0.0.1:9081

# 5. Backup da imagem e do contêiner
podman save -o ~/estudo-img.tar localhost/estudo-web:1.0.0
podman export -o ~/estudo-ctr.tar estudo-src

# 6a. Só a tag sai
podman rmi localhost/estudo-web:1.0
# 6b. Ainda sobra $BASE apontando para o mesmo ID: de novo, só Untagged
podman rmi localhost/estudo-web:1.0.0

# 7. load devolve a imagem, não o contêiner
podman rm -f estudo-src
podman load -i ~/estudo-img.tar
# Saída esperada: Loaded image: localhost/estudo-web:1.0.0
podman run -d --name estudo-load -p 127.0.0.1:9082:8080 localhost/estudo-web:1.0.0
curl -s http://127.0.0.1:9082 | head -5
# Saída esperada: a página padrão do Apache. A sua página estava na camada do
# contêiner, e save guarda a imagem.

# 8. import devolve o sistema de arquivos, sem metadados
podman import ~/estudo-ctr.tar localhost/estudo-web:import
podman image inspect localhost/estudo-web:import \
  --format 'ep={{.Config.Entrypoint}} cmd={{.Config.Cmd}}'
# Saída esperada: ep=[] cmd=[]
podman run --rm localhost/estudo-web:import; echo "rc=$?"
# Saída esperada: Error: no command or entrypoint provided ... rc=125
podman run --rm localhost/estudo-web:import cat /var/www/html/index.html
# Saída esperada: <h1>estudo cap 3</h1>

# 9. Limpeza
podman rm -f estudo-load
podman rmi localhost/estudo-web:1.0.0 localhost/estudo-web:import
rm -f ~/estudo-img.tar ~/estudo-ctr.tar ~/estudo-index.html
podman ps -a --filter name=estudo-
podman images --filter reference=estudo-web
podman images --filter reference="$BASE"
```

Explicação: `save` guarda a **imagem** com camadas e metadados, então `load` a recria idêntica, com o mesmo ID e o mesmo comando padrão, mas sem o que você mudou dentro do contêiner. `export` guarda o **sistema de arquivos do contêiner**, inclusive a camada gravável, achatado e sem metadados; por isso a imagem importada tem a sua página mas não sabe o que executar. As remoções do passo 6 só tiraram tags porque `$BASE` continuava apontando para a mesma imagem.

</details>

## Perguntas de recuperação

1. Decomponha `registry.lab.example.com:8443/developer/python:3.11-ubi9` em registro, organização, repositório e tag.
2. Por que a Red Hat recomenda nomes totalmente qualificados? Qual arquivo decide o que acontece com um nome curto?
3. O `auth.json` guarda a senha criptografada? Como você remove as credenciais?
4. O que `skopeo inspect` faz que `podman image inspect` não faz?
5. Duas tags com o mesmo `IMAGE ID`: quantas cópias da imagem existem no disco?
6. Quando `podman rmi` responde `Untagged` e quando responde `Deleted`? Quando ele recusa?
7. Você precisa de um backup que preserve o comando padrão da imagem. `save` ou `export`? E se precisar das alterações feitas dentro do contêiner?

## Critérios de domínio

- [ ] `lab grade images-lab` passa sem você ter aberto a solução.
- [ ] O desafio autoral fica completo com as previsões escritas antes e no máximo uma pista consultada.
- [ ] Diante de uma referência de imagem qualquer, você diz para onde iria um `podman push` dela.
- [ ] Você explica, com um `podman images` e um `podman ps -a --filter ancestor=...`, por que uma imagem não foi apagada.

Se travar:

- referências, tags e push: releia "Registro, repositório e tag" e "Operações locais" (livro pp. 80–82) e refaça o exercício 3.4;
- nomes curtos e login: releia pp. 74–77 e refaça o exercício 3.2;
- backups: releia a tabela `save`/`export` (livro pp. 84–85) e refaça os passos 5 a 8 do desafio.

## Registro de execução

- Desafio autoral: sequência verificada **fora** do laboratório oficial, como root, com Podman 4.9.3 e Skopeo em Ubuntu 24.04, usando `docker.io/library/busybox` no lugar de `httpd-24`. Observados: digest igual entre `skopeo inspect` e `podman image inspect`; tags com o mesmo ID; `rmi` de tag resultando em `Untagged` enquanto outra referência existia; recusa por imagem em uso ao remover a última referência, e remoção com `-f`; `load` restaurando nome e ID sem as alterações do contêiner; `import` com `Cmd` e `Entrypoint` vazios, `run` sem comando com código 125 e arquivo do contêiner presente.
- **Não verificado**: a imagem `httpd-24` (página padrão, `/var/www/html`), o comportamento do `skopeo` com o certificado de `registry.lab.example.com:8443` e o modo sem raiz do Podman 5. Confira no laboratório e registre em [PROGRESSO.md](../../PROGRESSO.md).
- Exercícios 3.2 e 3.4 e laboratório 3.5: dependem do ambiente oficial; não executados pelo autor.
