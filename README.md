# Igor Mocarzel — Site Institucional

Site institucional de Igor Mocarzel, Terapeuta de Empresários.

**Stack:** Vite + React + TypeScript + Tailwind CSS + shadcn/ui  
**Backend:** Express.js + SQLite (better-sqlite3)  
**Auth:** JWT (8h de validade)

---

## Requisitos

- Node.js >= 18
- npm >= 9

---

## Setup inicial

### 1. Instalar dependências

```bash
npm install
```

### 2. Configurar variáveis de ambiente

```bash
cp .env.example .env
```

Edite o `.env` e preencha:

| Variável | Descrição |
|---|---|
| `VITE_WHATSAPP_NUMBER` | Número do WhatsApp com DDI+DDD (ex: `5518999991234`) |
| `JWT_SECRET` | Chave secreta para JWT (string longa e aleatória) |
| `PORT` | Porta do servidor Express (padrão: `3001`) |

### 3. Criar o banco de dados e popular usuários

```bash
npm run seed
```

Isso cria o arquivo `data/app.db` e insere os usuários padrão:

| Usuário | Senha | Papel |
|---|---|---|
| `FiveStars` | `Webfive%%55` | Editor (acesso total) |
| `IgorMocarzel` | `#1@Usuario` | Viewer (somente leitura) |

---

## Rodando em desenvolvimento

Abra **dois terminais**:

**Terminal 1 — Frontend (Vite, porta 8080):**
```bash
npm run dev
```

**Terminal 2 — Backend (Express, porta 3001):**
```bash
npm run dev:server
```

Ou use o atalho que roda os dois simultaneamente:
```bash
npm run dev:all
```

Acesse:
- Site principal: http://localhost:8080
- Admin: http://localhost:8080/admin/login

---

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o frontend Vite (porta 8080) |
| `npm run dev:server` | Inicia o backend Express (porta 3001) |
| `npm run dev:all` | Inicia frontend e backend simultaneamente |
| `npm run build` | Gera build de produção do frontend |
| `npm run seed` | Popula o banco com usuários iniciais |
| `npm run server` | Inicia o backend em modo produção |

---

## Rotas

### Site público
| Rota | Descrição |
|---|---|
| `/` | Página principal |
| `/artigos` | Listagem de artigos |
| `/artigos/:slug` | Artigo individual |

### Painel admin
| Rota | Descrição |
|---|---|
| `/admin/login` | Login |
| `/admin/editor` | Editor de copys do site |
| `/admin/artigos` | Gerenciamento de artigos |

### API REST (porta 3001)
| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/auth/login` | Login |
| `GET` | `/api/articles` | Artigos ativos (público) |
| `GET` | `/api/articles/:slug` | Artigo por slug (público) |
| `GET` | `/api/articles/admin/all` | Todos os artigos (requer auth) |
| `POST` | `/api/articles` | Criar artigo (editor) |
| `PUT` | `/api/articles/:id` | Editar artigo (editor) |
| `DELETE` | `/api/articles/:id` | Excluir artigo (editor) |
| `GET` | `/api/content` | Conteúdo do site (público) |
| `POST` | `/api/content/bulk` | Salvar copys (editor) |

---

## Estrutura de pastas

```
├── server/                 # Backend Express
│   ├── index.ts            # Entry point
│   ├── db.ts               # Conexão SQLite + criação de tabelas
│   ├── middleware/
│   │   └── auth.ts         # JWT middleware
│   ├── routes/
│   │   ├── auth.ts         # Login
│   │   ├── articles.ts     # CRUD artigos
│   │   └── content.ts      # CRUD conteúdo do site
│   └── scripts/
│       └── seed.ts         # Seed inicial
├── src/
│   ├── contexts/
│   │   └── AuthContext.tsx # Estado de autenticação
│   ├── pages/
│   │   ├── Artigos.tsx     # Lista de artigos
│   │   ├── ArtigoDetalhe.tsx
│   │   └── admin/
│   │       ├── Login.tsx
│   │       ├── AdminLayout.tsx
│   │       ├── Editor.tsx  # Editor de copys
│   │       ├── AdminArtigos.tsx
│   │       └── ProtectedRoute.tsx
│   └── components/
│       ├── WhatsAppButton.tsx  # Botão flutuante
│       ├── ArticlesSection.tsx
│       ├── ContactSection.tsx  # Botão WhatsApp (substituiu formulário)
│       └── Navbar.tsx
├── data/
│   └── app.db              # Banco SQLite (gerado pelo seed)
├── .env                    # Variáveis de ambiente (não commitado)
└── .env.example            # Template de variáveis
```
