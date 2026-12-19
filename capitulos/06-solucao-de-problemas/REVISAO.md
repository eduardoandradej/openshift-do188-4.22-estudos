# Revisão — Capítulo 6

Questões **autorais** que integram as seções 6.1 e 6.3. Responda por escrito antes de
abrir as respostas. Elas não reproduzem atividades oficiais nem perguntas de exame.

## Parte 1 — Conceitos

1. Qual é o primeiro comando de qualquer diagnóstico e o que você decide a partir da saída?
2. Por que um aplicativo que escuta em `127.0.0.1` dentro do contêiner não é acessível por `-p`?
3. Quais são os três problemas de rede mais comuns entre contêineres?
4. Onde o Podman grava os eventos e como você descobre a configuração atual?
5. Por que a porta de depuração exige o mesmo cuidado de endereço de escuta que o servidor?
6. Em que condição montar o código do host no contêiner dá "atualização em tempo real"?

## Parte 2 — Comandos

7. Acompanhe ao vivo os logs do contêiner `estudo-api`.
8. Mostre as portas em escuta dentro de `estudo-api`, que não tem `ss`.
9. Descubra a que redes `estudo-api` está conectado.
10. Verifique se a rede `estudo-net` tem DNS habilitado.
11. Liste os eventos de criação de contêineres dos últimos 15 minutos, sem ficar esperando novos eventos.
12. Inicie um contêiner Node.js com o depurador acessível do host na porta 9229.

## Parte 3 — Diagnóstico

13. `curl` do host falha, `podman port` mostra `8080/tcp -> 0.0.0.0:8080`, e o log diz "listening on 3000". Causa e correção?
14. Um contêiner na rede `podman` não resolve o nome do banco. Por quê?
15. `podman ps -a` mostra o contêiner em `Created` e `podman logs` está vazio. Onde está a causa?
16. Os pontos de interrupção do VSCodium nunca param, mas o anexo funciona. O que conferir?

---

<details>
<summary>Respostas comentadas</summary>

1. `podman ps -a`. Parado com código de saída → logs; nunca executou → estado e eventos; em execução sem resposta → porta, rede e DNS.
2. O redirecionamento de porta chega pela interface de rede do contêiner, não pelo loopback; o aplicativo precisa escutar em `0.0.0.0`.
3. Porta errada (mapeamento ou aplicativo), contêineres em redes diferentes e DNS desabilitado (rede padrão `podman`).
4. Em `events_logger` do `containers.conf` (`journald` por padrão, ou `file`/`none`); `podman info --format '{{.Host.EventLogger}}'`.
5. O depurador do Node.js escuta por padrão em `127.0.0.1:9229`; publicar a porta não basta, use `--inspect=0.0.0.0:9229`.
6. Quando o processo do aplicativo recarrega o código ao detectar mudanças; sem isso, é preciso reiniciar.
7. `podman logs -f estudo-api`.
8. `sudo nsenter -n -t "$(podman inspect estudo-api --format '{{.State.Pid}}')" ss -pant`.
9. `podman inspect estudo-api --format '{{.NetworkSettings.Networks}}'`.
10. `podman network inspect estudo-net --format '{{.DNSEnabled}}'` (ou procure `dns_enabled` na saída completa).
11. `podman events --stream=false --filter type=container --filter event=create --since 15m`.
12. `podman run -d -p 127.0.0.1:9229:9229 IMG node --inspect=0.0.0.0:9229 app.js`.
13. A porta do contêiner no mapeamento não é a porta do aplicativo; recrie com `-p 8080:3000`.
14. A rede padrão `podman` tem o DNS desabilitado; use uma rede criada com `podman network create`.
15. O processo nunca iniciou: `podman inspect --format '{{.State.Error}}'` e `podman events`.
16. `localRoot` e `remoteRoot` do `launch.json`: o caminho do código no contêiner precisa corresponder ao do host.

</details>

## Autoavaliação

| Tema | Domino | Preciso rever |
|------|--------|---------------|
| Ordem do diagnóstico | [ ] | [ ] |
| Porta e endereço de escuta | [ ] | [ ] |
| Redes e DNS | [ ] | [ ] |
| `nsenter` e eventos | [ ] | [ ] |
| Depuração remota | [ ] | [ ] |

---
[← Desafio autoral](DESAFIO-AUTORAL.md) | [Índice do capítulo](README.md) | [Próximo: Resumo →](RESUMO.md)
