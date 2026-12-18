# Decisões de arquitetura

Este documento registra o porquê das escolhas deste projeto. A ideia é que
qualquer pessoa (inclusive eu, daqui a seis meses) entenda as decisões sem
precisar adivinhar.

## CloudFormation para infraestrutura + GitHub Actions para CI/CD

A infraestrutura (S3, CloudFront, ACM, Route 53, IAM) é descrita em
templates CloudFormation versionados em `infra/`. A publicação do conteúdo
(sync da pasta `site/` e invalidação de cache) é feita pelo GitHub Actions
a cada push na `main`.

Por que separar assim:

- **Infraestrutura muda pouco e precisa de revisão.** CloudFormation dá
  change sets (pré-visualizar o que vai mudar), rollback automático em caso
  de erro e um inventário claro do que existe na conta.
- **Conteúdo muda muito e precisa ser rápido.** Um push publica o site em
  menos de um minuto, sem etapa manual no console.
- **Sem chaves estáticas.** O GitHub Actions autentica via OIDC e assume uma
  role IAM com permissão mínima (só este bucket e esta distribuição, só a
  partir deste repositório e branch).

### Por que não AWS CodePipeline?

CodePipeline faria sentido se o código já estivesse no CodeCommit, se a
empresa exigisse tudo dentro da AWS, ou se houvesse etapas complexas de
build/aprovação entre ambientes. Para um site estático cujo código vive no
GitHub, ele adicionaria custo fixo por pipeline ativo, mais peças para
manter (CodeBuild, artefatos em S3, roles extras) e duplicaria o que o
GitHub Actions já faz de graça para repositórios públicos. Se um dia o
projeto crescer para vários ambientes com aprovação manual, reavaliar.

### E Terraform?

Também funcionaria, e eu uso Terraform em outros contextos. Aqui o
CloudFormation foi escolhido porque não exige gerenciar state remoto
(backend S3 + lock) para um projeto pequeno e porque os templates servem
como material de estudo de IaC nativa da AWS. A estrutura de pastas não
impede migrar depois.

## Bucket privado + Origin Access Control (OAC)

O bucket **não** é um website endpoint público. Ele bloqueia todo acesso
público (Block Public Access) e só aceita leitura do CloudFront, que assina
as requisições com OAC (SigV4). A bucket policy ainda amarra a permissão ao
ARN exato desta distribuição (`AWS:SourceArn`).

Benefícios: ninguém acessa o conteúdo por fora do CloudFront (sem furar
HTTPS, headers de segurança ou cache), e não há URL pública do S3 para
vazar. OAC é o substituto atual do antigo OAI (Origin Access Identity),
com suporte a criptografia SSE-KMS e regiões novas.

## Certificado ACM em us-east-1

O CloudFront é um serviço global e só aceita certificados ACM emitidos em
**us-east-1**. Por isso o certificado tem uma stack própria
(`infra/certificate.yaml`), criada nessa região, separada da stack
principal, que pode ficar na região que eu preferir para o bucket
(ex.: `sa-east-1`). A validação é por DNS, com registros criados
automaticamente na hosted zone do Route 53, e a renovação é automática.

## DNS com registros alias

Apex (`dominio.com.br`) não aceita CNAME. Registros **alias** do Route 53
apontam apex e `www` direto para a distribuição CloudFront, em IPv4 (A) e
IPv6 (AAAA), sem custo de consulta dentro da AWS.

## Cache e invalidação

- Cache policy gerenciada **CachingOptimized** da AWS + compressão
  (gzip/Brotli) automática.
- Objetos sobem com `Cache-Control: public, max-age=300` (5 minutos): curto
  o bastante para correções aparecerem rápido, longo o bastante para o
  cache trabalhar.
- Todo deploy invalida `/*`, então a versão nova aparece na hora. Com um
  site pequeno, o custo de invalidação é desprezível (as primeiras 1.000
  paths/mês são gratuitas).
- Se o site ganhar assets com hash no nome (ex.: `app.abc123.js`), vale
  subir esses arquivos com cache longo (`max-age=31536000, immutable`) e
  manter só o `index.html` com cache curto.

## Erros 403/404 viram a página inicial

Bucket privado responde **403** para objeto inexistente (ele não confirma
se o objeto existe). Como o site é uma página única, a distribuição
converte 403/404 em `200 /index.html`: qualquer rota digitada cai na
página inicial em vez de mostrar o XML de erro do S3.

## Headers de segurança

Uma Response Headers Policy aplica em todas as respostas: HSTS (1 ano,
subdomínios e preload), `X-Content-Type-Options: nosniff`,
`X-Frame-Options: DENY`, `Referrer-Policy` e uma CSP compatível com o site
atual (HTML único, CSS/JS inline, imagem em `data:` e Google Fonts). Se eu
separar CSS/JS em arquivos, dá para apertar a CSP removendo
`'unsafe-inline'`.

## Price class

`PriceClass_All` (padrão do template) usa edge locations na América do Sul,
o que reduz a latência para visitantes no Brasil, ao maior custo por GB
transferido. Para um portfólio de baixo tráfego, a diferença é de centavos;
se o custo apertar, `PriceClass_100` corta as edges sul-americanas e o
site continua no ar, só um pouco mais longe.

## O que ficou de fora (de propósito)

- **WAF:** para um site estático sem formulários nem login, o custo mensal
  fixo não se justifica agora. Reavaliar se houver abuso ou formulário.
- **Logs de acesso do CloudFront:** úteis para análise, mas geram custo de
  armazenamento e exigem bucket separado. Posso ativar depois.
- **Redirect www → apex (ou o contrário):** hoje os dois respondem o mesmo
  conteúdo. Se quiser canonicalizar, dá para fazer com uma CloudFront
  Function de redirect — está nos próximos passos do README.
