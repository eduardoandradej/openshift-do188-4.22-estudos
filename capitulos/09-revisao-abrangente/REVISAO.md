# Revisão integrada — Capítulos 1 a 8

Dois **simulados autorais**, por especificação e com tempo, para treinar antes do
laboratório 9.3, mais questões integradas. O cenário é **original** ("Mural de recados")
e não reproduz o enunciado oficial.

> **Onde praticar:** na `workstation`, **fora** de uma atividade oficial (antes de
> `lab start compreview-beeper` ou depois de `lab finish`). Todas as senhas são
> fictícias. As imagens são as do registro do curso usadas nos capítulos 4, 5 e 9.

---

## Preparação comum (fora do cronômetro)

Crie o código-fonte do Mural: uma API Node.js **sem dependências** que informa se
alcança o banco, e uma interface estática servida pelo nginx com proxy reverso para a API.

```bash
mkdir -p ~/estudo-cap9/estudo-mural-api/src ~/estudo-cap9/estudo-mural-ui && cd ~/estudo-cap9

cat > estudo-mural-api/package.json <<'ARQ'
{
  "name": "estudo-mural-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "node build.js"
  }
}
ARQ

cat > estudo-mural-api/build.js <<'ARQ'
const fs = require('fs');
fs.mkdirSync('dist', { recursive: true });
fs.copyFileSync('src/server.js', 'dist/server.js');
fs.writeFileSync('dist/versao.json', JSON.stringify({ versao: '1.0.0', compilado: new Date().toISOString() }));
console.log('build concluido em dist/');
ARQ

cat > estudo-mural-api/src/server.js <<'ARQ'
const http = require('http');
const net = require('net');
const versao = require('./versao.json');

const PORTA = Number(process.env.PORT || 3000);
const DB_HOST = process.env.DB_HOST || 'localhost';
const DB_PORT = Number(process.env.DB_PORT || 5432);

function bancoAcessivel() {
  return new Promise((resolve) => {
    const s = net.connect({ host: DB_HOST, port: DB_PORT, timeout: 2000 });
    s.on('connect', () => { s.destroy(); resolve(true); });
    s.on('timeout', () => { s.destroy(); resolve(false); });
    s.on('error', () => resolve(false));
  });
}

http.createServer(async (req, res) => {
  if (req.url === '/saude') {
    const ok = await bancoAcessivel();
    res.writeHead(ok ? 200 : 503, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ api: 'ok', db: ok ? 'ok' : 'falha', db_host: DB_HOST, versao: versao.versao }));
    return;
  }
  res.writeHead(404, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ erro: 'rota inexistente' }));
}).listen(PORTA, '0.0.0.0', () => console.log(`estudo-mural-api escutando em 0.0.0.0:${PORTA}, banco em ${DB_HOST}:${DB_PORT}`));
ARQ

cat > estudo-mural-ui/index.html <<'ARQ'
<!DOCTYPE html>
<html lang="pt-BR">
<head><meta charset="utf-8"><title>Mural</title></head>
<body>
<h1>Mural de recados</h1>
<pre id="saude">consultando /api/saude ...</pre>
<script>
fetch('/api/saude').then(r => r.text()).then(t => { document.getElementById('saude').textContent = t; });
</script>
</body>
</html>
ARQ

cat > estudo-mural-ui/nginx.conf <<'ARQ'
worker_processes 1;
error_log /dev/stderr;
pid /tmp/nginx.pid;

events {
    worker_connections 64;
}

http {
    include /etc/nginx/mime.types;
    access_log /dev/stdout;
    client_body_temp_path /tmp/client_body;
    proxy_temp_path /tmp/proxy;
    fastcgi_temp_path /tmp/fastcgi;
    uwsgi_temp_path /tmp/uwsgi;
    scgi_temp_path /tmp/scgi;

    server {
        listen 8080;
        root /usr/share/nginx/html;

        location /api/ {
            proxy_pass http://estudo-mural-api:3000/;
        }
    }
}
ARQ
```

O `nginx.conf` grava apenas em `/tmp` e escuta na porta 8080 para funcionar sem raiz.

---

## Simulado A — Conteinerizar o Mural (tempo-alvo: 25 min)

### Especificação

1. Redes do Podman **`estudo-mural-back`** e **`estudo-mural-front`**, com DNS habilitado.
2. Contêiner **`estudo-mural-db`**:
   - imagem `registry.lab.example.com:8443/rhel9/postgresql-13:1`;
   - só na rede `estudo-mural-back`, **sem** porta publicada;
   - volume **`estudo-mural-dados`** em `/var/lib/pgsql/data`;
   - usuário `mural`, senha `mural123`, banco `recados`.
