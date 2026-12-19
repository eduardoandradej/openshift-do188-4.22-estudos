# Estado do projeto

Última atualização: 2026-12-19.

## Situação por capítulo

| Capítulo | PDF recebido | Lições | Prática oficial | Desafio | Revisão/Resumo | Desafio verificado |
|----------|--------------|--------|-----------------|---------|----------------|--------------------|
| 00 Introdução | ✅ p. 1–11 | ✅ `00-comecar-aqui/` | — | — | — | — |
| 1 | ✅ p. 12–24 | ✅ 1.1, 1.3 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 2 | ✅ p. 25–69 | ✅ 2.1, 2.3, 2.5, 2.7, 2.9 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 3 | ✅ p. 70–95 | ✅ 3.1, 3.3 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 4 | ✅ p. 96–139 | ✅ 4.1, 4.3, 4.5 | ✅ | ✅ | ✅ | Fora do lab oficial (exceto item i) |
| 5 | ⏳ (p. 140–168) | | | | | |
| 6 | ⏳ (p. 169–198) | | | | | |
| 7 | ⏳ (p. 199–231) | | | | | |
| 8 | ⏳ (p. 232–265) | | | | | |
| 9 | ⏳ (p. 266–278) | | | | | |

## Ambiente de verificação dos desafios

Os desafios dos capítulos 1 a 4 foram executados **fora** do laboratório oficial:
container de desenvolvimento, usuário root, Ubuntu 24.04, **Podman 4.9.3** e Skopeo,
com imagens públicas no lugar das do curso (`docker.io/redhat/ubi9-minimal`,
`docker.io/library/busybox`). **Nada** foi executado no laboratório oficial
(RHEL 10, Podman 5, sem raiz). Diferenças esperadas lá: modo de rede `pasta`, mapeamento
de usuários sem raiz e as imagens de `registry.lab.example.com:8443`.

## Fatos verificados nos PDFs

| Fato | Fonte |
|------|-------|
| Edição `DO188-RHOCP4.22-pt-3`, 278 páginas | Rodapé de todos os PDFs |
| Máquinas: `workstation`, `bastion`, `classroom`, `utility`, `master01`, `registry` | PDF p. 8–9 |
| Cluster pode levar até ~20 min para ficar disponível (`error: EOF`) | PDF p. 9–10 |
| Ações `lab start`/`finish`; Tab completion | PDF p. 10–11 |
| Capítulo 1 sem atividade `lab` (dois testes) | PDF p. 17, 22 |
| `basics-creating`, `basics-exposing`, `basics-accessing`, `basics-lifecycle`; lab `basics-podman` com `lab grade` | PDF p. 31–68 |
| `images-basics` (usa o cluster), `images-managing`; lab `images-lab` com `lab grade` e avaliação contínua | PDF p. 78–94 |
| `custom-containerfiles`, `custom-advanced`, `custom-rootless` (usa `sudo`); lab `custom-lab` com `lab grade` e avaliação contínua | PDF p. 101–138 |
| Registro das atividades de Podman: `registry.lab.example.com:8443` | Exercícios dos cap. 2–4 |
| Podman 5: rede sem raiz padrão é `pasta` (antes `slirp4netns`) | PDF p. 35–36 |

## Próximos passos

1. Receber o PDF do Capítulo 5 e desenvolvê-lo neste mesmo padrão.
2. Ao executar os laboratórios oficiais, registrar no [diário](diario-de-laboratorios.md)
   e atualizar a coluna "Desafio verificado".
3. Confirmar as áreas do EX188 na página oficial (ver [objetivos](objetivos-de-aprendizagem.md)).

---
[Índice geral](../README.md)
