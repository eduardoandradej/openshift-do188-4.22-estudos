# 00 – Ambiente de laboratório e ciclo das atividades

Fonte: `00_introducao_e_ambiente.pdf`, Introdução, pp. 7–11.

- "Red Hat OpenShift Development I", p. 7: objetivos, público e pré-requisitos.
- "Orientação para o ambiente de sala de aula", pp. 8–10: máquinas, redes, acesso ao OpenShift e solução de problemas.
- "Realização de exercícios de laboratório", pp. 10–11: tipos de atividade e comando `lab`.

## Objetivo

Ao final, você consegue, sem consultar este texto:

- dizer em qual máquina cada comando do curso roda e o papel das demais;
- preparar, avaliar e limpar uma atividade com `lab`, na ordem certa;
- reconhecer quando uma falha vem do cluster ainda não pronto, e não do seu comando.

## Conceitos

### Quem é quem no laboratório

O diagrama da p. 8 mostra três redes. Não é preciso decorar endereços; é preciso saber o papel de cada máquina:

| Máquina | Papel | Você usa diretamente? |
| --- | --- | --- |
| `workstation` | Onde você abre o terminal e roda `podman`, `oc` e `lab` | Sim, sempre |
| `bastion` | Roteia a rede dos alunos para a sala de aula. Precisa estar ligada | Não |
| `classroom` | Serve os materiais do curso | Não |
| `utility` | Roteia entre a rede dos alunos e a do cluster; DHCP e NFS do cluster | Não |
| `master01` | Plano de controle e nó de computação do OpenShift (cluster de nó único) | Não, só via API |
| `registry` | Registro de imagens do cluster | Indiretamente, nas atividades de OpenShift |

Nas atividades de Podman (a partir do capítulo 2), as imagens vêm de `registry.lab.example.com:8443` (por exemplo, exercício 2.2, p. 31).

Consequência prática: se `bastion` ou `utility` estiverem desligadas, os sintomas aparecem na `workstation` ou no cluster, mesmo que seu comando esteja correto (p. 9).

O cluster é acessado pela console web e pela API listadas na tabela 2 (p. 9). Os usuários do OpenShift e do sistema estão no livro, pp. 8–9.

### Tipos de atividade (p. 10)

| Tipo | Como usar neste repositório |
| --- | --- |
| Exercício orientado | Primeira exposição. Siga o passo a passo e observe as saídas |
| Teste | Verificação de conceitos, sem prática no terminal |
| Laboratório de fim de capítulo | Tentativa com consulta reduzida. Tem avaliação |
| Laboratório de revisão abrangente | Capítulo 9. Só a orientação geral, sem passos |

### O comando `lab`

Sintaxe: `lab <ação> <atividade>`, executado na `workstation` como o usuário padrão.

- `start` verifica pré-requisitos e cria os recursos da atividade. Uma atividade pode ser feita a qualquer momento, sem as anteriores.
- `grade` avalia o resultado, quando a atividade oferece avaliação (laboratórios).
- `finish` remove o que a atividade criou. A atividade pode ser repetida quantas vezes quiser.

Ordem segura:

```text
lab start X  ->  fazer a atividade  ->  lab grade X (se houver)  ->  lab finish X
```

Rodar `finish` antes de `grade` apaga exatamente o que seria avaliado.

O `lab` tem preenchimento com Tab: digite `lab start ` e pressione Tab duas vezes para listar as atividades (p. 11).

## Armadilha típica: cluster ainda iniciando

O OpenShift do laboratório pode levar até cerca de 20 minutos para ficar disponível depois que o ambiente liga (p. 10). Sintomas:

- `lab start` de uma atividade de OpenShift falha na etapa que verifica a URL da API;
- `oc login` retorna `error: EOF`.

Como confirmar a causa antes de mexer em qualquer coisa:

1. O erro aparece em uma etapa de verificação do próprio `lab start`, antes de você ter feito algo.
2. Repetir o mesmo comando alguns minutos depois muda o resultado.
3. Atividades só de Podman (capítulos 2 a 7) funcionam normalmente nesse intervalo.

Se as três condições valem, espere e tente de novo. Não rode `lab finish` nem recrie recursos por causa disso.

## Prática orientada

Não há exercício oficial nesta parte do livro. Faça este reconhecimento na `workstation` no primeiro acesso:

1. Abra um terminal e confirme a máquina e o usuário com `hostname` e `whoami`.
2. Digite `lab start ` e pressione Tab duas vezes. Anote nas suas notas privadas os identificadores que pertencem ao capítulo 2. Não inicie nenhum ainda.
3. Confirme a versão do Podman com `podman --version`. A edição de referência usa Podman 5.
4. Confirme que o cliente do OpenShift está instalado com `oc version --client`.

O que observar: a lista do passo 2 mostra o padrão de nomes das atividades, útil para conferir o identificador indicado em cada exercício.

## Reproduza de memória

Sem olhar o texto, escreva em um papel:

1. A sequência de comandos `lab` para um laboratório com avaliação, na ordem correta.
2. Em qual máquina você digita esses comandos.
3. O que você faria se `oc login` retornasse `error: EOF` logo depois de ligar o ambiente.

Depois confira com as seções acima.

<details>
<summary>Resolução comentada</summary>

1. `lab start <atividade>`, a atividade, `lab grade <atividade>`, `lab finish <atividade>`. `grade` vem antes de `finish` porque `finish` remove os recursos.
2. Na `workstation`, como o usuário padrão do curso.
3. Tratar como cluster ainda iniciando: aguardar alguns minutos e repetir, sem limpar nem recriar nada. Se persistir muito além de 20 minutos, verificar se o ambiente inteiro está ligado no portal do curso.

</details>

## Perguntas de recuperação

1. Por que um problema na máquina `utility` pode parecer um problema do OpenShift?
2. Qual a diferença de uso entre um exercício orientado e um laboratório de fim de capítulo?
3. O que acontece com os recursos de uma atividade depois de `lab finish`?

## Critérios de domínio

- [ ] Você executa o ciclo `start`/`grade`/`finish` de uma atividade sem consultar o texto.
- [ ] Você lista as atividades disponíveis com Tab e encontra o identificador de um exercício.
- [ ] Você explica, diante de `error: EOF` no `oc login`, por que esperar é a primeira ação.

Se travar: releia "O comando `lab`" e a p. 10 do livro.

## Registro de execução

Nada deste capítulo foi executado no laboratório oficial pelo autor do material. Os passos dependem do ambiente do curso.
