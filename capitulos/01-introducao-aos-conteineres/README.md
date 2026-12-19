# 01 – Introdução e visão geral dos contêineres

Fonte: `01_introducao_aos_conteineres.pdf`, capítulo 1, pp. 12–24.

| Seção | Páginas | Tipo |
| --- | ---: | --- |
| 1.1 Introdução aos contêineres | 13–16 | Leitura |
| 1.2 Teste: Introdução aos contêineres | 17–18 | Teste oficial |
| 1.3 Introdução ao Kubernetes e ao OpenShift | 19–21 | Leitura |
| 1.4 Teste: Introdução ao Kubernetes e ao OpenShift | 22–23 | Teste oficial |
| 1.5 Sumário | 24 | Leitura |

Este capítulo do livro não tem atividade com `lab start`: os dois testes são de conceito. A parte prática abaixo é autoral e usa apenas o Podman da `workstation`.

## Objetivo

Ao final, você consegue:

- distinguir imagem, contêiner (instância) e orquestração diante de uma situação concreta;
- explicar por que um contêiner não é uma máquina virtual pequena;
- **demonstrar no terminal** que duas instâncias da mesma imagem não compartilham a camada gravável e que essa camada some quando o contêiner é removido.

## Conceitos

### Contêiner é um processo isolado, não um sistema inteiro

Um contêiner é um processo do host com as dependências de execução do aplicativo empacotadas junto (p. 13). O kernel é o do host. O isolamento vem de dois recursos do kernel Linux:

- **namespaces**: o que o processo enxerga (árvore de processos, rede, pontos de montagem, nome do host). Dentro do contêiner, o processo principal se vê como PID 1.
- **cgroups**: quanto o processo pode consumir (CPU, memória).

Consequência verificável: `uname -r` dentro e fora do contêiner mostra o mesmo kernel, e o processo do contêiner aparece no `ps` do host com outro PID.

### Camadas: imutáveis embaixo, gravável em cima

A imagem é formada por camadas somente leitura. Ao criar o contêiner, o engine monta essas camadas em um sistema de arquivos de união e acrescenta **uma camada gravável exclusiva daquele contêiner** (p. 13). Toda alteração em tempo de execução vai para essa camada. Ela existe enquanto o contêiner existir:

| Ação | Camada gravável |
| --- | --- |
| `podman stop` e depois `podman start` no mesmo contêiner | Preservada |
| `podman rm` e depois `podman run` com a mesma imagem | Novo contêiner, camada nova e vazia |
| Segundo `podman run` da mesma imagem | Cada contêiner tem a sua |

Por isso se diz que contêineres são **efêmeros**. Guardar dados de forma persistente é assunto do capítulo 5 (volumes).

### Imagem versus instância

- **Imagem**: artefato imutável com o aplicativo e suas bibliotecas. Especificação OCI `image-spec`.
- **Instância de contêiner**: a imagem em execução, com rede, armazenamento e demais recursos de execução. Especificação OCI `runtime-spec`.

A analogia do livro (p. 14): imagem está para classe assim como instância está para objeto. Uma imagem gera muitas instâncias, em um ou vários hosts.

A Open Container Initiative (OCI) define esses padrões. Uma imagem OCI roda em qualquer engine compatível com OCI; o Podman é um desses engines.

### Contêiner versus máquina virtual

| Critério | Máquina virtual | Contêiner |
| --- | --- | --- |
| Quem fornece a execução | Hipervisor (KVM, Xen, VMware, Hyper-V) | Engine de contêiner (Podman) |
| O que é virtualizado | Máquina inteira, com kernel próprio | Só o necessário ao processo; kernel do host |
| Tamanho típico | Gigabytes | Megabytes |
| Portabilidade | Em geral, o mesmo hipervisor | Qualquer engine compatível com OCI |

Escolha uma VM quando o aplicativo precisa de outro kernel, de um sistema que não seja Linux ou de hardware dedicado (p. 14). Em grande escala é comum combinar: contêineres rodando dentro de VMs (p. 15).

