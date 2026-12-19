# Desafio autoral — Capítulo 2: duas redes, um servidor

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish basics-podman` (as imagens já estarão no cache local) |
| Onde | `workstation`, usuário `student` |
| Recursos | Somente nomes com prefixo `estudo-` |
| O que muda em relação ao lab | Porta do host diferente e presa ao loopback, duas redes em vez de uma, e um contêiner já em execução ligado a uma segunda rede |
| Lições relacionadas | [2.3](2.3-redes-de-conteineres.md), [2.5](2.5-acesso-a-servicos-de-rede.md), [2.7](2.7-acesso-aos-conteineres.md), [2.9](2.9-ciclo-de-vida-de-conteineres.md) |

## Preparação

Imagens confirmadas nos exercícios 2.6 e 2.11:

```bash
WEB=registry.lab.example.com:8443/ubi9/httpd-24
CLI=registry.lab.example.com:8443/ubi9/ubi-minimal:9.5
```

## Enunciado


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

## Critérios de aceite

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

O formato de porta com endereço tem três partes: `IP_HOST:PORTA_HOST:PORTA_CONTEINER`. A raiz de documentos do `httpd-24` é `/var/www/html/`. Para descobrir o IP da `workstation`, use `hostname -I` (no laboratório, a tabela da introdução, PDF p. 8, também informa).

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

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3; `docker.io/library/busybox` (servidor `httpd` na 8080) e `docker.io/redhat/ubi9-minimal` (cliente) | ✅ `dns_enabled` falso na rede `podman` e verdadeiro nas criadas; códigos 0, 6 e 7 como previstos; `network connect` sem recriar; dois IPs com `range`; falha do template com hífen e alternativa com `index`; página preservada após `stop`/`start` |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: comportamento sem raiz com `pasta` e as imagens `httpd-24` e
`ubi-minimal:9.5` do registro do curso.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
