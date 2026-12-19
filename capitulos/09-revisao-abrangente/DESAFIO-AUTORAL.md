# Desafio autoral — Capítulo 9: o Mural em um único `compose.yaml`

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish compreview-beeper` e do [Simulado A](REVISAO.md#simulado-a--conteinerizar-o-mural-tempo-alvo-25-min) |
| Onde | `workstation`, usuário `student` |
| Recursos | Diretório `~/estudo-cap9` (do Simulado A), projeto Compose `estudo-mural`, contêineres e imagens `estudo-mural-*` |
| O que muda em relação ao lab | Em vez de uma sequência de `podman network create`, `build` e `run`, um **único arquivo** declara as três camadas **e constrói as imagens**; os nomes dos serviços substituem os nomes dos contêineres na comunicação |
| Lições relacionadas | [9.1](9.1-revisao-abrangente.md), [7.1](../07-aplicativos-com-compose/7.1-visao-geral-do-compose.md), [4.3](../04-imagens-personalizadas/4.3-instrucoes-avancadas.md) |

## Preparação

Remova os contêineres, redes e volume do Simulado A (mantenha o código e os
Containerfiles em `~/estudo-cap9`), conforme a seção *Limpeza* da [revisão](REVISAO.md#limpeza)
— exceto o `rm -rf`.

## Enunciado

Escreva `~/estudo-cap9/compose.yaml` com o nome de projeto `estudo-mural` e:

| Serviço | Contêiner | Origem | Requisitos |
|---------|-----------|--------|------------|
| `db` | `estudo-mural-db` | `registry.lab.example.com:8443/rhel9/postgresql-13:1` | Mesmo usuário, senha e banco do Simulado A; volume `dados` em `/var/lib/pgsql/data`; só na rede `back` |
| `api` | `estudo-mural-api` | **construída** de `./estudo-mural-api`, com a imagem resultante `localhost/estudo-mural-api:v2` | `DB_HOST` apontando para o **serviço** do banco; inicia depois do `db`; redes `back` e `front` |
| `ui` | `estudo-mural-ui` | **construída** de `./estudo-mural-ui`, com a imagem `localhost/estudo-mural-ui:v2` | Inicia depois da `api`; porta 8080 do contêiner na 8090 do host; só na rede `front` |

Ajuste o `nginx.conf` para que o proxy aponte para o **nome do serviço** da API, não
para o nome do contêiner.

Antes do `up`, escreva: quais nomes terão as duas redes e o volume? Por que o
`depends_on` resolve aqui o defeito 1 do [Simulado B](REVISAO.md#simulado-b--diagnosticar-o-mural-quebrado-tempo-alvo-15-min),
mesmo sem garantir que a API esteja **pronta**?

Depois: suba tudo, teste, grave uma linha no banco, faça `down` e `up` e confira a
linha; termine com `down -v`.

## Critérios de aceite

- [ ] `podman-compose up -d` constrói as duas imagens (aparecem as etapas `STEP` do build) e sobe os três contêineres.
- [ ] `podman images` mostra `localhost/estudo-mural-api:v2` e `localhost/estudo-mural-ui:v2`.
- [ ] Redes `estudo-mural_back` e `estudo-mural_front`; volume `estudo-mural_dados`.
- [ ] `curl -s http://localhost:8090/api/saude` devolve `"db":"ok"` e `"db_host":"db"`.
- [ ] A linha gravada sobrevive a `down` + `up`.
- [ ] Depois de `down -v`, nenhum contêiner nem volume `estudo-mural*` resta.

<details>
<summary>Pista 1</summary>

No serviço, `build:` recebe o diretório de contexto (onde está o Containerfile) e
`image:` dá o nome da imagem construída. Os nomes dos **serviços** (`db`, `api`) são
resolvidos nas redes do projeto.

</details>

<details>
<summary>Pista 2</summary>

O nginx resolve o destino do `proxy_pass` ao iniciar. Com `depends_on`, o contêiner da
API já existe na rede `front` quando a interface sobe — o nome resolve, mesmo que a API
ainda esteja inicializando.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
cd ~/estudo-cap9
sed -i 's#http://estudo-mural-api:3000/#http://api:3000/#' estudo-mural-ui/nginx.conf
```

```yaml
name: estudo-mural
services:
  db:
    image: registry.lab.example.com:8443/rhel9/postgresql-13:1
    container_name: estudo-mural-db
    environment:
      POSTGRESQL_USER: mural
      POSTGRESQL_PASSWORD: mural123
      POSTGRESQL_DATABASE: recados
    volumes:
      - dados:/var/lib/pgsql/data
    networks:
      - back
  api:
    build: ./estudo-mural-api
    image: localhost/estudo-mural-api:v2
    container_name: estudo-mural-api
    environment:
      DB_HOST: db
    depends_on:
      - db
    networks:
      - back
      - front
  ui:
    build: ./estudo-mural-ui
    image: localhost/estudo-mural-ui:v2
    container_name: estudo-mural-ui
    depends_on:
      - api
    ports:
      - "8090:8080"
    networks:
      - front
networks:
  back: {}
  front: {}
volumes:
  dados: {}
```

```bash
podman-compose up -d
podman ps --format '{{.Names}} {{.Status}} {{.Ports}}'
podman images | grep estudo-mural
podman network ls --filter name=estudo-mural
curl -s http://localhost:8090/api/saude; echo
# {"api":"ok","db":"ok","db_host":"db","versao":"1.0.0"}

podman exec estudo-mural-db psql -d recados -c "CREATE TABLE recado (t text); INSERT INTO recado VALUES ('via compose');"
podman-compose down && podman-compose up -d
podman exec estudo-mural-db psql -d recados -tAc "SELECT t FROM recado"
# via compose

podman-compose down -v
podman rmi localhost/estudo-mural-api:v2 localhost/estudo-mural-ui:v2
```

Explicação:

- O mesmo aplicativo do Simulado A, agora **declarativo**: o arquivo é versionável e
  substitui uma dúzia de comandos.
- Na rede do projeto, o **nome do serviço** (`db`, `api`) é resolvido; por isso
  `DB_HOST: db` e `proxy_pass http://api:3000/`.
- `depends_on` cria os contêineres em ordem, então o nome `api` já existe quando o
  nginx inicia. Ele **não** espera a API aceitar conexões: um aplicativo que precisasse
  disso ao iniciar ainda poderia falhar.
- `down` preserva o volume; `down -v` o remove junto com os dados.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3, podman-compose 1.6.0; Containerfiles com `docker.io/library/node:22-alpine` e `nginx:alpine`; banco `docker.io/library/postgres:16-alpine` (variáveis `POSTGRES_*`, dados em `/var/lib/postgresql/data`) | ✅ `up -d` construiu as duas imagens `:v2` e subiu os três contêineres; redes `estudo-mural_back`/`front`; `/api/saude` com `"db":"ok"` e `"db_host":"db"`; linha preservada após `down`/`up`; `down -v` removeu o volume |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: o build com as imagens do curso via `podman-compose` e o `psql` local
na imagem `rhel9/postgresql-13:1`.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão integrada →](REVISAO.md)
