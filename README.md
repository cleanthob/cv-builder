# CV Builder

Plataforma web para criação, edição e gerenciamento de currículos profissionais, com editor interativo, geração de documentos PDF e recursos de inteligência artificial.

## 📄 Sobre o projeto

O **CV Builder** é uma aplicação Full Stack desenvolvida para simplificar a criação de currículos profissionais.

A plataforma permite que usuários criem e personalizem seus currículos por meio de uma interface interativa, organizem suas informações profissionais e gerem documentos para utilização em processos seletivos.

O projeto utiliza Next.js, React e TypeScript, combinando recursos de edição de conteúdo, autenticação, persistência de dados e integração com serviços externos.

## ✨ Funcionalidades

- Cadastro e autenticação de usuários.
- Login utilizando Google e GitHub.
- Criação e gerenciamento de currículos.
- Edição de informações profissionais.
- Editor de conteúdo com formatação avançada.
- Organização e personalização de conteúdo.
- Reordenação de elementos por arrastar e soltar.
- Geração de documentos PDF.
- Recursos de inteligência artificial utilizando OpenAI.
- Gerenciamento de dados com banco de dados PostgreSQL.
- Integração com Stripe para pagamentos.
- Interface com suporte a temas.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Next.js 16 | Framework para desenvolvimento Full Stack |
| React 19 | Construção da interface |
| TypeScript | Tipagem estática |
| Tailwind CSS 4 | Estilização |
| Drizzle ORM | Gerenciamento e acesso ao banco de dados |
| Neon PostgreSQL | Banco de dados relacional |
| NextAuth.js | Autenticação de usuários |
| Google OAuth | Autenticação com Google |
| GitHub OAuth | Autenticação com GitHub |
| OpenAI | Integração com inteligência artificial |
| Stripe | Processamento de pagamentos |
| Puppeteer | Automação e geração de documentos PDF |
| Tiptap | Editor de conteúdo rico |
| React Hook Form | Gerenciamento de formulários |
| Zod | Validação de dados |
| TanStack Query | Gerenciamento de dados e requisições |
| Axios | Requisições HTTP |
| Lucide React | Ícones |

## 🏗️ Arquitetura

A aplicação utiliza uma arquitetura baseada no Next.js App Router, com separação entre interface, componentes, serviços e acesso aos dados.

### Principais integrações

- **Autenticação:** gerenciamento de sessões e login social.
- **Banco de dados:** persistência de informações utilizando PostgreSQL e Drizzle ORM.
- **Inteligência artificial:** integração com a API da OpenAI.
- **Documentos:** geração de PDFs utilizando Puppeteer.
- **Pagamentos:** integração com Stripe e processamento de webhooks.

## 📂 Estrutura do projeto

```text
cv-builder/
├── public/
├── src/
├── .vscode/
├── components.json
├── drizzle.config.ts
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── svgr.config.js
└── tsconfig.json
```

## ⚙️ Instalação e execução

### Pré-requisitos

- Node.js
- npm
- Banco de dados PostgreSQL compatível com Neon
- Conta na OpenAI, caso utilize os recursos de IA
- Conta no Stripe, caso utilize os recursos de pagamento

### 1. Clone o repositório

```bash
git clone https://github.com/cleanthob/cv-builder.git
```

### 2. Entre na pasta do projeto

```bash
cd cv-builder
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e configure as credenciais necessárias para o banco de dados, autenticação e serviços externos.

```env
DATABASE_URL="sua_url_do_postgresql"

AUTH_SECRET="sua_chave_secreta"

AUTH_GOOGLE_ID="seu_google_client_id"
AUTH_GOOGLE_SECRET="seu_google_client_secret"

AUTH_GITHUB_ID="seu_github_client_id"
AUTH_GITHUB_SECRET="seu_github_client_secret"

OPENAI_API_KEY="sua_chave_openai"

STRIPE_SECRET_KEY="sua_chave_stripe"
STRIPE_WEBHOOK_SECRET="seu_webhook_secret"
```

As variáveis devem corresponder aos nomes utilizados na configuração da aplicação.

### 4. Instale as dependências

```bash
npm install
```

### 5. Execute a aplicação

```bash
npm run dev
```

A aplicação estará disponível em:

```text
http://localhost:3000
```

## 📦 Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera a versão de produção |
| `npm run start` | Inicia a aplicação em produção |
| `npm run lint` | Executa a análise estática do código |
| `npm run db:studio` | Abre a interface visual do banco de dados |
| `npm run db:push` | Sincroniza o schema com o banco de dados |
| `npm run db:generate` | Gera migrações do Drizzle |
| `npm run db:migrate` | Executa as migrações |
| `npm run stripe:webhook` | Inicia o encaminhamento local de eventos do Stripe |

## 🌐 Demonstração

Acesse a aplicação:

[CV Builder — Aplicação online](https://cv-builder-self-phi.vercel.app/)

## 🎯 Objetivo

O projeto foi desenvolvido para aplicar conhecimentos de desenvolvimento Full Stack, arquitetura de aplicações web, autenticação, modelagem de dados, integração com APIs e geração automatizada de documentos.

Também demonstra a integração de diferentes tecnologias para construir uma solução SaaS voltada à produtividade e ao desenvolvimento profissional.

---

**Desenvolvido por Cleantho Beltrão**

[GitHub](https://github.com/cleanthob) · [LinkedIn](https://www.linkedin.com/in/cleantho-beltrao/)
