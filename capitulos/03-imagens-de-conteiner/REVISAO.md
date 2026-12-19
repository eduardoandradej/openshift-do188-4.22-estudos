# Revisão — Capítulo 3

Questões **autorais** que integram as seções 3.1 e 3.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. Decomponha `registry.lab.example.com:8443/developer/python:3.12-ubi9` em registro, organização, repositório e tag.
2. Por que nomes totalmente qualificados são recomendados? Qual arquivo decide o destino de um nome curto, e qual tem prioridade?
3. O `auth.json` guarda a senha criptografada? Como remover todas as credenciais?
4. O que `skopeo inspect` faz que `podman image inspect` não faz?
5. Duas tags com o mesmo `IMAGE ID`: quantas cópias existem no disco?
6. Por que `latest` é uma escolha ruim para implantação?

## Parte 2 — Comandos

7. Marque `localhost/estudo-app:latest` como `quay.io/estudo/app:2.0.1` e envie.
8. Mostre o `Entrypoint`, o `Cmd` e o `User` de uma imagem num único comando.
9. Copie uma imagem de um registro para um diretório local sem passar pelo armazenamento do Podman.
10. Remova todas as imagens não usadas por contêineres, sem pergunta interativa.

## Parte 3 — Diagnóstico

11. `podman rmi app:1.0` responde `Untagged`, mas `podman images` ainda mostra o ID. Como você confirma o motivo?
12. `podman rmi app:2.0` falha com `image is in use by a container`, mas `podman ps` está vazio. Explique.
13. `podman images` não mostra uma imagem que `sudo podman images` mostra. Por quê?
14. Uma imagem restaurada com `import` não sobe com `podman run IMG`. Qual a causa e as duas soluções?
15. `podman push` é recusado. Em que ordem você confere as causas?

---

<details>
<summary>Respostas comentadas</summary>

1. Registro `registry.lab.example.com:8443`, organização `developer`, repositório `python`, tag `3.12-ubi9`.
2. Evitam pegar imagem de origem inesperada. `registries.conf`: `~/.config/containers/` tem prioridade sobre `/etc/containers/`.
3. Não: base64. `podman logout --all`.
4. Consulta a imagem **no registro**, sem baixar, inclusive as tags disponíveis.
5. Uma.
6. É móvel: muda sem aviso e pode trazer alterações incompatíveis.
7. `podman image tag localhost/estudo-app:latest quay.io/estudo/app:2.0.1` e `podman push quay.io/estudo/app:2.0.1` (após `podman login quay.io`).
8. `podman image inspect IMG --format '{{.Config.Entrypoint}} {{.Config.Cmd}} {{.Config.User}}'`
9. `skopeo copy docker://REG/ORG/IMG:TAG dir:/caminho`
10. `podman image prune -af`
11. `podman images --format '{{.ID}} {{.Repository}}:{{.Tag}}' | grep ID` mostra as outras referências.
12. Um contêiner **parado** usa a imagem: `podman ps -a --filter ancestor=ID`.
13. Armazenamentos separados: usuário em `~/.local/share/containers`, root em `/var/lib/containers`.
14. `import` não traz `Cmd`/`Entrypoint`. Passe o comando no `run` ou use `save`/`load`.
15. Registro no nome da referência → login nesse registro → permissão de escrita no namespace.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Referências, tags e digest | [ ] | [ ] |
| `registries.conf` e login | [ ] | [ ] |
| Skopeo | [ ] | [ ] |
| tag/push/rmi/prune | [ ] | [ ] |
| `save`/`load` × `export`/`import` | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
