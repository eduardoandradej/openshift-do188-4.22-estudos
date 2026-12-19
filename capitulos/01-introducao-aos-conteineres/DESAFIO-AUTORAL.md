# Desafio autoral — Capítulo 1: duas instâncias, uma imagem

| Campo | Valor |
|-------|-------|
| Quando | Depois dos testes 1.2 e 1.4 (não há `lab` neste capítulo) |
| Onde | `workstation`, usuário `student` |
| Recursos | Somente `estudo-a` e `estudo-b` |
| O que muda em relação ao livro | O livro só descreve a camada gravável e o isolamento; aqui você os **demonstra** no terminal |
| Lições relacionadas | [1.1](1.1-introducao-aos-conteineres.md) |

## Preparação

Use uma imagem com `sh`, `cat`, `ls`, `sleep` e `uname`. O exercício 2.2 (PDF p. 31)
usa `registry.lab.example.com:8443/ubi10/ubi:10.0`, que atende. Se ela ainda não
estiver no cache (`podman images`), o primeiro `podman run` faz o pull.

```bash
IMG=registry.lab.example.com:8443/ubi10/ubi:10.0
```

## Enunciado

1. Crie dois contêineres em segundo plano, `estudo-a` e `estudo-b`, a partir de `$IMG`, mantendo-os vivos com `sleep infinity`.
2. Grave um arquivo `/tmp/marcador.txt` dentro de `estudo-a`.
3. Antes de cada verificação abaixo, **escreva sua previsão**:
   - o arquivo existe em `estudo-b`?
   - o que `podman diff estudo-a` deve listar?
   - o kernel visto dentro de `estudo-a` é igual ao do host?
   - o processo `sleep` de `estudo-a` aparece no `ps` do host? Com qual PID, comparado ao PID dentro do contêiner?
   - depois de `stop` e `start` em `estudo-a`, o arquivo existe?
   - depois de remover `estudo-a` e criar outro com o mesmo nome e a mesma imagem, o arquivo existe?
4. Execute cada verificação e compare com a previsão.
5. Remova os dois contêineres e confirme que nada com prefixo `estudo-` sobrou.

## Critérios de aceite

- [ ] `podman ps` mostra `estudo-a` e `estudo-b` com o **mesmo** ID de imagem.
- [ ] O arquivo existe em `estudo-a` e não existe em `estudo-b`.
- [ ] `podman diff estudo-a` lista `/tmp/marcador.txt` como adicionado.
- [ ] `uname -r` dá o mesmo resultado dentro e fora do contêiner.
- [ ] Você localiza o processo do contêiner no `ps` do host.
- [ ] O arquivo sobrevive a `stop`/`start` e não sobrevive a `rm` seguido de `run`.
- [ ] `podman ps -a --filter name=estudo-` termina vazio.
- [ ] Você explica, em duas ou três frases suas, de onde o arquivo foi lido (ou por que não foi encontrado) em cada verificação.

<details>
<summary>Pista 1</summary>

Para manter um contêiner vivo sem aplicativo, dê a ele um comando que não termina: `podman run -d --name <nome> $IMG sleep infinity`. Para rodar algo dentro de um contêiner em execução, use `podman exec`.

</details>

<details>
<summary>Pista 2</summary>

Redirecionamento (`>`) precisa de um shell dentro do contêiner: `podman exec <nome> sh -c '...'`. O PID do processo principal visto pelo host sai de `podman inspect <nome> --format '{{.State.Pid}}'`.

</details>

<details>
<summary>Pista 3</summary>

`sleep` como PID 1 ignora o sinal de parada, e o Podman espera 10 segundos antes de forçar. Para não esperar, use `-t 0` em `podman stop` e `podman rm -f`.

</details>

<details>
<summary>Resolução comentada</summary>

```bash
IMG=registry.lab.example.com:8443/ubi10/ubi:10.0

# 1. Duas instâncias da mesma imagem
podman run -d --name estudo-a "$IMG" sleep infinity
podman run -d --name estudo-b "$IMG" sleep infinity
podman ps --filter name=estudo- --format '{{.Names}}  {{.ImageID}}  {{.Status}}'
# Saída esperada: duas linhas com o mesmo ImageID e status "Up".

# 2. Gravar na camada gravável de estudo-a
podman exec estudo-a sh -c 'echo marcador > /tmp/marcador.txt'

# 3a. Isolamento entre instâncias
podman exec estudo-b ls /tmp/marcador.txt
# Saída esperada: "No such file or directory". Cada contêiner tem sua camada gravável.

# 3b. O que mudou em relação à imagem
podman diff estudo-a
# Saída esperada: inclui "A /tmp/marcador.txt" (pode haver linhas "C" de diretórios).

# 3c. Mesmo kernel
uname -r
podman exec estudo-a uname -r
# Saída esperada: as duas linhas iguais. Não há kernel próprio no contêiner.

# 3d. Contêiner é processo do host
PID_HOST=$(podman inspect estudo-a --format '{{.State.Pid}}')
ps -o pid,user,args -p "$PID_HOST"
podman exec estudo-a cat /proc/1/cmdline | tr '\0' ' '; echo
# Saída esperada: o host vê o "sleep infinity" com um PID qualquer (e o seu usuário,
# em Podman sem raiz); dentro do contêiner o mesmo processo é o PID 1 (namespace de PID).

# 3e. stop/start preserva a camada gravável
podman stop -t 0 estudo-a
podman start estudo-a
podman exec estudo-a cat /tmp/marcador.txt
# Saída esperada: "marcador". É o mesmo contêiner.

# 3f. rm + run cria um contêiner novo
podman rm -f -t 0 estudo-a
podman run -d --name estudo-a "$IMG" sleep infinity
podman exec estudo-a cat /tmp/marcador.txt
# Saída esperada: "No such file or directory". Mesmo nome, contêiner novo, camada nova.

# 5. Limpeza
podman rm -f -t 0 estudo-a estudo-b
podman ps -a --filter name=estudo-
# Saída esperada: só o cabeçalho.
```

Explicação: o arquivo só existe na camada gravável do contêiner que o criou. A imagem não muda, então `estudo-b` e o novo `estudo-a` partem dela sem o arquivo. `stop` não destrói a camada; `rm` destrói. O kernel é o mesmo porque o contêiner é um processo do host isolado por namespaces, e não uma VM.

</details>

## Registro de execução

| Onde | Versão | Resultado |
|------|--------|-----------|
| Ambiente de verificação fora do laboratório oficial (root, Ubuntu 24.04) | Podman 4.9.3, imagem `docker.io/redhat/ubi9-minimal` | ✅ todos os resultados esperados observados |
| Laboratório oficial (RHEL 10, Podman 5, sem raiz) | — | ⏳ não executado; registre no [diário](../../progresso/diario-de-laboratorios.md) |

Diferença esperada no laboratório: em Podman **sem raiz**, o `ps` do host mostra o
processo com o **seu** usuário (`student`), não `root` (assunto da seção 4.5).

---
[← Prática oficial](PRATICA-OFICIAL.md) | [Índice do capítulo](README.md) | [Próximo: Revisão →](REVISAO.md)
