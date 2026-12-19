# Resumo — Capítulo 6

Síntese autoral para revisão rápida. Correspondência oficial: seção 6.6 (PDF p. 198).

## Em uma frase por seção

| Seção | Ideia central |
|-------|---------------|
| 6.1 | Comece por `podman ps -a` e pelos logs; depois confira a definição do contêiner (porta, rede, DNS, variáveis, montagens) e use ferramentas do host (`nsenter`, eventos) quando a imagem não as tiver |
| 6.3 | Depuração remota: o depurador escuta numa porta que precisa ser publicada **e** ligada a `0.0.0.0`; o editor se anexa por ela, e o código montado do host acelera o ciclo de correção |

## Mapa do capítulo

```mermaid
mindmap
  root((Capítulo 6))
    Diagnóstico
      ps -a
      logs -f
      inspect State.Error
      events
    Rede
      porta do -p x porta do app
      escuta em 0.0.0.0
      mesma rede
      DNS fora da rede podman
      nsenter ss -pant
    Depuração remota
      --inspect=0.0.0.0:9229
      publicar a porta
      VSCodium attach
      launch.json localRoot remoteRoot
      código montado
      nunca expor fora do ambiente controlado
```

## Comandos do capítulo

| Comando | Para quê |
|---------|----------|
| `podman ps -a` | Estado e código de saída |
| `podman logs [-f] C` | Saída do processo |
| `podman inspect C --format '{{.State.Error}}'` | Erro de um contêiner que não iniciou |
| `podman port C` | Mapeamentos de porta |
| `podman inspect C --format '{{.NetworkSettings.Networks}}'` | Redes do contêiner |
| `podman network inspect R` | DNS habilitado (`dns_enabled`) |
| `sudo nsenter -n -t PID ss -pant` | Portas em escuta sem `ss` na imagem |
| `podman events --stream=false --since 10m` | Histórico de eventos |
| `node --inspect=0.0.0.0:9229 app.js` | Depurador acessível de fora |

## Alertas

- ⚠️ Um contêiner que nunca executou não tem logs.
- ⚠️ Saída de Python sem `-u` pode não aparecer imediatamente nos logs (buffer).
- ⚠️ `--inspect` sem endereço escuta só no loopback do contêiner.
- ⚠️ Nunca exponha portas de depuração fora de um ambiente controlado.

## Próximo passo

[Capítulo 7 — Aplicativos de vários contêineres com Compose](../07-aplicativos-com-compose/README.md)

---
[← Revisão](REVISAO.md) | [Índice do capítulo](README.md) | [Próximo: Capítulo 7 →](../07-aplicativos-com-compose/README.md)
