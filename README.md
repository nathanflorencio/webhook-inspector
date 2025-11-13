# 🔍 Webhook Inspector

Uma ferramenta inteligente com IA para capturar, inspecionar e analisar webhooks em tempo real.

## 📋 Sobre o Projeto

O Webhook Inspector é uma aplicação full-stack moderna que permite capturar e analisar requisições webhook de qualquer serviço. Com integração de IA generativa do Google, a ferramenta oferece análise inteligente dos webhooks recebidos, facilitando o desenvolvimento e debug de integrações.

### ✨ Funcionalidades

- 🎯 **Captura Universal**: Aceita webhooks em qualquer endpoint `/capture/*` com todos os métodos HTTP
- 🤖 **Análise com IA**: Geração inteligente de handlers e análise de payloads usando Google Generative AI
- 📊 **Interface Moderna**: Dashboard intuitivo para visualizar e gerenciar webhooks capturados
- 🔍 **Inspeção Detalhada**: Visualização completa de headers, body, método, IP e metadados
- 💾 **Persistência**: Armazenamento de todos os webhooks recebidos em PostgreSQL
- 🎨 **Syntax Highlighting**: Visualização de código com syntax highlighting via Shiki

## 🛠️ Tecnologias

### Backend
- **Fastify** - Framework web de alta performance
- **TypeScript** - Tipagem estática
- **Drizzle ORM** - ORM moderno e type-safe
- **PostgreSQL** - Banco de dados relacional
- **Google Generative AI** - Análise inteligente com IA
- **Zod** - Validação de schemas

### Frontend
- **React 19** - Biblioteca UI
- **Vite** - Build tool e dev server
- **TanStack Router** - Roteamento type-safe
- **TanStack Query** - Gerenciamento de estado assíncrono
- **Tailwind CSS** - Framework CSS utilitário
- **Radix UI** - Componentes acessíveis
- **Shiki** - Syntax highlighting

## 📦 Pré-requisitos

- **Node.js** (versão 18 ou superior)
- **pnpm** (gerenciador de pacotes)
- **Docker** e **Docker Compose** (para o banco de dados)
- **Chave API do Google Generative AI** ([obter aqui](https://ai.google.dev/))

## 🚀 Instalação e Configuração

### 1. Instalar Dependências

Na raiz do projeto, instale todas as dependências:

```bash
pnpm install
```

### 2. Configurar o Backend

#### 2.1. Subir o Banco de Dados

Entre na pasta `api` e suba o container PostgreSQL:

```bash
cd api
docker-compose up -d
```

#### 2.2. Configurar Variáveis de Ambiente

Crie um arquivo `.env` na pasta `api` baseado no `.env.example`:

```env
NODE_ENV=development
PORT=3333
DATABASE_URL=postgresql://docker:docker@localhost:5432/webhooks
GOOGLE_GENERATIVE_AI_API_KEY=sua_chave_aqui
```

> 📌 **Importante**: Obtenha sua chave da API do Google Generative AI em https://ai.google.dev/

#### 2.3. Executar Migrações do Banco

Execute os comandos na seguinte ordem:

```bash
# Gerar migrações
pnpm run db:generate

# Aplicar migrações
pnpm run db:migrate

# (Opcional) Popular o banco com dados de exemplo
pnpm run db:seed
```

#### 2.4. Iniciar o Servidor Backend

```bash
pnpm run dev
```

O backend estará disponível em `http://localhost:3333`

### 3. Configurar o Frontend

#### 3.1. Iniciar em Modo de Desenvolvimento

Em outro terminal, entre na pasta `web` e inicie o servidor de desenvolvimento:

```bash
cd web
pnpm run dev
```

#### 3.2. Ou Usar Versão de Produção

Alternativamente, você pode gerar e servir a versão de produção:

```bash
# Gerar build de produção
pnpm run build

# Servir build
pnpm run preview
```

## 📡 Uso

### Capturando Webhooks

Com a aplicação rodando, qualquer requisição enviada para o endpoint de captura será armazenada:

```bash
# Endpoint de captura
POST http://localhost:3333/capture/*
```

**Exemplos:**

```bash
# POST com JSON
curl -X POST http://localhost:3333/capture/meu-webhook \
  -H "Content-Type: application/json" \
  -d '{"evento": "pagamento", "valor": 100}'

# GET com query params
curl http://localhost:3333/capture/notificacao?status=sucesso

# PUT, DELETE, PATCH... todos os métodos são aceitos!
curl -X PUT http://localhost:3333/capture/atualizar \
  -H "Content-Type: application/json" \
  -d '{"id": 123, "status": "ativo"}'
```

### Visualizando Webhooks

Acesse a interface web para visualizar todos os webhooks capturados, com:
- Lista completa de requisições recebidas
- Detalhes de cada webhook (headers, body, método, IP)
- Análise inteligente com IA
- Geração automática de handlers

## 📂 Estrutura do Projeto

```
webhook-inspector/
├── api/                          # Backend (Fastify + TypeScript)
│   ├── src/
│   │   ├── db/                   # Configuração do banco de dados
│   │   │   ├── schema/           # Schemas Drizzle
│   │   │   ├── migrations/       # Migrações do banco
│   │   │   └── seed.ts           # Seed de dados
│   │   ├── routes/               # Rotas da API
│   │   │   ├── capture-webhook.ts
│   │   │   ├── list-webhooks.ts
│   │   │   ├── get-webhook.ts
│   │   │   ├── delete-webhook.ts
│   │   │   └── generate-handler.ts
│   │   ├── env.ts                # Validação de env vars
│   │   └── server.ts             # Configuração do servidor
│   ├── docker-compose.yml        # PostgreSQL container
│   └── package.json
│
├── web/                          # Frontend (React + Vite)
│   ├── src/
│   │   ├── components/           # Componentes React
│   │   ├── routes/               # Rotas TanStack Router
│   │   ├── http/                 # Schemas e API client
│   │   └── main.tsx              # Entry point
│   └── package.json
│
└── README.md
```

## 🔧 Scripts Disponíveis

### Backend (pasta `api`)

```bash
pnpm run dev          # Inicia servidor em modo desenvolvimento
pnpm run start        # Inicia servidor em produção
pnpm run format       # Formata código com Biome
pnpm run db:generate  # Gera migrações
pnpm run db:migrate   # Aplica migrações
pnpm run db:studio    # Abre Drizzle Studio
pnpm run db:seed      # Popula banco com dados
```

### Frontend (pasta `web`)

```bash
pnpm run dev          # Inicia servidor de desenvolvimento
pnpm run build        # Gera build de produção
pnpm run preview      # Preview da build de produção
pnpm run format       # Formata código com Biome
```

## 🌐 Endpoints da API

- `POST/GET/PUT/DELETE/PATCH/etc. /capture/*` - Captura webhook
- `GET /webhooks` - Lista todos os webhooks
- `GET /webhooks/:id` - Obtém detalhes de um webhook
- `DELETE /webhooks/:id` - Remove um webhook
- `POST /webhooks/:id/generate-handler` - Gera handler com IA

## 🐳 Docker

O projeto utiliza Docker apenas para o banco de dados PostgreSQL. O arquivo `docker-compose.yml` está configurado com:

- **Image**: PostgreSQL 17
- **Porta**: 5432
- **Usuário**: docker
- **Senha**: docker
- **Database**: webhooks

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abrir um Pull Request

## 📝 Licença

Este projeto é open source e está disponível sob a licença ISC.

---

<div align="center">
  Desenvolvido com ❤️ usando TypeScript, React e Fastify
</div>

