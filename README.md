# Estudos DO188 – Podman e OpenShift 4.22

Material complementar de estudo, de caráter não oficial, para acompanhar o curso **DO188, Red Hat OpenShift Development I: Introduction to Containers with Podman**. Não substitui o livro do aluno, as videoaulas nem o laboratório oficial da Red Hat Training. Não contém textos de questões, soluções oficiais nem credenciais do laboratório.

## Edição de referência

| Item | Valor |
| --- | --- |
| Curso | DO188, Red Hat OpenShift Container Platform 4.22 |
| Livro do aluno | Edição 3 (identificador no rodapé: DO188-RHOCP4.22-pt-3) |
| Base técnica | RHEL 10, Podman 5, Red Hat OpenShift 4.22 |
| Idioma do livro usado como referência | Português |

As páginas citadas nos capítulos são as do PDF original do livro do aluno (numeração "Page N | 278").

## Fluxo de estudo

Cada capítulo segue a mesma sequência:

1. **Entenda o problema e o mecanismo.** Leia a seção indicada do livro e a explicação do capítulo neste repositório.
2. **Pratique com orientação.** Faça os exercícios orientados oficiais olhando o roteiro. Observe o que o roteiro pede para conferir no terminal.
3. **Reproduza de memória e aplique em outra situação.** Faça o laboratório oficial com consulta reduzida. Depois resolva o desafio autoral: preveja o resultado, execute, compare e explique a saída.
4. **Confira e avance.** Responda às perguntas de recuperação e confira os critérios de domínio. Registre o resultado em [PROGRESSO.md](PROGRESSO.md).

Use as videoaulas do curso para rever um tópico específico quando uma pergunta de recuperação ou um critério não fechar.

## Acesso ao laboratório oficial

- Toda a prática é feita nas máquinas e no cluster fornecidos pelo curso. A máquina de trabalho é a `workstation`, com o usuário padrão do curso. Usuários e senhas estão no livro (Introdução, "Orientação para o ambiente de sala de aula", pp. 8–9) e não são repetidos aqui.
- Cada atividade prática tem um identificador. O ciclo é:

  ```bash
  lab start <atividade>
  ```

  ```bash
  lab grade <atividade>
  ```

  ```bash
  lab finish <atividade>
  ```

  `lab grade` só existe nas atividades que oferecem avaliação. Rode-o antes de `lab finish`, porque `finish` remove os recursos avaliados.
- Desafios autorais deste repositório usam nomes próprios (prefixo `estudo-`) e são feitos depois de `lab grade`, ou fora de uma atividade em andamento, para não alterar o estado avaliado.
- Detalhes do ambiente: [capítulo 00](capitulos/00-ambiente-de-laboratorio/README.md).

## Índice na ordem do curso

| Cap. | Tema | PDF de origem | Páginas | Atividades oficiais | Situação |
| --- | --- | --- | ---: | --- | --- |
| 00 | [Ambiente de laboratório](capitulos/00-ambiente-de-laboratorio/README.md) | `00_introducao_e_ambiente.pdf` | 1–11 | Orientação da sala de aula e execução de laboratórios, pp. 8–11 | Disponível |
| 01 | [Introdução aos contêineres](capitulos/01-introducao-aos-conteineres/README.md) | `01_introducao_aos_conteineres.pdf` | 12–24 | Testes 1.2 (p. 17) e 1.4 (p. 22) | Disponível |
| 02 | [Noções básicas do Podman](capitulos/02-nocoes-basicas-do-podman/README.md) | `02_nocoes_basicas_do_podman.pdf` | 25–69 | Exercícios 2.2 `basics-creating`, 2.6 `basics-exposing`, 2.8 `basics-accessing`, 2.10 `basics-lifecycle`; laboratório 2.11 `basics-podman` (com `lab grade`) | Disponível |
| 03 | [Imagens de contêiner](capitulos/03-imagens-de-conteiner/README.md) | `03_imagens_de_conteiner.pdf` | 70–95 | Exercícios 3.2 `images-basics`, 3.4 `images-managing`; laboratório 3.5 `images-lab` (avaliação contínua e `lab grade`) | Disponível |
| 04 | Imagens personalizadas | `04_imagens_personalizadas.pdf` | 96–139 | Exercícios 4.2, 4.4, 4.6; laboratório 4.7 | Falta o PDF |
| 05 | Persistência de dados | `05_persistencia_de_dados.pdf` | 140–168 | Exercícios 5.2, 5.4; laboratório 5.5 | Falta o PDF |
| 06 | Solução de problemas | `06_solucao_de_problemas.pdf` | 169–198 | Exercícios 6.2, 6.4; laboratório 6.5 | Falta o PDF |
| 07 | Aplicativos com Compose | `07_aplicativos_com_compose.pdf` | 199–231 | Teste 7.2, exercício 7.4, laboratório 7.5 | Falta o PDF |
| 08 | Orquestração com OpenShift e Kubernetes | `08_orquestracao_openshift_kubernetes.pdf` | 232–265 | Exercícios 8.2, 8.4; laboratório 8.5 | Falta o PDF |
| 09 | Revisão abrangente | `09_revisao_abrangente.pdf` | 266–278 | Revisão 9.2, laboratório 9.3 | Falta o PDF |

Os capítulos marcados "Falta o PDF" serão escritos quando o PDF correspondente estiver em `referencias-privadas/`. Os títulos das seções vêm do índice do livro (pp. 3–4); identificadores de `lab` e detalhes das atividades só são registrados depois de conferidos no capítulo.

## Organização do repositório

```text
.
├── README.md                  fluxo, índice e acesso ao laboratório
├── PROGRESSO.md               registro por capítulo
├── capitulos/NN-tema/README.md
└── referencias-privadas/      PDFs e anotações do curso (ignorado pelo Git)
```

Guarde os PDFs do curso em `referencias-privadas/`. O `.gitignore` impede que essa pasta e qualquer `*.pdf` sejam versionados.

## Convenções

- Comandos e termos técnicos aparecem na forma original (`podman run`, `pod`, `Containerfile`).
- "Saída esperada" indica o formato do resultado, não uma cópia de execução no laboratório, salvo quando dito explicitamente.
- Cada capítulo informa o que foi realmente executado e onde.
