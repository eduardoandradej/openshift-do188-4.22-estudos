# Desafio autoral — Capítulo 7: três serviços, duas redes, um volume

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish compose-lab` |
| Onde | `workstation`, usuário `student` |
| Recursos | Diretório `~/estudo-cap7`, projeto Compose `estudo-cap7`, contêineres `estudo-*` |
| O que muda em relação ao lab | Você escreve o arquivo inteiro a partir de requisitos, **prevê os nomes** que o Compose vai gerar, prova o isolamento de rede por resolução de nomes, carrega dados por um serviço "ferramenta" e compara `stop`, `down` e `down -v` |
| Lições relacionadas | [7.1](7.1-visao-geral-do-compose.md), [7.3](7.3-ambientes-de-desenvolvedor-com-compose.md) |

## Preparação

Imagens do registro do curso já usadas nos capítulos 4, 5 e 7:

```bash
mkdir -p ~/estudo-cap7/site ~/estudo-cap7/carga && cd ~/estudo-cap7
echo '<h1>estudo cap7</h1>' > site/index.html
cat > carga/carga.sql <<'SQL'
CREATE TABLE IF NOT EXISTS tarefa (id serial PRIMARY KEY, titulo text);
INSERT INTO tarefa (titulo) VALUES ('ler 7.1'), ('fazer 7.4');
SQL
```

## Enunciado

Escreva `~/estudo-cap7/compose.yaml` com o nome de projeto `estudo-cap7` e:

| Serviço | Contêiner | Imagem | Requisitos |
|---------|-----------|--------|------------|
| `web` | `estudo-web` | `registry.lab.example.com:8443/ubi9/python-312:latest` | Comando `python3 -u -m http.server 8000 --bind 0.0.0.0 --directory /srv`; `./site` em `/srv` somente leitura com rótulo SELinux; publicado em `127.0.0.1:8088`; só na rede `front-net` |
| `db` | `estudo-db` | `registry.lab.example.com:8443/rhel9/postgresql-13:1` | Usuário `estudo`, senha `estudo123`, banco `tarefas` (valores inventados para este desafio); volume nomeado `dados` em `/var/lib/pgsql/data`; **sem** porta publicada; só na rede `db-net` |
| `ferramenta` | `estudo-ferramenta` | a mesma do `db` | Comando `sleep infinity`; `./carga` em `/carga` somente leitura com rótulo SELinux; inicia depois do `db`; nas **duas** redes |

Antes do `up`, escreva os nomes que você espera para as duas redes e para o volume.
Depois:

1. Suba em segundo plano e confira contêineres, redes e volumes.
2. Prove o isolamento: `web` **não** resolve `db`; `ferramenta` resolve os dois.
3. Carregue `carga.sql` no banco a partir de `ferramenta` e conte as linhas.
4. Faça `stop`/`start` e depois `down`/`up`: os dados sobrevivem?
5. Mude a porta publicada do `web` para `8089` e aplique a mudança.
6. Limpe com `down -v` e confira o que sobrou.

## Critérios de aceite

- [ ] Redes `estudo-cap7_front-net` e `estudo-cap7_db-net` e volume `estudo-cap7_dados` (como você previu).
- [ ] `curl http://127.0.0.1:8088` mostra o `index.html`; `podman port estudo-db` vazio.
- [ ] `getent hosts db` dentro de `estudo-web` falha (rc 2); dentro de `estudo-ferramenta`, resolve `db` e `web`.
- [ ] A carga mostra `CREATE TABLE` e `INSERT 0 2`; a contagem dá **2**.
- [ ] Depois de `stop`/`start` **e** de `down`/`up`, a contagem continua **2**.
- [ ] A porta 8089 responde depois de aplicar a mudança, e a 8088 não.
- [ ] Depois de `down -v`, o volume `estudo-cap7_dados` sumiu; nenhum contêiner `estudo-*` resta.

<details>
<summary>Pista 1</summary>

Use as chaves de topo `name`, `services`, `networks` e `volumes`. Em cada serviço:
`image`, `container_name`, `command`, `environment`, `volumes`, `ports`, `networks`,
`depends_on`. As variáveis da imagem de PostgreSQL da Red Hat são as do capítulo 5.

</details>

<details>
<summary>Pista 2</summary>

`podman-compose exec SERVIÇO comando` roda no contêiner do serviço e aceita `-e`. O
`psql` precisa de `-h db`, usuário e banco; a senha vai em `PGPASSWORD`.

