# Desafio autoral — Capítulo 5: o banco que sobrevive à troca de contêiner

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish persisting-lab` |
| Onde | `workstation`, usuário `student` |
| Recursos | Rede `estudo-dbnet`, volumes `estudo-pgdata` e `estudo-pgdata-copia`, contêineres `estudo-*`, diretório `~/estudo-cap5` |
| O que muda em relação ao lab | Você escolhe e prova o destino dos dados: carrega por um cliente efêmero sem publicar porta, recria o contêiner, clona o volume por export/import e compara com um banco em `tmpfs` |
| Lições relacionadas | [5.1](5.1-montagem-de-volumes.md), [5.3](5.3-trabalho-com-bancos-de-dados.md) |

## Preparação

Imagem confirmada no exercício 5.4 (PDF p. 155–162). Os valores de usuário, senha e
banco abaixo são **inventados para este desafio**; não são os do laboratório.

```bash
PG=registry.lab.example.com:8443/rhel9/postgresql-15:latest
ENVS="-e POSTGRESQL_USER=estudo -e POSTGRESQL_PASSWORD=estudo123 -e POSTGRESQL_DATABASE=catalogo"
mkdir -p ~/estudo-cap5 && cd ~/estudo-cap5
cat > dados.sql <<'SQL'
CREATE TABLE livro (id serial PRIMARY KEY, titulo text);
INSERT INTO livro (titulo) VALUES ('Podman 5'), ('OpenShift 4.22');
SQL
```

## Enunciado

1. Crie a rede `estudo-dbnet` e o volume `estudo-pgdata`.
2. Crie o banco `estudo-db` em segundo plano, **só** na rede, **sem publicar porta**,
   com o diretório de dados (`/var/lib/pgsql/data`) no volume.
3. Carregue `dados.sql` usando um **contêiner cliente efêmero** na mesma rede, com o
   arquivo montado por bind. Preveja: que rótulo de SELinux a montagem precisa?
4. Antes de cada verificação, escreva a previsão:
   - a. `podman port estudo-db` mostra algo?
   - b. depois de `podman rm -f estudo-db` e de recriá-lo com o **mesmo** volume, quantas linhas tem `livro`?
   - c. onde, no host, estão os arquivos do banco?
5. Faça um backup **lógico** com `pg_dump` e traga o arquivo para `~/estudo-cap5`.
6. Pare `estudo-db`, exporte o volume para um `.tar`, importe-o num volume novo
   `estudo-pgdata-copia` e suba `estudo-db2` com ele. Os dados estão lá?
7. Suba `estudo-tmp` com o diretório de dados em **tmpfs** (512M), crie uma tabela com
   uma linha, **reinicie** o contêiner e consulte de novo. Preveja antes.
8. Limpe tudo: contêineres, volumes, rede e diretório.

## Critérios de aceite

- [ ] `podman port estudo-db` não mostra nada, e mesmo assim o cliente efêmero carregou os dados pelo nome `estudo-db`.
- [ ] Após remover e recriar `estudo-db` com o mesmo volume, `livro` tem 2 linhas.
- [ ] `podman volume inspect` mostra o `Mountpoint` sob `~/.local/share/containers/storage/volumes/`.
- [ ] O arquivo `.dump` existe em `~/estudo-cap5`.
- [ ] `estudo-db2`, com o volume importado, mostra os dois títulos.
- [ ] Depois do `restart`, a tabela criada em `estudo-tmp` não existe mais.
- [ ] `podman ps -a --filter name=estudo-`, `podman volume ls --filter name=estudo-` e `podman network ls --filter name=estudo-` terminam vazios.
- [ ] Você explica, com suas palavras, por que o volume foi exportado **com o banco parado** e por que o `pg_dump` não exige isso.

<details>
<summary>Pista 1</summary>

O cliente efêmero é a própria imagem do PostgreSQL rodando `psql` com `-h estudo-db`,
`--network estudo-dbnet`, `--rm` e a senha em `PGPASSWORD`. A montagem bind de um
arquivo do seu diretório pessoal precisa de `:Z` para o SELinux.

</details>

<details>
<summary>Pista 2</summary>

`podman volume export VOLUME --output ARQ.tar` e `podman volume import VOLUME ARQ.tar`.
O volume de destino precisa existir antes do `import`. A imagem exige as mesmas
variáveis `POSTGRESQL_*` mesmo quando o diretório de dados já está preenchido.

</details>

<details>
<summary>Pista 3</summary>

tmpfs: `--mount type=tmpfs,tmpfs-size=512M,destination=/var/lib/pgsql/data`. Dê alguns
segundos ao banco depois de cada início antes de consultar.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
cd ~/estudo-cap5

# 1–2. Banco só na rede, dados no volume
podman network create estudo-dbnet
podman volume create estudo-pgdata
podman run -d --name estudo-db --net estudo-dbnet $ENVS \
  -v estudo-pgdata:/var/lib/pgsql/data "$PG"
podman port estudo-db
# Saída esperada: nada. O banco não está exposto ao host.

# 3. Cliente efêmero pela rede, script por bind com :Z
sleep 10
podman run --rm --net estudo-dbnet -e PGPASSWORD=estudo123 \
  -v ./dados.sql:/tmp/dados.sql:Z "$PG" \
  psql -h estudo-db -U estudo -d catalogo -f /tmp/dados.sql
# Saída esperada: CREATE TABLE / INSERT 0 2

# 4b. Recriar o contêiner, mesmo volume
podman rm -f estudo-db
podman run -d --name estudo-db --net estudo-dbnet $ENVS \
  -v estudo-pgdata:/var/lib/pgsql/data "$PG"
sleep 10
podman exec estudo-db psql -d catalogo -tAc 'select count(*) from livro'
# Saída esperada: 2

# 4c. Onde estão os arquivos
podman volume inspect estudo-pgdata --format '{{.Mountpoint}}'

# 5. Backup lógico com o banco em execução
podman exec estudo-db pg_dump -Fc catalogo -f /tmp/catalogo.dump
podman cp estudo-db:/tmp/catalogo.dump .
ls -l catalogo.dump

# 6. Cópia física do volume: banco parado para os arquivos ficarem consistentes
podman stop estudo-db
podman volume export estudo-pgdata --output pgdata.tar
podman volume create estudo-pgdata-copia
podman volume import estudo-pgdata-copia pgdata.tar
podman run -d --name estudo-db2 --net estudo-dbnet $ENVS \
  -v estudo-pgdata-copia:/var/lib/pgsql/data "$PG"
sleep 10
podman exec estudo-db2 psql -d catalogo -tAc 'select titulo from livro order by id'
# Saída esperada: Podman 5 / OpenShift 4.22

# 7. tmpfs: rápido e efêmero
podman run -d --name estudo-tmp --net estudo-dbnet $ENVS \
  --mount type=tmpfs,tmpfs-size=512M,destination=/var/lib/pgsql/data "$PG"
sleep 10
podman exec estudo-tmp psql -d catalogo -tAc \
  'create table t(x int); insert into t values (1); select count(*) from t'
podman restart estudo-tmp
sleep 10
podman exec estudo-tmp psql -d catalogo -tAc 'select count(*) from t'; echo "rc=$?"
# Saída esperada: erro "relation "t" does not exist" e rc diferente de 0.
# O banco foi inicializado de novo num diretório vazio.

# 8. Limpeza
podman rm -f estudo-db estudo-db2 estudo-tmp
podman volume rm estudo-pgdata estudo-pgdata-copia
podman network rm estudo-dbnet
cd ~ && rm -rf ~/estudo-cap5
```

Explicação:

- Os dados viveram no **volume**, não no contêiner: recriar `estudo-db` não os afetou.
- O cliente alcançou o banco **pelo nome**, pela rede com DNS; nenhuma porta foi publicada.
- `podman volume export` copia **arquivos**: com o banco rodando, eles podem estar a
  meio de uma gravação. O `pg_dump` pede os dados **ao próprio banco**, que garante
  uma visão consistente mesmo em execução.
- O `tmpfs` vive em memória e é recriado vazio a cada início do contêiner.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3; `docker.io/library/postgres:16-alpine` (variáveis `POSTGRES_*`, dados em `/var/lib/postgresql/data`) no lugar de `rhel9/postgresql-15` | ✅ `podman port` vazio; carga pelo cliente efêmero com bind `:Z`; 2 linhas após recriar com o mesmo volume; `pg_dump` + `podman cp`; export/import do volume e segundo banco com os dois títulos; tabela perdida no `tmpfs` após `restart` |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: o comportamento da imagem `rhel9/postgresql-15` (variáveis
`POSTGRESQL_*`, `psql` local sem `-U`, permissões do `tmpfs` para o usuário do banco)
e o modo sem raiz.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
