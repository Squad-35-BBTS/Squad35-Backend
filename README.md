# SGA-LB — Lei do Bem | Backend

API REST do projeto **SGA-LB (Sistema de Gestão e Acompanhamento da Lei do Bem)**, desenvolvido pelo **Squad 35** no contexto acadêmico da residência **BBTS**. A aplicação centraliza projetos de Pesquisa, Desenvolvimento e Inovação (PD&I), registros financeiros e técnicos, evidências, aprovação de horas, governança e preparação de informações para o FORMP&D.

> **Atenção:** este é um sistema de apoio à organização e conferência de informações. Não submete o FORMP&D ao MCTI, não concede certificação de elegibilidade e não substitui avaliação técnica, jurídica ou fiscal.

**Frontend:** [Squad35-Frontend](https://github.com/Squad-35-BBTS/Squad35-Frontend).

## Tecnologias

- **Node.js 22.x**, JavaScript e **Express 5**.
- **PostgreSQL** e **Prisma ORM 6** (Prisma Client).
- **JWT** (HS256) para autenticação, **bcryptjs** para hashes de senhas.
- **dotenv**, **CORS**, **Axios** (integração cadastral) e **Nodemailer**.
- Integração opcional de recuperação de senha com **SMTP, Resend, Mailjet ou Brevo**.
- Estrutura de publicação compatível com **Render**, utilizando banco PostgreSQL como o **Neon**.

O backend centraliza as credenciais de infraestrutura e aplica as permissões independentemente da interface.

## Funcionalidades implementadas

| Módulo | Capacidades |
| --- | --- |
| Contas e acesso | Login, leitura e alteração da própria conta/senha, permissões por perfil, redefinição de senha por token e registro público opcional (desabilitado por padrão) |
| Portfólio de PD&I | Cadastro, edição, consulta e exclusão autorizada de iniciativas, classificação, ano-base, TRL, incerteza tecnológica, responsáveis e revisões |
| Dashboard | Resumo de iniciativas e indicadores de acompanhamento |
| Marcos e evidências | Cadastro e validação de marcos, upload e download de arquivos, hash SHA-256 e armazenamento no PostgreSQL |
| Pessoas e dedicação | Timesheets com justificativa, aprovação em lote pelo gestor e nova aprovação após alterações |
| Dispêndios | Lançamento, edição, exclusão e validação de valores e datas, com apuração e precisão decimal |
| Governança | Pareceres técnicos vinculados à revisão, alertas, histórico de auditoria, pendências, fechamento e reabertura de dossiês |
| Conclusão do projeto | Rota específica de finalização, condicionada à conclusão das cinco etapas previstas na regra de negócio |
| FORMP&D | Preparação técnica por projeto e anual, consolidação por ano-base e exportação de apoio em JSON, CSV e HTML |
| Consulta cadastral | Validação de CNPJ e consulta via BrasilAPI; não verifica elegibilidade fiscal |

### Regras de negócio relevantes

- Registros financeiros e de dedicação são conferidos em relação ao **ano-base**.
- Valores são preservados com precisão decimal; custos de pessoal e demais dispêndios são tratados separadamente.
- A edição de um timesheet aprovado exige **nova aprovação**.
- O fechamento do dossiê exige pendências resolvidas, validações e parecer favorável para a revisão atual.
- Um dossiê fechado restringe alterações até sua reabertura autorizada.
- Os complementos FORMP&D possuem controle de revisão; edições concorrentes podem retornar **409**.
- Evidências são limitadas a **5 MiB** por arquivo, não podem estar vazias e recebem hash calculado pelo servidor.
- A finalização do projeto utiliza uma ação específica, em vez de permitir definir diretamente o status como concluído.

## Perfis e permissões

| Perfil | Acesso principal |
| --- | --- |
| **Gestor** | Gerencia registros, valida marcos/evidências, aprova horas, emite pareceres, resolve alertas e fecha/reabre dossiês |
| **Analista P&D** | Cadastra e atualiza projetos e registros operacionais, prepara informações e consulta relatórios permitidos |
| **Auditor** | Consulta projetos, marcos, evidências e dedicação, sem edição e sem acesso financeiro |
| **Consultoria especializada** | Consulta projetos e edita somente campos autorizados de enquadramento e complementação técnica, sem dados financeiros |

Todos os perfis podem consultar e atualizar a própria conta. O gestor possui acesso aos logs de auditoria. O middleware `src/Middleware/controleAcesso.js` verifica rotas e filtra dados sensíveis em respostas de perfis restritos.

Rotas protegidas usam:

```http
Authorization: Bearer SEU_TOKEN
```

Respostas comuns: `400` (dados inválidos), `401` (token ausente/inválido), `403` (operação proibida), `404` (recurso não encontrado), `409` (conflito de estado ou revisão).

## Pré-requisitos

- Node.js **22.12+**, dentro da linha 22.x (`.node-version` indica `22`).
- npm e Git.
- Acesso a uma instância PostgreSQL (local ou gerenciada).

## Instalação e execução

```bash
git clone https://github.com/Squad-35-BBTS/Squad35-Backend.git
cd Squad35-Backend
npm ci
```

Crie um arquivo `.env` na raiz, sem versioná-lo:

```env
NODE_ENV=development
PORT=3300
DATABASE_URL="postgresql://USUARIO:SENHA@HOST_POOLER:5432/BANCO?sslmode=require"
DIRECT_URL="postgresql://USUARIO:SENHA@HOST_DIRETO:5432/BANCO?sslmode=require"
JWT_SECRET="SEGREDO_ALEATORIO_DE_PELO_MENOS_32_CARACTERES"
ALLOW_PUBLIC_REGISTRATION=false
CORS_ORIGINS=http://localhost:5173
FRONTEND_URL=http://localhost:5173
```

As URLs exemplificam uma instância gerenciada; em PostgreSQL local, ajuste host, porta e parâmetros. `DATABASE_URL` é usada pelo Prisma Client, enquanto `DIRECT_URL` é utilizada para comandos administrativos/migrations definidos em `prisma.config.ts`. No Neon, normalmente a primeira usa conexão com pooling e a segunda uma conexão direta, **ambas do mesmo banco**. Codifique caracteres especiais de senhas na URL.

Gere uma chave JWT localmente, por exemplo:

```bash
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

### Preparar o banco

```bash
npx prisma validate
npx prisma migrate deploy
npx prisma generate
npx prisma migrate status
```

O schema ativo é `prisma/schema.prisma`, configurado para PostgreSQL. O histórico **ativo** de migrations fica em `prisma/migrations-postgresql`. As pastas `prisma/migrations` e `prisma/mysql` preservam o histórico anterior de MySQL: **não aplique migrations MySQL ao PostgreSQL**. A migração do schema não transfere dados existentes de outro banco.

**Não use `prisma migrate reset` em ambientes compartilhados:** ele descarta dados.

### Usuários de demonstração/desenvolvimento

O seed em `prisma/seed.js` prepara quatro contas predefinidas, cada qual associada a um dos perfis. Para cadastrar contas ainda ausentes, defina senhas fortes no `.env`:

```env
SEED_GESTOR_PASSWORD="SENHA_LOCAL_FORTE"
SEED_ANALISTA_PASSWORD="SENHA_LOCAL_FORTE"
SEED_AUDITOR_PASSWORD="SENHA_LOCAL_FORTE"
SEED_CONSULTORIA_PASSWORD="SENHA_LOCAL_FORTE"
```

Cada senha deve conter pelo menos **10 caracteres** e no máximo **72 bytes**. Execute:

```bash
npx prisma db seed
```

O seed preserva contas existentes, seus perfis e senhas; não reinicializa os dados de projeto. As identidades configuradas para o seed encontram-se no próprio arquivo de código. Não publique senhas nem execute o seed automaticamente em toda inicialização.

### Iniciar a API

```bash
npm run dev
```

Para execução sem recarregamento automático:

```bash
npm start
```

Endereço padrão: `http://localhost:3300`.

O health check público é `GET /health`:

```json
{"status":"ok","servico":"Squad35 Backend"}
```

O health check indica que o servidor responde, **não** que o banco esteja acessível.

## Referência de endpoints

> Os endpoints são relativos à **raiz da API**, sem o prefixo `/api`. O proxy de desenvolvimento do frontend remove esse prefixo quando usado localmente.

| Método | Rota | Finalidade |
| --- | --- | --- |
| `GET` | `/health` | Estado básico do servidor (pública) |
| `POST` | `/auth/login` | Login (pública) |
| `POST` | `/auth/register` | Cadastro público somente se habilitado |
| `POST` | `/auth/recuperar-senha` | Solicitar redefinição |
| `POST` | `/auth/redefinir-senha` | Definir nova senha com token |
| `GET` | `/public/cnpj/:cnpj` | Consulta cadastral via BrasilAPI (pública) |
| `GET` | `/auth/me`, `/auth/permissoes` | Conta e permissões |
| `PUT` | `/auth/me`, `/auth/me/senha` | Atualizar conta/senha |
| `GET` | `/usuarios`, `/auditoria` | Usuários permitidos e auditoria |
| `GET` | `/elegibilidade/dashboard` | Dashboard |
| `GET`, `POST` | `/iniciativas` | Listar/criar projetos |
| `GET`, `PUT`, `DELETE` | `/iniciativas/:id` | Detalhar/editar/excluir projeto |
| `GET` | `/apuracao/financeira` | Apuração financeira |
| `GET` | `/relatorios/mcti` | Prévia interna para apoio |
| `GET` | `/relatorios/formpd?ano_base=2026&formato=json` | Consolidação FORMP&D (formatos: `json`, `csv`, `html`) |
| `GET`, `PUT` | `/relatorios/formpd/:anoBase/preparacao` | Preparação anual |
| `GET`, `PUT` | `/iniciativas/:iniciativaId/formpd` | Complementação por projeto |
| `GET`, `POST` | `/iniciativas/:iniciativaId/marcos` | Marcos |
| `PUT` | `/iniciativas/:iniciativaId/marcos/:marcoId` | Editar marco |
| `POST` | `/iniciativas/:iniciativaId/marcos/:marcoId/validar` | Validar marco |
| `POST` | `/iniciativas/:iniciativaId/marcos/:marcoId/evidencias` | Anexar evidência |
| `GET` | `/evidencias/:evidenciaId/arquivo` | Baixar evidência |
| `POST` | `/evidencias/:evidenciaId/validar` | Validar evidência |
| `GET`, `POST` | `/iniciativas/:iniciativaId/timesheets` | Listar/criar horas |
| `PUT` | `/iniciativas/:iniciativaId/timesheets/:timesheetId` | Editar horas |
| `POST` | `/timesheets/aprovar-lote` | Aprovar horas |
| `GET`, `POST` | `/iniciativas/:iniciativaId/dispendios` | Listar/criar dispêndios |
| `PUT`, `DELETE` | `/iniciativas/:iniciativaId/dispendios/:dispendioId` | Editar/excluir dispêndio |
| `GET`, `POST` | `/iniciativas/:iniciativaId/pareceres` | Pareceres técnicos |
| `GET` | `/alertas` | Consultar alertas |
| `POST` | `/iniciativas/:iniciativaId/alertas` | Criar alerta |
| `POST` | `/alertas/:alertaId/resolver` | Resolver alerta |
| `GET` | `/iniciativas/:iniciativaId/dossie` | Consultar pendências/dossiê |
| `POST` | `/iniciativas/:iniciativaId/dossie/fechar` | Fechar dossiê |
| `POST` | `/iniciativas/:iniciativaId/dossie/reabrir` | Reabrir dossiê |
| `POST` | `/iniciativas/:iniciativaId/finalizar` | Finalizar projeto conforme regras de conclusão |

A permissão de cada operação depende do perfil e do estado do registro. Consulte `src/routes.js` e `src/Middleware/controleAcesso.js` para a definição efetiva das rotas e políticas.

### Exemplo de autenticação

```bash
curl -X POST http://localhost:3300/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"USUARIO_AUTORIZADO","senha":"SENHA_LOCAL"}'
```

Após obter o token, inclua `Authorization: Bearer TOKEN` nas rotas protegidas. Nunca copie tokens reais para documentação, issues ou logs.

## Recuperação de senha por e-mail

O recurso utiliza tokens aleatórios de uso único, armazenados como hash SHA-256, com **validade de 15 minutos**. A configuração exige `FRONTEND_URL` e um remetente autorizado. O envio efetivo requer que o provedor esteja operacional.

Escolha **apenas um** `EMAIL_PROVIDER`:

| Provedor | Variáveis relevantes |
| --- | --- |
| `smtp` (padrão) | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` (ou `EMAIL_FROM`) |
| `resend` | `RESEND_API_KEY`, `EMAIL_FROM` |
| `mailjet` | `MAILJET_API_KEY`, `MAILJET_SECRET_KEY`, `EMAIL_FROM`, `EMAIL_FROM_NAME` (opcional) |
| `brevo` | `BREVO_API_KEY`, `EMAIL_FROM`, `EMAIL_FROM_NAME` (opcional) |

Exemplo para um provedor HTTPS:

```env
EMAIL_PROVIDER=resend
EMAIL_FROM="Equipe <no-reply@DOMINIO_AUTORIZADO>"
RESEND_API_KEY="CHAVE_LOCAL_NAO_VERSIONADA"
```

A URL do frontend deve ser HTTPS em produção. Em planos com restrição de saída SMTP, escolha uma integração HTTPS suportada. A limitação de requisições de recuperação atual funciona **por processo**, não globalmente entre instâncias.

## Estrutura principal

```text
prisma/
  schema.prisma                 # Schema PostgreSQL ativo
  migrations-postgresql/       # Migrations ativas
  migrations/                  # Histórico anterior MySQL
  mysql/                       # Schema MySQL legado
  seed.js                      # Perfis e contas iniciais
src/
  Middleware/                  # Autenticação, autorização, limites
  controllers/                 # Rotas e regras por domínio
  services/                    # Prisma, relatórios, e-mail e FORMP&D
  utils/                       # Valores e regras financeiras
  routes.js                    # Registro de endpoints
  server.js                    # Inicialização do Express
tests/                           # Arquivos de teste existentes
prisma.config.ts                # Configuração Prisma
package.json
```

## Verificação e testes

No `package.json` atual estão disponíveis os scripts:

```bash
npm run dev
npm start
npm run build
npm run db:deploy
```

`npm run build` executa `prisma generate`, e `npm run db:deploy` executa `prisma migrate deploy`.

**Importante:** existem arquivos de teste em `tests/` (inclusive `tests/integration/`), mas **não há scripts `npm test` e `npm run test:integration` configurados no `package.json` atual**. Para integrá-los à rotina do projeto, primeiro configure scripts e dependências necessárias; não presuma que esses comandos funcionam no checkout atual.

Verificações recomendadas em um ambiente de testes isolado: login e permissões, cadastro/edição, ano-base, precisão dos valores, upload e download, reaprovação de horas, pareceres, exportação e fechamento/reabertura/finalização. Não execute operações destrutivas sobre dados reais.

## Publicação

Exemplo de configuração de serviço Node.js no Render:

| Item | Configuração sugerida |
| --- | --- |
| Runtime | Node.js 22.x |
| Build | `npm ci --include=dev && npx prisma generate` |
| Start | `npx prisma migrate deploy && npm start` |
| Health check | `/health` |

Configure no serviço as variáveis `NODE_ENV=production`, `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`, `ALLOW_PUBLIC_REGISTRATION=false`, `CORS_ORIGINS` e `FRONTEND_URL`. Adicione as variáveis do provedor de e-mail somente se o recurso estiver ativado.

`CORS_ORIGINS` aceita origens exatas separadas por vírgula, sem barras finais ou caminhos. Ao mudar a URL do frontend, atualize `CORS_ORIGINS` e `FRONTEND_URL`.

**Segurança:** não versione `.env`, URLs de banco com credenciais, tokens, senhas, dumps, evidências reais ou logs sensíveis. Variáveis públicas do frontend não podem conter segredos. Se uma credencial for exposta, revogue-a e substitua-a imediatamente.

## Limitações e próximos cuidados

- Relatórios e indicadores são **apoio interno**, não uma submissão ou homologação oficial.
- O envio de e-mail depende de provedor configurado e validado no ambiente de destino.
- O controle de frequência de recuperação é local ao processo; múltiplas instâncias requerem mecanismo compartilhado.
- O `/health` não faz teste de conectividade do PostgreSQL.
- A integração ponta a ponta, a acessibilidade e a operação sob carga exigem validações próprias em ambiente controlado.

---

**Projeto acadêmico — Squad 35 | Residência BBTS**  
[Frontend](https://github.com/Squad-35-BBTS/Squad35-Frontend) · [Backend](https://github.com/Squad-35-BBTS/Squad35-Backend)