</details>

<details>
<summary>Resolução comentada</summary>

```yaml
name: estudo-cap7
services:
  web:
    image: registry.lab.example.com:8443/ubi9/python-312:latest
    container_name: estudo-web
    command: python3 -u -m http.server 8000 --bind 0.0.0.0 --directory /srv
    volumes:
      - ./site:/srv:ro,Z
    ports:
      - "127.0.0.1:8088:8000"
    networks:
      - front-net
  db:
    image: registry.lab.example.com:8443/rhel9/postgresql-13:1
    container_name: estudo-db
    environment:
      POSTGRESQL_USER: estudo
      POSTGRESQL_PASSWORD: estudo123
      POSTGRESQL_DATABASE: tarefas
    volumes:
      - dados:/var/lib/pgsql/data
    networks:
      - db-net
  ferramenta:
    image: registry.lab.example.com:8443/rhel9/postgresql-13:1
    container_name: estudo-ferramenta
    command: sleep infinity
    volumes:
      - ./carga:/carga:ro,Z
    depends_on:
      - db
    networks:
      - front-net
      - db-net
networks:
  front-net: {}
  db-net: {}
volumes:
  dados: {}
```

```bash
cd ~/estudo-cap7
podman-compose up -d
podman-compose ps
podman network ls --filter name=estudo-cap7
podman volume ls --filter name=estudo-cap7

curl -s http://127.0.0.1:8088
podman port estudo-db
# (vazio: o banco só é alcançável pela rede db-net)

podman-compose exec web getent hosts db; echo "rc=$?"
# rc=2 — web e db não compartilham rede
podman-compose exec ferramenta getent hosts db web
# dois endereços: ferramenta está nas duas redes

podman-compose exec -e PGPASSWORD=estudo123 ferramenta \
  psql -h db -U estudo -d tarefas -f /carga/carga.sql
# CREATE TABLE / INSERT 0 2
podman-compose exec -e PGPASSWORD=estudo123 ferramenta \
  psql -h db -U estudo -d tarefas -tAc 'select count(*) from tarefa'
# 2

podman-compose stop && podman-compose start
podman-compose down && podman-compose up -d
# repita a contagem: 2 — o volume nomeado sobrevive a stop e a down

sed -i 's/127.0.0.1:8088:8000/127.0.0.1:8089:8000/' compose.yaml
podman-compose down && podman-compose up -d
curl -s http://127.0.0.1:8089; curl -s --max-time 3 http://127.0.0.1:8088; echo "8088 rc=$?"

podman-compose down -v
podman volume ls
podman ps -a --filter name=estudo-
```

Explicação:

- A **planta** fixa os nomes: com `name: estudo-cap7`, o prefixo deixa de ser o nome do diretório.
- O isolamento é de **resolução de nomes por rede**: quem não compartilha rede não se
  enxerga, e o banco não precisa de `-p`.
- No `stop`, os contêineres de `web` e `ferramenta` saem com **137**: `http.server` e
  `sleep` como PID 1 ignoram `SIGTERM` e são mortos após 10 s.
- Mudar o arquivo não altera contêineres em execução: é preciso recriá-los.
- `down -v` remove o volume declarado; volumes **anônimos** criados pela instrução
  `VOLUME` de uma imagem podem sobrar — confira com `podman volume ls` antes de usar
  `podman volume prune` (que remove **todos** os volumes sem uso).

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3, podman-compose 1.6.0; `docker.io/library/python:3.12-alpine` e `docker.io/library/postgres:16-alpine` (variáveis `POSTGRES_*`, dados em `/var/lib/postgresql/data`) | ✅ redes `estudo-cap7_front-net`/`db-net` e volume `estudo-cap7_dados`; `curl` 8088 OK; `web` não resolve `db` (rc 2); `ferramenta` resolve os dois; carga `CREATE TABLE`/`INSERT 0 2`; contagem 2 após `stop`/`start` e após `down`/`up`; `stop` com saída 137 em `web` e `ferramenta`; troca para 8089 aplicada com `down`/`up` (8088 rc 7); `down -v` removeu o volume nomeado e deixou os anônimos da imagem |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: `getent` e `sleep` nas imagens `ubi9/python-312` e `rhel9/postgresql-13:1`
(com `command` substituindo o `CMD`) e o `podman compose`
do Podman 5 como *wrapper*.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