### Por que isso importa para quem desenvolve (pp. 15–16)

- **Teste e implantação**: o mesmo artefato vai do notebook ao cluster com pouca ou nenhuma mudança; combina com pipelines de CI/CD.
- **Estabilidade**: as versões de bibliotecas e do runtime (por exemplo, Python) vão dentro da imagem, então não variam entre ambientes.
- **Vários contêineres**: um aplicativo pode ser dividido (API web e banco em contêineres separados) e ter réplicas para alta disponibilidade. Pods do Podman e a especificação `compose-spec` organizam esse conjunto (capítulos 7 e 8).

### Orquestração: Kubernetes e OpenShift

Um engine como o Podman cuida de contêineres **em um host**. Um orquestrador cuida de muitos contêineres **em vários hosts, chamados nós** (p. 24).

No Kubernetes, a menor unidade gerenciável é o **pod**: um ou mais contêineres com armazenamento e um endereço IP (p. 19). Recursos do Kubernetes (pp. 19–20):

| Recurso | Pergunta que ele responde |
| --- | --- |
| Descoberta de serviço e balanceamento | Como alcançar um conjunto de pods que muda de lugar e de IP? (nome DNS único) |
| Dimensionamento horizontal | Como ter mais ou menos réplicas, manual ou automaticamente? |
| Autorrecuperação | O que fazer quando a verificação de integridade falha? (reiniciar e reagendar) |
| Distribuição automatizada | Como atualizar aos poucos e voltar à versão anterior se der errado? |
| Configurações e segredos | Como mudar configuração sem recriar a imagem? |
| Operators | Como embutir o conhecimento de operação do aplicativo no cluster? |

O **Red Hat OpenShift Container Platform (RHOCP)** é construído sobre o Kubernetes e acrescenta (p. 20):

- fluxo do desenvolvedor: registro de imagens integrado, pipelines de CI/CD e Source-to-Image (S2I);
- rotas, para expor serviços fora do cluster;
- métricas e registros agregados;
- interface unificada (console web e CLI).

Ciclo de vida de um pod no RHOCP (pp. 20–21): o pod é definido com seus contêineres, atribuído a um nó íntegro, executa até os contêineres saírem e então é removido do nó. Conforme a política e o código de saída, o pod pode ser mantido por um tempo para que você leia os logs.

## Exemplos para distinguir os três conceitos

Para cada situação, a decisão é identificar **qual objeto** resolve ou explica o caso.

1. **Estado**: você publicou uma versão do aplicativo com Python 3.12 e quer que homologação e produção usem exatamente o mesmo runtime.
   **Decisão**: o que garante isso é a **imagem**, porque ela é imutável e carrega o runtime.
   **Efeito**: os dois ambientes criam instâncias da mesma imagem; não há instalação divergente.

2. **Estado**: dois colegas rodam a mesma imagem. Um deles altera um arquivo de configuração dentro do contêiner.
   **Decisão**: a mudança afeta a **instância** dele, não a imagem nem o contêiner do colega.
   **Efeito**: o colega não vê a alteração, e ela some se o contêiner for removido.

3. **Estado**: o aplicativo precisa de três réplicas distribuídas em nós diferentes, com substituição automática se uma cair.
   **Decisão**: isso é papel da **orquestração** (Kubernetes/OpenShift), não do engine em um único host.
   **Efeito**: o orquestrador agenda pods em nós íntegros e recria os que falham.

4. **Estado**: um aplicativo legado só roda em Windows Server.
   **Decisão**: contêiner Linux não serve, porque compartilha o kernel do host. Use uma **VM**.

## Atividades oficiais

| Atividade | Páginas | Preparação | Como usar |
| --- | ---: | --- | --- |
| 1.2 Teste: Introdução aos contêineres | 17 (solução na 18) | Nenhuma; sem `lab` | Faça depois de ler 1.1 e os exemplos acima. Responda antes de abrir a página da solução |
| 1.4 Teste: Introdução ao Kubernetes e ao OpenShift | 22 (solução na 23) | Nenhuma; sem `lab` | Faça depois de ler 1.3. Para cada alternativa errada, diga por que está errada |

