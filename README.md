# POSTECH-INFRA-API

Repositório da infraestrutura e do deploy Kubernetes da API POSTECH. O código Django continua em
[`gordgabriel/POSTECH`](https://github.com/gordgabriel/POSTECH); PostgreSQL/RDS e seu Terraform continuam em
[`Bondezan/POSTECH-DB`](https://github.com/Bondezan/POSTECH-DB).

## O que está aqui

- Terraform para módulos, ambientes locais e VPC/EKS em `infra/terraform/`.
- Manifestos Kubernetes, overlays Kustomize e Applications Argo CD em `k8s/`.
- Pipeline de validação sem acesso à AWS em `.github/workflows/validate-infra.yml`.
- Workflow de provisionamento/deploy AWS em `.github/workflows/terraform-aws.yml`.

Detalhes de operação local e AWS, custos e comandos Terraform estão em [`infra/README.md`](infra/README.md).

## Configuração do CI/CD

Configure no **repositório POSTECH-INFRA-API** os mesmos secrets AWS usados pelo ambiente atual:

| Secret | Valor |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key ativa da conta/laboratório AWS |
| `AWS_SECRET_ACCESS_KEY` | Secret key da mesma sessão |
| `AWS_SESSION_TOKEN` | Session token ativa (obrigatório para o workflow) |
| `AWS_ACCOUNT_ID` | ID de 12 dígitos da conta esperada |
| `AWS_REGION` | Região AWS, por exemplo `us-east-1` |
| `EKS_ADMIN_CIDR_JSON` | Lista JSON de CIDRs administrativos, por exemplo `["203.0.113.10/32"]` |
| `POSTECH_DEMO_PASSWORD` | Senha descartável forte, com pelo menos 24 caracteres |

Crie também o GitHub Environment `aws-lab`; configure reviewers obrigatórios se quiser aprovação antes
de operações AWS. Não coloque credenciais no repositório, em arquivos `.tfvars` versionados ou nos
inputs dos workflows. As credenciais temporárias do AWS Academy precisam ser atualizadas quando expirarem.

Para fazer o CI da API iniciar o deploy neste repositório, crie no **repositório POSTECH** o secret
`INFRA_REPO_TOKEN`: use um fine-grained token com acesso ao repositório `Bondezan/POSTECH-INFRA-API`
e permissão **Contents: read and write**. O workflow da API publica a imagem no GHCR e envia um evento
`api-image-published` com o SHA da imagem. O token serve apenas para disparar esse evento; as credenciais
AWS ficam neste repositório.

O pacote `ghcr.io/gordgabriel/postech` precisa estar público para que o EKS possa baixar as imagens.
O workflow também verifica a disponibilidade da imagem antes de aplicar os manifestos.

## Fluxo AWS

1. Em **Actions → Terraform AWS (EKS and API)**, execute `provision` para criar VPC e EKS.
2. No repositório `POSTECH-DB`, crie/aplique o RDS com o workflow próprio de PostgreSQL.
3. Um push validado na `main` do repositório da API publica uma imagem e dispara o deploy neste repositório.
   Alternativamente, execute `deploy` manualmente neste workflow.

O deploy atualiza o Secret Kubernetes a partir do secret master do RDS no Secrets Manager, aplica o
overlay AWS e verifica a saúde da API. O workflow AWS aplica os manifestos diretamente com `kubectl`;
ele não instala Argo CD. As Applications Argo CD em `k8s/argocd/` apontam para este repositório quando
Argo CD for configurado separadamente.

O `recreate` destrói e recria VPC/EKS e exige a confirmação explícita `DESTROY`; ele não gerencia nem
recria o RDS. Revise os planos e custos antes de provisionar ou destruir recursos.
