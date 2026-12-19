# Revisão — Capítulo 2

Questões **autorais** que integram as seções 2.1 a 2.9. Responda por escrito antes de
abrir as respostas. Elas não reproduzem o teste oficial nem perguntas de exame.

## Parte 1 — Conceitos

1. O que significa dizer que o Podman não tem daemon, e que consequência isso tem para contêineres sem raiz?
2. Por que um contêiner criado com `podman run <img> ls /` aparece em `ps -a` e não em `ps`?
3. Explique a diferença entre a rede padrão `podman` e uma rede criada com `podman network create`.
4. O que é o modo `pasta`, quando ele é usado e qual sua principal limitação?
5. Qual a diferença entre publicar uma porta e colocar dois contêineres na mesma rede?
6. Qual a diferença de sinais entre `stop` e `kill`?

## Parte 2 — Comandos

7. Escreva o comando que cria o contêiner `estudo-api` em segundo plano, na rede `estudo-net`, com a variável `MODO=prod`, publicando a porta 3000 do contêiner na 8300 do host apenas no loopback, a partir de `<IMG>`.
8. Como listar todas as redes de um contêiner com seus IPs em um único comando?
9. Como copiar `/etc/app.conf` do contêiner `estudo-api` para o diretório atual, e de volta?
10. Como parar um contêiner dando 30 s de cortesia?
11. Quais três comandos você roda depois de criar `~/.config/containers/systemd/estudo.container` para ter o serviço ativo mesmo após o logout?

## Parte 3 — Diagnóstico

12. `curl -s http://estudo-db:5432` a partir de `estudo-api` termina com código 6. Que duas causas você investiga e com quais comandos?
13. `podman network connect estudo-net estudo-x` falha com `"pasta" is not supported`. O que aconteceu e o que fazer?
14. `curl http://localhost:8300` dá "Connection reset by peer", mas o contêiner está `Up`. Qual a primeira hipótese e o teste?
15. `podman run --name estudo-api ...` falha dizendo que o nome está em uso, mas `podman ps` está vazio. Explique.

---

<details>
<summary>Respostas comentadas</summary>

1. Não há processo central intermediando os pedidos; cada comando age direto. Isso permite que um usuário comum rode contêineres sem privilégio elevado.
2. O processo principal (`ls`) terminou; o contêiner ficou em `Exited`, sem `--rm`.
3. A `podman` tem DNS desabilitado (só IP); a criada tem DNS e resolve o nome dos contêineres.
4. É o modo de rede sem raiz padrão do Podman 5 quando não se passa `--net`. Não pode ser ligado a uma rede bridge depois (`network connect` falha).
5. Porta publicada: o **host** alcança o contêiner. Mesma rede: os **contêineres** se alcançam entre si.
6. `stop`: SIGTERM e, após a cortesia (10 s padrão), SIGKILL. `kill`: SIGKILL direto (ou o sinal pedido).
7. `podman run -d --name estudo-api --net estudo-net -e MODO=prod -p 127.0.0.1:8300:3000 <IMG>`
8. `podman inspect estudo-api --format '{{range $n,$r := .NetworkSettings.Networks}}{{$n}}={{$r.IPAddress}} {{end}}'`
9. `podman cp estudo-api:/etc/app.conf .` e `podman cp app.conf estudo-api:/etc/app.conf`.
10. `podman stop --time 30 estudo-api`.
11. `systemctl --user daemon-reload`, `systemctl --user start estudo.service`, `loginctl enable-linger`.
12. Os dois não estão numa rede em comum, ou a rede comum não tem DNS. `podman inspect` (lista de redes de cada um) e `podman network inspect REDE --format '{{.DNSEnabled}}'`.
13. `estudo-x` foi criado sem `--net` e está em `pasta`. Recriá-lo com `--net estudo-net`.
14. `localhost` resolveu para IPv6. Testar `curl -4 http://localhost:8300` ou `curl http://127.0.0.1:8300`.
15. Um contêiner parado com esse nome existe (veja `podman ps -a`). Remova-o ou use outro nome.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| `podman run` e suas opções | [ ] | [ ] |
| Redes, DNS e `pasta` | [ ] | [ ] |
| Portas e diagnóstico com `curl` | [ ] | [ ] |
| `exec` e `cp` | [ ] | [ ] |
| Estados, sinais e Quadlets | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
