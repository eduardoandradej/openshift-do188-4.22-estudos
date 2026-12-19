# Revisão — Capítulo 4

Questões **autorais** que integram as seções 4.1, 4.3 e 4.5. Responda por escrito
antes de abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. Qual a diferença entre `COPY` e `ADD`, e por que `COPY` é preferido?
2. Em que momento rodam `RUN`, `CMD` e `ENTRYPOINT`?
3. Por que `EXPOSE` sozinho não torna o serviço acessível do host?
4. Qual a diferença entre `ARG` e `ENV`, e como levar um valor da build para a execução?
5. Em uma build de vários estágios, o que chega à imagem final?
6. Por que não guardar senhas em `ENV`? Que alternativa o Podman oferece e onde o dado aparece no contêiner?
7. Que duas condições definem um contêiner sem raiz?

## Parte 2 — Previsão

8. Com `ENTRYPOINT ["a"]` e `CMD ["b"]`, o que executa `podman run img c`? E `podman run --entrypoint x img`?
9. Com `CMD ["echo","oi"]` e nenhum `ENTRYPOINT`, o que executa `podman run img ls`?
10. Com `student:100000:65536`, a que UIDs do host correspondem o root e o UID 1001 do contêiner?
11. Num Containerfile com `COPY . .` antes de `RUN npm install`, você muda um arquivo de código. O que é refeito na build?

## Parte 3 — Diagnóstico

12. `--build-arg VERSAO=2.0` não tem efeito e `.Config.Env` mostra `VERSAO=`. Duas causas?
13. A build sempre reinstala dependências mesmo sem mudar a lista delas. Como confirmar e corrigir?
14. Na sua conta, uma imagem falha com `cannot setresuid`. Qual a sequência de correção?
15. `podman run img --porta 9090` ignora o argumento. O que você verifica no `inspect`?

---

<details>
<summary>Respostas comentadas</summary>

1. `ADD` também baixa URLs e extrai `tar`; `COPY` é mais previsível.
2. `RUN` na **build**; `CMD` e `ENTRYPOINT` ao **iniciar** o contêiner.
3. `EXPOSE` só documenta; a publicação é feita com `-p`.
4. `ARG` só existe na build; `ENV` na build e na execução. `ENV NOME=${NOME}` depois do `ARG`.
5. Só o último estágio, mais o que ele copiou com `COPY --from`.
6. `ENV` fica gravado na imagem (`inspect`). Use `podman secret`; aparece em `/run/secrets/NOME` (tmpfs) ou como variável com `type=env,target=VAR`.
7. O processo não é o root do host e o runtime não roda como root.
8. `a c`. `x b` (o `CMD` vira argumento do novo entrypoint).
9. `ls`: o `CMD` inteiro é substituído.
10. Root → o seu UID; 1001 → `100000 + 1001 − 1 = 101000`.
11. O `COPY . .` e todas as instruções seguintes do estágio, inclusive o `npm install`.
12. `ARG` não repetido dentro do estágio; falta `ENV VERSAO=${VERSAO}`.
13. Procure a primeira instrução sem `Using cache`. Copie primeiro só a lista de dependências, instale e depois copie o código.
14. `sudo usermod --add-subuids ... --add-subgids ... USUARIO` e `podman system migrate`.
15. `{{.Config.Entrypoint}}` e `{{.Config.Cmd}}`: um `ENTRYPOINT` em forma de texto (`/bin/sh -c ...`) ignora os argumentos.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Imagens base e instruções | [ ] | [ ] |
| `ENTRYPOINT` × `CMD` | [ ] | [ ] |
| `ARG` × `ENV` e vários estágios | [ ] | [ ] |
| Cache e camadas | [ ] | [ ] |
| Segredos | [ ] | [ ] |
| Sem raiz e mapeamento | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
