# Portfólio AWS — S3 + CloudFront + Route 53

Meu site portfólio pessoal, publicado como site estático na AWS com
infraestrutura como código (CloudFormation) e deploy contínuo pelo
GitHub Actions. Este é meu primeiro projeto público — a ideia é que ele
sirva ao mesmo tempo como portfólio e como demonstração prática de como
hospedar um site estático de forma segura, barata e automatizada.

**Autor:** Adeilton Borges Moreira — Engenheiro de Suporte em Nuvem | AWS
**LinkedIn:** [linkedin.com/in/adeiltonborges](https://www.linkedin.com/in/adeiltonborges)
**GitHub:** [@Adeilton-Borges-Moreira](https://github.com/Adeilton-Borges-Moreira)

> ⚠️ **Antes de publicar, preencha o que falta** (veja a seção
> [O que falta preencher](#o-que-falta-preencher)): domínio, hosted zone
> do Route 53 e variáveis do GitHub Actions. Nenhum valor real de conta
> está neste repositório.

---

## Visão geral

O site é uma página única (`site/index.html`, HTML autocontido com CSS/JS
inline e o diagrama de arquitetura embutido). Ele apresenta minhas skills
em AWS, experiência, projetos, um modelo de arquitetura em 3 camadas e
minhas 5 certificações AWS ativas:

- AWS Certified Solutions Architect – Associate
- AWS Certified Security – Specialty
- AWS Certified Developer – Associate
- AWS Certified AI Practitioner
- AWS Certified Cloud Practitioner

O objetivo do site é duplo: oportunidades profissionais e
projetos/consultoria em AWS (arquitetura, segurança, observabilidade,
automação e FinOps, com revisões baseadas no AWS Well-Architected
Framework).

## Arquitetura

```mermaid
flowchart LR
    U[Visitante] -->|HTTPS| R53[Route 53<br/>alias A / AAAA<br/>apex + www]
    R53 --> CF[CloudFront<br/>CDN + HTTPS + cache<br/>headers de segurança]
    CF -->|OAC - requisições assinadas| S3[(S3 privado<br/>Block Public Access<br/>versionamento)]
    ACM[ACM - certificado<br/>us-east-1] -.->|TLS| CF
    GH[GitHub Actions<br/>push na main] -->|OIDC, sem chaves| S3
    GH -->|invalidação de cache| CF
```

Fluxo de uma visita:

1. O visitante acessa o domínio; o **Route 53** responde com registros
   alias (A e AAAA) apontando para a distribuição **CloudFront**.
2. O CloudFront entrega o conteúdo em **HTTPS** (certificado **ACM**),
   com compressão, cache nas edge locations e headers de segurança.
3. Se o objeto não estiver em cache, o CloudFront busca no **S3**
   assinando a requisição via **Origin Access Control (OAC)**. O bucket é
   privado: acesso direto é negado para todo mundo, menos para esta
   distribuição.

Fluxo de publicação:

1. Eu altero `site/index.html` e faço push na branch `main`.
2. O **GitHub Actions** autentica na AWS via **OIDC** (sem chaves de
   acesso salvas), sincroniza `site/` com o bucket e invalida o cache do
   CloudFront. Em menos de um minuto a versão nova está no ar.

## Serviços usados e por quê

| Serviço | Papel | Por que ele |
|---|---|---|
| **Amazon S3** | Armazena os arquivos do site | Barato, durável e simples para conteúdo estático; bucket privado evita exposição direta |
| **Amazon CloudFront** | CDN, HTTPS, cache e headers de segurança | Latência baixa no Brasil (edges na América do Sul), TLS gerenciado e proteção da origem |
| **AWS Certificate Manager (ACM)** | Certificado TLS do domínio e do `www` | Gratuito, validação por DNS e renovação automática |
| **Amazon Route 53** | DNS do domínio (hosted zone) | Registros alias para o CloudFront funcionam no apex, onde CNAME não é permitido |
| **AWS CloudFormation** | Infraestrutura como código | Change sets, rollback automático e inventário claro do que existe na conta |
| **GitHub Actions + IAM OIDC** | CI/CD do conteúdo | Deploy a cada push, sem chaves estáticas e com permissão mínima |

As decisões (incluindo por que **não** usei CodePipeline aqui) estão
detalhadas em [docs/arquitetura.md](docs/arquitetura.md).

## Segurança

- **Bucket privado:** Block Public Access ligado nas quatro opções,
  ACLs desabilitadas (`BucketOwnerEnforced`) e nenhuma política pública.
- **Origin Access Control (OAC):** só o CloudFront lê os objetos, com
  requisições assinadas (SigV4); a bucket policy ainda exige o ARN exato
  desta distribuição (`AWS:SourceArn`).
- **HTTPS em tudo:** HTTP redireciona para HTTPS, TLS mínimo 1.2
  (`TLSv1.2_2021`) e HSTS de 1 ano com subdomínios e preload.
- **Headers de segurança** via Response Headers Policy: HSTS,
  `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
  `Referrer-Policy` e Content-Security-Policy compatível com o site.
- **Criptografia em repouso:** SSE-S3 (AES256) no bucket, com
  versionamento e expiração de versões antigas em 30 dias.
- **Deploy sem segredos:** o GitHub Actions assume uma role IAM via OIDC,
  restrita a este repositório e à branch `main`, com permissão apenas de
  sincronizar este bucket e invalidar esta distribuição. Nenhuma chave de
  acesso fica salva no GitHub.

## Pré-requisitos

- Conta AWS com permissão para criar recursos de S3, CloudFront, ACM,
  Route 53 e IAM (para o primeiro deploy).
- Um **domínio próprio** com **hosted zone pública no Route 53** na mesma
  conta (os nameservers do domínio precisam apontar para a hosted zone).
- [AWS CLI](https://aws.amazon.com/cli/) instalada e autenticada
  (`aws configure` ou SSO).
- Conta no GitHub e um repositório para este projeto.

## O que falta preencher

Estes valores são seus e não estão no repositório. Anote antes de começar:

| Item | Exemplo | Onde é usado |
|---|---|---|
| Domínio | `seudominio.com.br` | Parâmetro `DomainName` das stacks |
| Hosted zone ID | `Z0123456789ABCDEFGHIJ` | Parâmetro `HostedZoneId` das stacks |
| Região do bucket | `sa-east-1` | Stack principal e variável `AWS_REGION` |
| Nome do repositório | `Adeilton-Borges-Moreira/portfolio-aws` | Parâmetro `GitHubRepository` da role |

Os outputs das stacks (bucket, distribuição e role) alimentam as variáveis
do GitHub Actions na etapa 4 do deploy.

## Passo a passo de deploy

> Os comandos abaixo usam `<SEU-DOMINIO>` e `<HOSTED-ZONE-ID>` como
> marcadores: substitua pelos seus valores.

### 1. Certificado ACM (stack em us-east-1)

O CloudFront só aceita certificados ACM emitidos em **us-east-1**, por
isso o certificado tem uma stack própria nessa região:

```bash
aws cloudformation deploy \
  --template-file infra/certificate.yaml \
  --stack-name portfolio-certificado \
  --region us-east-1 \
  --parameter-overrides \
    DomainName=<SEU-DOMINIO> \
    HostedZoneId=<HOSTED-ZONE-ID>
```

A validação é por DNS e os registros são criados automaticamente na
hosted zone. Quando a stack terminar, pegue o ARN do certificado:

```bash
aws cloudformation describe-stacks \
  --stack-name portfolio-certificado \
  --region us-east-1 \
  --query "Stacks[0].Outputs[?OutputKey=='CertificateArn'].OutputValue" \
  --output text
```

### 2. Infraestrutura principal (S3 + CloudFront + Route 53)

Esta stack pode ficar na região que você preferir para o bucket
(ex.: `sa-east-1`):

```bash
aws cloudformation deploy \
  --template-file infra/template.yaml \
  --stack-name portfolio-site \
  --region sa-east-1 \
  --parameter-overrides \
    DomainName=<SEU-DOMINIO> \
    HostedZoneId=<HOSTED-ZONE-ID> \
    CertificateArn=<ARN-DO-CERTIFICADO>
```

Parâmetros opcionais: `BucketName` (vazio = nome gerado) e `PriceClass`
(padrão `PriceClass_All`, com edges na América do Sul).

A criação da distribuição CloudFront leva alguns minutos. Ao final, anote
os outputs `BucketName` e `DistributionId`:

```bash
aws cloudformation describe-stacks \
  --stack-name portfolio-site \
  --region sa-east-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

### 3. Role de deploy do GitHub Actions (OIDC)

```bash
aws cloudformation deploy \
  --template-file infra/github-actions-role.yaml \
  --stack-name portfolio-deploy-role \
  --region sa-east-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    GitHubRepository=Adeilton-Borges-Moreira/portfolio-aws \
    BucketName=<BUCKET-DO-OUTPUT> \
    DistributionId=<DISTRIBUTION-ID-DO-OUTPUT>
```

Se a conta já tiver um provedor OIDC para
`token.actions.githubusercontent.com`, adicione `CreateOidcProvider=false`.
O output `DeployRoleArn` é o valor da variável `AWS_ROLE_ARN` no GitHub.

### 4. Variáveis no GitHub e primeiro push

No repositório, em **Settings → Secrets and variables → Actions →
Variables**, crie:

| Variável | Valor |
|---|---|
| `AWS_ROLE_ARN` | Output `DeployRoleArn` da etapa 3 |
| `AWS_REGION` | Região do bucket (ex.: `sa-east-1`) |
| `S3_BUCKET` | Output `BucketName` da etapa 2 |
| `CLOUDFRONT_DISTRIBUTION_ID` | Output `DistributionId` da etapa 2 |

São variáveis (não secrets) porque nenhum desses valores é sigiloso — a
segurança vem da role OIDC restrita ao repositório e à branch.

Depois, envie o código:

```bash
git init
git add .
git commit -m "feat: site portfolio em S3 + CloudFront + Route 53"
git branch -M main
git remote add origin https://github.com/Adeilton-Borges-Moreira/portfolio-aws.git
git push -u origin main
```

O push dispara o workflow [deploy.yml](.github/workflows/deploy.yml):
sync de `site/` para o bucket + invalidação do CloudFront. Acompanhe na
aba **Actions** do repositório. Quando terminar, acesse
`https://<SEU-DOMINIO>`.

### Teste local (sem AWS)

```bash
cd site
python3 -m http.server 8000
# abra http://localhost:8000
```

## Como atualizar o site

1. Edite `site/index.html` (ou adicione arquivos em `site/`).
2. `git add . && git commit -m "atualiza o site" && git push`
3. O GitHub Actions publica e invalida o cache automaticamente.

Para mudar a **infraestrutura**, edite os templates em `infra/` e rode
novamente o `aws cloudformation deploy` da stack correspondente — o
CloudFormation mostra e aplica só a diferença. Dica: use
`aws cloudformation deploy --no-execute-changeset` para revisar o change
set antes de aplicar.

## Custos estimados (qualitativo)

Para um portfólio de baixo tráfego, o custo mensal fica na casa de
**poucos dólares ou menos**:

- **Route 53:** hosted zone tem custo fixo mensal pequeno (cerca de
  US$ 0,50/mês); consultas alias para o CloudFront não são cobradas.
  O registro/renovação do domínio é à parte.
- **S3:** armazenamento de poucos MB e requisições mínimas — centavos.
- **CloudFront:** cobrança por requisições e GB transferido, com uma
  camada gratuita generosa (1 TB de transferência e 10 milhões de
  requisições/mês). `PriceClass_All` custa mais por GB que
  `PriceClass_100`, mas usa edges na América do Sul.
- **ACM:** certificado público gratuito.
- **GitHub Actions:** gratuito para repositórios públicos.
- **Invalidações:** as primeiras 1.000 paths/mês são gratuitas.

Confira sempre os preços atuais nas páginas oficiais de cada serviço —
valores e camadas gratuitas podem mudar. Um **AWS Budgets** com alerta de
custo é uma boa rede de segurança para não ter surpresa.

## Troubleshooting

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Stack do certificado fica em `CREATE_IN_PROGRESS` | Validação DNS não completou: hosted zone errada ou nameservers do domínio não apontam para ela | Confira o `HostedZoneId` e a delegação de NS no registrador; a emissão pode levar alguns minutos |
| `AccessDenied` ao abrir o site | Distribuição ainda propagando, ou bucket policy/OAC inconsistentes após edição manual | Aguarde a distribuição ficar `Deployed`; evite editar recursos da stack na mão — ajuste o template e redeploye |
| Erro ao criar registros no Route 53 | Já existem registros A/AAAA para apex ou `www` na hosted zone | Apague ou ajuste os registros conflitantes antes de criar a stack (confirme antes de excluir qualquer coisa) |
| Nome de bucket já existe | Nomes de bucket S3 são globais | Deixe `BucketName` vazio (nome gerado) ou escolha outro nome |
| Workflow falha com `Not authorized to perform sts:AssumeRoleWithWebIdentity` | `sub` da role não bate com repositório/branch, ou variável `AWS_ROLE_ARN` errada | Confira `GitHubRepository`/`GitHubBranch` na stack da role e as variáveis do repositório |
| Site antigo depois do push | Cache do navegador ou invalidação ainda propagando | Aguarde 1–2 minutos e recarregue com Ctrl+F5; confira o log de invalidação na aba Actions |
| Fonte ou imagem não carrega | CSP bloqueou um recurso novo | Ajuste a `ContentSecurityPolicy` em `infra/template.yaml` para a nova origem e redeploye a stack |
| Certificado recusado na stack principal | Certificado criado fora de `us-east-1` | Recrie a stack `infra/certificate.yaml` em `us-east-1` e use o novo ARN |

## Estrutura do repositório

```text
portfolio-aws/
├── README.md                      # este arquivo
├── LICENSE
├── .gitignore
├── .github/
│   └── workflows/
│       └── deploy.yml             # CI/CD: sync S3 + invalidação CloudFront (OIDC)
├── site/
│   └── index.html                 # o site (HTML único autocontido)
├── infra/
│   ├── certificate.yaml           # ACM (stack em us-east-1)
│   ├── template.yaml              # S3 + CloudFront + OAC + Route 53
│   └── github-actions-role.yaml   # role IAM OIDC para o deploy
└── docs/
    └── arquitetura.md             # decisões e justificativas
```

## Próximos passos

- [ ] Publicar com domínio próprio e divulgar o link no LinkedIn.
- [ ] Redirect canônico `www` → apex (ou o contrário) com CloudFront Function.
- [ ] Separar CSS/JS em arquivos e apertar a CSP (remover `'unsafe-inline'`).
- [ ] Adicionar foto e novos projetos ao portfólio.
- [ ] Ativar logs de acesso do CloudFront e um dashboard simples de visitas.
- [ ] Avaliar AWS WAF se surgirem formulários ou abuso.
- [ ] Versão em inglês da página.

---

Feito com AWS, CloudFormation e GitHub Actions. Sugestões e issues são
bem-vindas.