3. Imagem **`estudo-mural-api:v1`**, construída com `~/estudo-cap9/estudo-mural-api/Containerfile` em **dois estágios**:
   - estágio `builder` a partir de `registry.lab.example.com:8443/ubi9/nodejs-22:1`, como `root`,
     diretório de trabalho `/opt/app-root/src`, copiando o contexto e executando `npm run build`
     (gera `dist/`);
   - estágio final a partir de `registry.lab.example.com:8443/ubi10/nodejs-22-minimal:10.0`,
     diretório de trabalho `/opt/app-root/src`, com **só** o conteúdo de `dist/` do `builder`,
     porta 3000 documentada e ponto de entrada `node server.js` em forma exec.
4. Contêiner **`estudo-mural-api`**: imagem `estudo-mural-api:v1`, nas **duas** redes, com `DB_HOST=estudo-mural-db`.
5. Imagem **`estudo-mural-ui:v1`**, com `~/estudo-cap9/estudo-mural-ui/Containerfile` a partir de
   `registry.lab.example.com:8443/ubi8/nginx-118:1`: `nginx.conf` em `/etc/nginx/`,
   `index.html` em `/usr/share/nginx/html/`, porta 8080 documentada e ponto de entrada
   `nginx -g "daemon off;"`.
6. Contêiner **`estudo-mural-ui`**: imagem `estudo-mural-ui:v1`, só na rede `estudo-mural-front`, porta do
   contêiner 8080 publicada na porta **8090** do host.
7. Teste: `curl http://localhost:8090/api/saude` devolve `"db":"ok"`.
8. Persistência: crie a tabela `recado` com uma linha, **recrie** `estudo-mural-db` com o mesmo
   volume e mostre que a linha continua lá.

### Checklist de verificação

- [ ] `podman network inspect estudo-mural-back --format '{{.DNSEnabled}}'` → `true` (idem `estudo-mural-front`).
- [ ] `podman port estudo-mural-db` vazio; `podman inspect estudo-mural-db --format '{{.Mounts}}'` mostra `estudo-mural-dados`.
- [ ] `podman run --rm --entrypoint ls estudo-mural-api:v1` lista só `server.js` e `versao.json` (nada de `build.js`, `src/` ou `package.json`).
- [ ] `podman inspect estudo-mural-api --format '{{.NetworkSettings.Networks}}'` lista as duas redes.
- [ ] `podman exec estudo-mural-api env | grep DB_HOST` → `DB_HOST=estudo-mural-db`.
- [ ] `podman exec estudo-mural-ui getent hosts estudo-mural-db` **não** resolve (isolamento).
- [ ] `curl http://localhost:8090/` mostra "Mural de recados"; `/api/saude` mostra `"db":"ok"`.
- [ ] Depois de recriar `estudo-mural-db`, `select` mostra a linha criada.

<details>
<summary>Solução de referência (abra só depois de tentar)</summary>

`~/estudo-cap9/estudo-mural-api/Containerfile`:

```dockerfile
FROM registry.lab.example.com:8443/ubi9/nodejs-22:1 AS builder
USER root
WORKDIR /opt/app-root/src
COPY . .
RUN npm run build

FROM registry.lab.example.com:8443/ubi10/nodejs-22-minimal:10.0
WORKDIR /opt/app-root/src
COPY --from=builder /opt/app-root/src/dist/ .
EXPOSE 3000
ENTRYPOINT ["node", "server.js"]
```

`~/estudo-cap9/estudo-mural-ui/Containerfile`:

```dockerfile
FROM registry.lab.example.com:8443/ubi8/nginx-118:1
COPY nginx.conf /etc/nginx/nginx.conf
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 8080
ENTRYPOINT ["nginx", "-g", "daemon off;"]
```

