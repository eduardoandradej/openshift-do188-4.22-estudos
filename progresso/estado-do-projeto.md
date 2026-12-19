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
| 5 | ✅ p. 140–168 | ✅ 5.1, 5.3 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 6 | ✅ p. 169–198 | ✅ 6.1, 6.3 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 7 | ✅ p. 199–231 | ✅ 7.1, 7.3 | ✅ | ✅ | ✅ | Fora do lab oficial |
| 8 | ✅ p. 232–265 | ✅ 8.1, 8.3 | ✅ | ✅ | ✅ | Parcial, sem cluster (só geradores do `kubectl` e `podman kube play`) |
| 9 | ✅ p. 266–278 | ✅ 9.1 (cobre 9.1 e 9.2) | ✅ | ✅ | ✅ (simulados A e B) | Fora do lab oficial |

## Ambiente de verificação dos desafios

Os desafios dos capítulos 1 a 7 e 9 (e parte do 8), e os simulados do capítulo 9, foram executados **fora** do laboratório oficial:
container de desenvolvimento, usuário root, Ubuntu 24.04, **Podman 4.9.3** e Skopeo,
com imagens públicas no lugar das do curso (`docker.io/redhat/ubi9-minimal`,
`docker.io/library/busybox`; nos capítulos 5 e 6, `docker.io/library/postgres:16-alpine`, `python:3.12-alpine` e `node:22-alpine`; no capítulo 7, podman-compose 1.6.0; no capítulo 8, `kubectl` 1.38 apenas para gerar YAML, porque um cluster `kind` local não inicializou). **Nada** foi executado no laboratório oficial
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
| `persisting-mounting`, `persisting-databases`; lab `persisting-lab` com `lab grade` | PDF p. 147–167 |
| Imagens de banco do cap. 5: `rhel9/postgresql-13:1`, `rhel9/postgresql-15:latest` | Exercícios do cap. 5 |
| `troubleshooting-logging`, `troubleshooting-debugging` (VSCodium e Node.js); lab `troubleshooting-lab` com `lab grade` e avaliação contínua | PDF p. 174–197 |
| Teste 7.2; `compose-environments`; lab `compose-lab` com `lab grade` e avaliação contínua (não alterar o campo `name` do arquivo) | PDF p. 207–230 |
| O curso usa Podman 5.8.2; `podman compose` exige um provedor externo como `podman-compose` | PDF p. 211 |
| Lab de revisão `compreview-beeper` com `lab grade` e avaliação contínua, 20 min de referência; imagens `ubi9/nodejs-22:1`, `ubi8/nginx-118:1`, `ubi8/openjdk-17:1.12` e `openjdk-17-runtime:1.12` | PDF p. 271–278 |
| `openshift-applications`, `openshift-multipod`; lab `openshift-lab` com `lab grade` e avaliação contínua; API `https://api.lab.example.com:6443`, rotas em `apps.lab.example.com` | PDF p. 243–264 |

## Próximos passos

1. Conteúdo dos capítulos 1 a 9 concluído. Daqui em diante, o trabalho é de
   **validação**: ao executar os laboratórios oficiais, registrar no [diário](diario-de-laboratorios.md)
   e atualizar a coluna "Desafio verificado".
2. Confirmar as áreas do EX188 na página oficial (ver [objetivos](objetivos-de-aprendizagem.md)).

---
[Índice geral](../README.md)