O que observar nos testes: várias alternativas misturam recursos do Kubernetes com os que o OpenShift **acrescenta**. Antes de responder, classifique cada alternativa usando as duas tabelas da seção "Orquestração".

## Armadilha típica: "parei o contêiner e perdi meus dados"

Confusão comum: achar que `podman stop` apaga o que foi gravado no contêiner, ou, ao contrário, achar que `podman run` "reabre" o contêiner anterior.

- `stop`/`start` reutilizam o **mesmo** contêiner, com a mesma camada gravável.
- `run` sempre cria um contêiner **novo**, a partir da imagem, com camada gravável vazia.

Como confirmar a causa no terminal:

```bash
podman ps -a --format '{{.ID}} {{.Names}} {{.Status}} {{.CreatedAt}}'
```

Se o ID ou a data de criação mudaram, é outro contêiner, e a camada gravável anterior não está nele. `podman diff <nome>` lista o que a camada gravável de um contêiner contém em relação à imagem (`A` adicionado, `C` alterado, `D` removido).

## Desafio autoral: duas instâncias, uma imagem

**Onde**: `workstation`, terminal do usuário padrão do curso. Não há `lab start`; nenhuma atividade avaliada é afetada. Use somente os nomes `estudo-a` e `estudo-b`.

**Pré-requisito**: uma imagem com `sh`, `cat`, `ls`, `sleep` e `uname`. O exercício 2.2 (p. 31) usa `registry.lab.example.com:8443/ubi10/ubi:10.0`, que atende. Se ela ainda não estiver no cache (`podman images`), o primeiro `podman run` faz o pull. Guarde o nome em uma variável:

```bash
IMG=registry.lab.example.com:8443/ubi10/ubi:10.0
```

**Tarefa**:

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

**Critérios de aceite** (conferíveis no terminal):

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

## Perguntas de recuperação

1. Em uma frase: qual a diferença entre imagem e instância de contêiner?
2. Por que um contêiner Linux não serve para um aplicativo que exige outro kernel?
3. Quais dois recursos do kernel isolam um contêiner, e o que cada um controla?
4. Depois de `podman rm` e `podman run` com o mesmo nome, por que o arquivo gravado antes não aparece?
5. Cite um recurso que o Kubernetes já oferece e um que o OpenShift acrescenta.
6. Qual é a menor unidade gerenciável no Kubernetes, e o que ela contém?

## Critérios de domínio

- [ ] Classifica corretamente as quatro situações da seção "Exemplos" sem reler os conceitos.
- [ ] Completa o desafio autoral sem abrir as pistas, com todas as previsões registradas.
- [ ] Acerta os testes 1.2 e 1.4 antes de consultar a solução.
- [ ] Explica a saída de `podman diff` e a diferença de PID entre host e contêiner.

Se travar:

- imagem versus instância, ou camada gravável: releia "Camadas" e "Imagem versus instância" (livro pp. 13–14) e refaça os passos 3a, 3e e 3f do desafio;
- Kubernetes versus OpenShift: releia as tabelas de "Orquestração" (livro pp. 19–20) e refaça o teste 1.4;
- VM versus contêiner: releia a tabela comparativa (livro pp. 14–15).

## Registro de execução

- Desafio autoral: comandos verificados fora do laboratório oficial, como root, com Podman 4.9.3 em Ubuntu 24.04 e a imagem `docker.io/redhat/ubi9-minimal`. Todos os resultados esperados descritos acima foram observados. **Não executado** no laboratório oficial (Podman 5, RHEL 10, sem raiz); confira lá e registre em [PROGRESSO.md](../../PROGRESSO.md).
- Testes 1.2 e 1.4: atividades de leitura, sem execução.