```bash
cd ~/estudo-cap9
podman network create estudo-mural-back
podman network create estudo-mural-front

podman run -d --name estudo-mural-db --net estudo-mural-back -v estudo-mural-dados:/var/lib/pgsql/data \
  -e POSTGRESQL_USER=mural -e POSTGRESQL_PASSWORD=mural123 -e POSTGRESQL_DATABASE=recados \
  registry.lab.example.com:8443/rhel9/postgresql-13:1

podman build -t estudo-mural-api:v1 estudo-mural-api
podman build -t estudo-mural-ui:v1 estudo-mural-ui

podman run -d --name estudo-mural-api --net estudo-mural-back,estudo-mural-front -e DB_HOST=estudo-mural-db estudo-mural-api:v1
podman run -d --name estudo-mural-ui --net estudo-mural-front -p 8090:8080 estudo-mural-ui:v1

curl -s http://localhost:8090/api/saude; echo
# {"api":"ok","db":"ok","db_host":"estudo-mural-db","versao":"1.0.0"}

podman exec estudo-mural-db psql -d recados -c "CREATE TABLE recado (t text); INSERT INTO recado VALUES ('primeiro recado');"
podman rm -f estudo-mural-db
podman run -d --name estudo-mural-db --net estudo-mural-back -v estudo-mural-dados:/var/lib/pgsql/data \
  -e POSTGRESQL_USER=mural -e POSTGRESQL_PASSWORD=mural123 -e POSTGRESQL_DATABASE=recados \
  registry.lab.example.com:8443/rhel9/postgresql-13:1
podman exec estudo-mural-db psql -d recados -tAc "SELECT t FROM recado"
# primeiro recado
```

Por quê:

- **`USER root` no `builder`:** a imagem de build roda sem raiz e o `npm run build` grava
  `dist/` no diretório de trabalho; a imagem final continua com o usuário padrão dela.
- **Só `dist/` no estágio final:** a imagem de execução não leva código-fonte, script de
  build nem ferramentas de compilação.
- **`DB_HOST=estudo-mural-db`:** a API acha o banco pelo nome na rede `estudo-mural-back`; a interface
  acha a API pelo nome na rede `estudo-mural-front`. A API recriar ou o banco mudar de IP não importa.
- A API continua respondendo `"db":"ok"` depois que o banco é recriado: o nome é resolvido
  a cada conexão.

</details>

---

## Simulado B — Diagnosticar o Mural quebrado (tempo-alvo: 15 min)

### Preparação do cenário (rode antes de iniciar o cronômetro, com o Simulado A concluído)

```bash
podman rm -f estudo-mural-ui estudo-mural-api
podman run -d --name estudo-mural-ui --net estudo-mural-front -p 8090:80 estudo-mural-ui:v1
podman run -d --name estudo-mural-api --net estudo-mural-front -e DB_HOST=estudo-mural-db estudo-mural-api:v1
clear
```

### Especificação

1. Descubra **por que** `estudo-mural-ui` não está rodando, mostrando a evidência.
2. Descubra **por que** `/api/saude` responderia `"db":"falha"`, mostrando a evidência.
3. Descubra **por que** a porta 8090 do host não responderia mesmo com tudo rodando.
4. Deixe o Mural funcionando de novo, **sem** recriar `estudo-mural-api` (acrescente o que falta).
5. Registre para cada defeito: sintoma, comando que provou a causa, correção.

### Checklist de verificação

- [ ] Evidência 1: log da interface com a falha de resolução do destino do proxy.
- [ ] Evidência 2: lista de redes de `estudo-mural-api` sem `estudo-mural-back`.
- [ ] Evidência 3: `podman port estudo-mural-ui` com a porta do contêiner errada.
- [ ] `estudo-mural-api` não foi recriado (mesmo ID de antes da correção).
- [ ] `curl http://localhost:8090/api/saude` → `"db":"ok"`.

<details>
<summary>Solução de referência (abra só depois de tentar)</summary>

```bash
podman ps -a --filter name=estudo-mural- --format '{{.Names}} {{.Status}}'
# estudo-mural-ui Exited (1) ...

podman logs estudo-mural-ui
# nginx: [emerg] host not found in upstream "estudo-mural-api" in /etc/nginx/nginx.conf:...
# Defeito 1: a interface foi criada ANTES da API; o nginx resolve o destino ao iniciar.

podman inspect estudo-mural-api --format '{{.NetworkSettings.Networks}}'
# só estudo-mural-front → Defeito 2: a API não está na rede do banco.
podman network connect estudo-mural-back estudo-mural-api
podman exec estudo-mural-api node -e "require('dns').lookup('estudo-mural-db', (e, a) => console.log(e ? 'falha' : a))"

podman port estudo-mural-ui
# 80/tcp -> 0.0.0.0:8090 → Defeito 3: o nginx escuta em 8080, não em 80.

podman rm -f estudo-mural-ui
podman run -d --name estudo-mural-ui --net estudo-mural-front -p 8090:8080 estudo-mural-ui:v1
curl -s http://localhost:8090/api/saude; echo
# {"api":"ok","db":"ok",...}
```

