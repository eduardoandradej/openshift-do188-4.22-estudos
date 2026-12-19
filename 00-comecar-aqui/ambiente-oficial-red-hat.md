# Ambiente oficial de laboratório da Red Hat

| Campo | Valor |
|-------|-------|
| Referência | Introdução — *Orientação para o ambiente de sala de aula*, PDF p. 8–10 |

As atividades do DO188 rodam em um ambiente fornecido pela Red Hat. Este
repositório **não** reproduz esse ambiente, **não** cria infraestrutura própria e
**não** registra senhas (elas estão na própria apostila e nos enunciados).

## Visão geral

- O sistema de trabalho é a **`workstation`**: é nela que você abre o terminal e roda
  `podman`, `skopeo`, `oc` e `lab`.
- A maior parte do curso (capítulos 2 a 7) usa só **Podman na `workstation`**. O
  cluster OpenShift entra em atividades pontuais (por exemplo, o exercício 3.2, que faz
  login no registro do cluster) e no capítulo 8.
- O aluno tem **privilégios de administrador** de um cluster OpenShift dedicado, de nó único.
- As máquinas dos alunos ficam no domínio `lab.example.com`; as do cluster, em `ocp4.example.com`.

```mermaid
flowchart LR
    subgraph AL[Rede dos alunos · lab.example.com]
        WS[workstation<br/>onde você trabalha<br/>podman · skopeo · oc · lab]
        UT[utility<br/>DHCP · NFS · roteamento<br/>para o cluster]
    end
    subgraph SA[Rede da sala de aula]
        CL[classroom<br/>materiais do curso]
    end
    subgraph CK[Rede do cluster · ocp4.example.com]
        M[master01<br/>control plane + compute]
        REG[registry<br/>registro de imagens]
    end
    WS --- BA[bastion<br/>roteador alunos ↔ sala]
    BA --- CL
    WS --- UT
    UT --- M
    UT --- REG
```

## Papel de cada máquina (PDF p. 8–9)

| Máquina | Papel | Se estiver indisponível... |
|---------|-------|----------------------------|
| `workstation` | Estação gráfica do aluno | Não há como trabalhar |
| `bastion` | Roteia a rede dos alunos para a rede da sala de aula; **deve estar sempre ligada** | Outras máquinas podem falhar ou travar no boot |
| `classroom` | Hospeda os materiais do curso | Atividades não conseguem baixar seus arquivos |
| `utility` | DHCP, NFS e roteamento entre a rede dos alunos e a do cluster | O cluster pode não funcionar ou travar no boot |
| `master01` | Cluster OpenShift de nó único: control plane **e** compute | Não há cluster |
| `registry` (`ocp4.example.com`) | Serviço de registro de imagens do ambiente | Imagens não são encontradas |

⚠️ Sintoma enganoso: se `bastion` ou `utility` estiverem paradas, o erro aparece na
`workstation` ou no cluster, mesmo com seu comando correto.

## Pontos de acesso

| Acesso | Endereço | Fonte |
|--------|----------|-------|
| Console web do OpenShift | `https://console-openshift-console.apps.ocp4.example.com` | PDF p. 9 |
| API do OpenShift | `https://api.ocp4.example.com:6443` | PDF p. 9 |
| Registro usado nas atividades de Podman | `registry.lab.example.com:8443` | Exercícios dos cap. 2–4 (ex.: PDF p. 31) |

## Contas

| Conta | Onde | Perfil |
|-------|------|--------|
| `student` | Máquinas dos alunos | Usuário de trabalho; também existe `root` |
| `developer` | Cluster OpenShift | Usuário comum (desenvolvedor) |
| `admin` | Cluster OpenShift | Administrador do cluster |

> As senhas estão na orientação da apostila (PDF p. 8–9) e são repetidas nos
> enunciados. Não as copie para este repositório nem para anotações públicas.

## Problema conhecido: cluster ainda iniciando (PDF p. 9–10)

O OpenShift pode levar **até cerca de 20 minutos** para ficar disponível, conforme a
carga da sala. Sintomas típicos:

- `lab start` de uma atividade que usa o cluster falha na verificação da URL da API;
- `oc login` responde `error: EOF`.

Antes de mexer em qualquer coisa, confirme três sinais: o erro aparece numa etapa de
verificação do próprio `lab start`; repetir minutos depois muda o resultado; atividades
só de Podman funcionam normalmente. Se os três valem, **espere e repita**.

## Ambientes próprios para praticar fora do curso

Para revisar conceitos, **nunca** para reproduzir os exercícios oficiais:

- Qualquer Linux com Podman 5 (por exemplo, RHEL 10 ou Fedora) e imagens UBI públicas.
- **Red Hat OpenShift Local** e **Developer Sandbox**, citados na seção 1.3 como
  opções de exploração do OpenShift.

📘 **Fonte externa**: as imagens UBI são redistribuíveis e ficam em
`registry.access.redhat.com`, sem necessidade de login.

---
[← Roteiro de estudos](roteiro-de-estudos.md) | [Índice](README.md) | [Próximo: Preparação para os laboratórios →](preparacao-para-os-laboratorios.md)
