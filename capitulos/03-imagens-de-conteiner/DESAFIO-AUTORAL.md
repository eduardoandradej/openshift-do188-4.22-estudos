# Desafio autoral — Capítulo 3: o backup que perde o manual

| Campo | Valor |
|-------|-------|
| Quando | Depois de `lab finish images-lab` |
| Onde | `workstation`, usuário `student` |
| Recursos | Referências `localhost/estudo-web:*`, contêineres `estudo-*`, arquivos `~/estudo-*`. **Nada é enviado ao registro do curso** |
| O que muda em relação ao lab | Em vez de compilar e enviar, você investiga uma imagem existente, cria tags locais e compara os dois caminhos de backup |
| Lições relacionadas | [3.1](3.1-registros-de-imagens.md), [3.3](3.3-gerenciamento-de-imagens.md) |

## Preparação

```bash
BASE=registry.lab.example.com:8443/ubi9/httpd-24
```

## Enunciado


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

## Critérios de aceite

- [ ] Os dois digests do passo 1 são iguais, e você explica por quê.
- [ ] As duas tags `estudo-web` mostram o mesmo `IMAGE ID` de `$BASE`.
- [ ] 6a e 6b terminam em `Untagged`, sem erro, e você explica por que o contêiner em execução não impediu a remoção da tag.
- [ ] Depois do `load`, a página servida é a padrão do Apache, não a sua.
- [ ] A imagem importada tem `Cmd` e `Entrypoint` vazios, `podman run` sem comando falha com código 125, e a sua página está no sistema de arquivos dela.
- [ ] `podman ps -a --filter name=estudo-` e `podman images --filter reference=estudo-web` terminam vazios; `$BASE` continua presente.
- [ ] Você resume, em duas frases suas, o que `save` guarda que `export` não guarda, e o contrário.

<details>
<summary>Pista 1</summary>

`skopeo inspect` aceita `--format` com template Go, como o Podman. O campo do digest é `.Digest` nos dois. Se o `skopeo` reclamar de certificado nesse registro, acrescente `--tls-verify=false`, como o exercício 3.2 (PDF p. 78–79) faz para o mesmo registro.

</details>

<details>
<summary>Pista 2</summary>

Vários campos no mesmo template: `'{{.Config.Entrypoint}} {{.Config.Cmd}} {{.Config.ExposedPorts}} {{.Config.User}}'`. A raiz de documentos do `httpd-24` é `/var/www/html/` ([lição 2.7](../02-nocoes-basicas-do-podman/2.7-acesso-aos-conteineres.md)).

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

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3 + Skopeo; `docker.io/library/busybox` no lugar de `httpd-24` | ✅ digest igual entre `skopeo inspect` e `podman image inspect`; tags com o mesmo ID; `Untagged` enquanto havia outra referência; recusa por imagem em uso na última referência e remoção com `-f`; `load` restaurando nome e ID sem as alterações do contêiner; `import` com `Cmd`/`Entrypoint` vazios, `run` sem comando com código 125 e arquivo do contêiner presente |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Não verificado: a imagem `httpd-24` (página padrão, `/var/www/html`) e o
comportamento do `skopeo` com o certificado de `registry.lab.example.com:8443`.

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