| Defeito | Sintoma | Prova | Correção |
|---------|---------|-------|----------|
| Ordem de criação | `estudo-mural-ui` em `Exited (1)` | `podman logs estudo-mural-ui` | Criar a API antes; reiniciar a interface |
| Rede faltando | `"db":"falha"` (HTTP 503) | `inspect ... .NetworkSettings.Networks` | `podman network connect estudo-mural-back estudo-mural-api` |
| Porta errada | `curl` falha na 8090 | `podman port estudo-mural-ui` | Recriar com `-p 8090:8080` |

Observação: o `podman rm -f` da API leva ~10 s — o Node.js como PID 1 não trata
`SIGTERM` e é encerrado com `SIGKILL` (comportamento visto no capítulo 2).

</details>

---

## Limpeza

```bash
podman rm -f estudo-mural-ui estudo-mural-api estudo-mural-db
podman volume rm estudo-mural-dados
podman network rm estudo-mural-back estudo-mural-front
podman rmi estudo-mural-api:v1 estudo-mural-ui:v1
rm -rf ~/estudo-cap9
```

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3; `docker.io/library/node:22-alpine` (dois estágios), `nginx:alpine` e `postgres:16-alpine` (variáveis `POSTGRES_*`, dados em `/var/lib/postgresql/data`) | ✅ Simulado A: redes com DNS `true`; `/api/saude` com `"db":"ok"` pela porta publicada; interface sem resolver o banco; linha preservada após recriar o banco com o mesmo volume; a imagem final da API contém só `server.js` e `versao.json`. ✅ Simulado B: interface em `Exited (1)` com *host not found in upstream*; API só em `estudo-mural-front` com HTTP 503 e `"db":"falha"`; `network connect` corrigiu para 200 e o `dns.lookup` do Node passou a resolver `estudo-mural-db`; `-p 8090:80` com `curl` rc 7 |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: as imagens do curso (`ubi9/nodejs-22:1` como build com `USER root`,
`ubi10/nodejs-22-minimal:10.0`, `ubi8/nginx-118:1` com este `nginx.conf` sem raiz); o
`psql` local dentro da imagem `rhel9/postgresql-13:1` sem senha; o código de saída do
`curl` no modo sem raiz (pode ser 56).

---

## Questões integradas (sem cronômetro)

1. Um colega publica a porta do banco "para a API conseguir acessar". Explique por que é desnecessário e o risco.
2. Converta mentalmente o Simulado A num `compose.yaml`: quantos serviços, redes e volumes? O que garante que a interface suba depois da API — e o que **não** garante?
3. Que três objetos do OpenShift substituiriam as redes e a porta publicada do Simulado A?
4. A imagem `estudo-mural-api:v1` ficou grande. Que duas verificações você faz no Containerfile?
5. Você precisa enviar `estudo-mural-api:v1` para um registro. Quais comandos, na ordem?

<details>
<summary>Respostas comentadas</summary>

1. Contêineres na mesma rede se comunicam sem mapeamento; `-p` expõe o banco no host e amplia a superfície de ataque.
2. Três serviços, duas redes, um volume. `depends_on` garante a ordem de início, mas não que a API esteja pronta — a interface pode precisar ser reiniciada.
3. Services (nome estável para banco e API), Route (acesso externo à interface) e Deployments para os pods; o isolamento entre camadas viria de outras políticas, fora do escopo do DO188.
4. Se o estágio final copia só os artefatos (`COPY --from`), e se a imagem de execução é a enxuta (`-minimal`).
5. `podman login REGISTRO`, `podman tag estudo-mural-api:v1 REGISTRO/ORG/estudo-mural-api:v1`, `podman push REGISTRO/ORG/estudo-mural-api:v1`.

</details>

## Autoavaliação final

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Redes, DNS e contêiner em duas redes (cap. 2) | [ ] | [ ] |
| Registros e imagens (cap. 3) | [ ] | [ ] |
| Containerfile em vários estágios (cap. 4) | [ ] | [ ] |
| Banco com volume (cap. 5) | [ ] | [ ] |
| Diagnóstico (cap. 6) | [ ] | [ ] |
| Compose (cap. 7) | [ ] | [ ] |
| OpenShift (cap. 8) | [ ] | [ ] |
| Concluí o Simulado A em até 25 min | [ ] | [ ] |
| Concluí o Simulado B em até 15 min | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
