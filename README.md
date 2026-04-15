<div align="center">

# 🏭 LotePIM

### Sistema de Rastreamento de Produção por Lote

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![TypeORM](https://img.shields.io/badge/TypeORM-0.3-FE0803?style=for-the-badge&logo=typeorm&logoColor=white)](https://typeorm.io)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

<br/>

Rastreabilidade completa de lotes industriais — do insumo ao produto final.

Desenvolvido para o **Polo Industrial de Manaus** como parte do Módulo 10 (Full Stack) do programa de capacitação do **INDT**.

</div>

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Arquitetura](#-arquitetura)
- [Modelo de Dados](#-modelo-de-dados)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e Execução](#-instalação-e-execução)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Endpoints da API](#-endpoints-da-api)
- [Perfis de Acesso](#-perfis-de-acesso)
- [Scripts Disponíveis](#-scripts-disponíveis)
- [Estrutura do Projeto](#-estrutura-do-projeto)

---

## 🎯 Sobre o Projeto

O **LotePIM** resolve um problema real e crítico da indústria: a **rastreabilidade de produção por lote**. Quando um defeito é detectado em campo, a empresa precisa responder com precisão cirúrgica: em qual lote o produto foi fabricado, quais insumos foram utilizados, quem operou a linha naquele turno e quais lotes precisam ser investigados.

Sem rastreabilidade digital, esse processo leva **dias**. Com o LotePIM, leva **segundos**.

### O problema

> *Uma reclamação de campo pode levar dias para ser investigada porque a rastreabilidade é feita em papel ou planilha descentralizada.* — Gestor de Qualidade, PIM

### A solução

O sistema digitaliza todo o ciclo de vida de um lote de produção:

1. **Abertura** → Operador registra produto, turno e insumos utilizados
2. **Encerramento** → Produção finalizada, lote disponível para inspeção
3. **Inspeção** → QA registra resultado com laudo técnico
4. **Rastreabilidade** → Consulta instantânea da árvore de insumos ou busca reversa por recall

---

## ✨ Funcionalidades

### 🔐 Autenticação & Autorização
- Login com JWT (token no payload com `id` e `perfil`)
- Rotas protegidas com redirecionamento automático para `/login`
- Senhas armazenadas com hash **bcrypt** (nunca em texto plano)
- 3 perfis de acesso com permissões distintas

### 📊 Dashboard de Produção
- Lotes produzidos no dia com contagem em tempo real
- Taxa de aprovação mensal (aprovados ÷ total inspecionados)
- Lotes aguardando inspeção de qualidade
- Produção total acumulada e atividade em tempo real

### 📦 Gestão de Lotes
- Abertura de lote com geração automática de número único (`LOTE-YYYYMMDD-XXX`)
- Vínculo de múltiplos insumos por lote (nome, código, lote de origem, quantidade)
- Ciclo de vida completo com transições de status controladas
- Filtros por produto, status e período
- Listagem com cards de status coloridos e indicadores visuais

### 🔬 Inspeção de Qualidade
- Registro de resultado: Aprovado, Aprovado com Restrição ou Reprovado
- Campo de descrição de desvio obrigatório para não-aprovados
- Atualização automática do status do lote após inspeção
- Lotes reprovados destacados em vermelho em todas as listagens

### 🔍 Rastreabilidade
- **Direta**: dado um lote, exibe todos os insumos utilizados na produção
- **Reversa**: dado um código de insumo, identifica todos os lotes afetados (funcionalidade de recall)
- Busca inteligente no header com autocomplete

### 🏭 Gestão de Produtos *(Exclusivo Gestor)*
- Catálogo completo com métricas de dashboard (Total, Mais Produzido do Mês)
- Filtros dinâmicos: Todos, Ativos, Inativos, Mais Produzidos, Sem Insumos Padrão
- Gerador inteligente de SKU baseado no nome do produto
- Vínculo de insumos padrão (ManyToMany) para checklist de produção
- **Atualização em tempo real** (polling a cada 10s) com indicador LIVE
- Tooltips explicativos nos cards de métricas

---

## 🏗 Arquitetura

```
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                         │
│              Angular 21 + Tailwind 4                │
│                                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐│
│  │  Login   │ │Dashboard │ │  Lotes / Produtos    ││
│  │          │ │          │ │  Rastreabilidade      ││
│  └──────────┘ └──────────┘ └──────────────────────┘│
│         Signals • RxJS • Reactive Forms             │
│                    :4200                             │
└───────────────────────┬─────────────────────────────┘
                        │ HTTP + JWT
┌───────────────────────┴─────────────────────────────┐
│                     BACKEND                         │
│           Node.js + Express 5 + TypeORM             │
│                                                     │
│  ┌─────────┐ ┌──────────┐ ┌───────────────────────┐│
│  │  Auth   │ │  Guards  │ │  Controllers/Services ││
│  │  JWT    │ │  Roles   │ │  Zod Validation       ││
│  └─────────┘ └──────────┘ └───────────────────────┘│
│                    :3000                             │
└───────────────────────┬─────────────────────────────┘
                        │ TypeORM
┌───────────────────────┴─────────────────────────────┐
│                   PostgreSQL 15                     │
│                  Docker Compose                     │
│                    :5432                             │
└─────────────────────────────────────────────────────┘
```

---

## 🗄 Modelo de Dados

```mermaid
erDiagram
    USUARIO ||--o{ LOTE : opera
    USUARIO ||--o{ INSPECAO_LOTE : inspeciona
    PRODUTO ||--o{ LOTE : produz
    PRODUTO }o--o{ INSUMO : insumos_padrao
    LOTE ||--o{ INSUMO_LOTE : utiliza
    LOTE ||--o| INSPECAO_LOTE : inspecionado

    USUARIO {
        int id PK
        text nome
        text email UK
        text senha_hash
        enum perfil "operador | inspetor | gestor"
        boolean ativo
    }

    PRODUTO {
        int id PK
        text codigo UK
        text nome
        text descricao
        text linha
        text versao
        boolean ativo
        timestamptz criado_em
        timestamptz atualizado_em
    }

    LOTE {
        int id PK
        text numero_lote UK
        int produto_id FK
        date data_producao
        enum turno "manha | tarde | noite"
        int operador_id FK
        int quantidade_prod
        int quantidade_repr
        enum status
        text observacoes
        timestamptz aberto_em
        timestamptz encerrado_em
    }

    INSUMO_LOTE {
        int id PK
        int lote_id FK
        text nome
        text codigo
        text lote_insumo
        float quantidade
    }

    INSPECAO_LOTE {
        int id PK
        int lote_id FK
        int inspetor_id FK
        enum resultado
        text descricao_desvio
        int quantidade_reprovada
        timestamptz data_inspecao
    }

    INSUMO {
        int id PK
        text codigo UK
        text nome
        text unidade_medida
    }
```

### Ciclo de Vida do Lote

```
  ┌──────────────┐     Encerrar      ┌────────────────────┐
  │ em_producao  │ ─────────────────► │ aguardando_inspecao │
  └──────────────┘                    └─────────┬──────────┘
                                                │
                            Inspeção            │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
              ┌──────────┐ ┌────────┐ ┌──────────┐
              │ aprovado │ │aprovado│ │reprovado │
              │          │ │restric.│ │          │
              └──────────┘ └────────┘ └──────────┘
                  (final)    (final)     (final)
```

---

## 🔧 Pré-requisitos

Antes de começar, garanta que possui as ferramentas instaladas:

| Ferramenta | Versão Mínima | Verificação |
|:-----------|:------------:|:------------|
| **Node.js** | `22.x` | `node --version` |
| **npm** | `10.x` | `npm --version` |
| **Docker** | `24.x` | `docker --version` |
| **Docker Compose** | `2.x` | `docker compose version` |
| **Angular CLI** | `21.x` | `ng version` |

> **Nota:** Se não possui o Angular CLI, instale globalmente com `npm install -g @angular/cli`.

---

## 🚀 Instalação e Execução

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/Rastreamento-lotes.git
cd Rastreamento-lotes
```

### 2. Configure o backend

```bash
cd backend

# Instale as dependências
npm install

# Crie o arquivo de variáveis de ambiente
cp .env.example .env
# Edite o .env com suas credenciais (veja seção Variáveis de Ambiente)
```

### 3. Suba o banco de dados

```bash
# Na pasta backend/ — sobe o container PostgreSQL
npm run db:up
```

> O Docker Compose lerá automaticamente o `.env` para configurar usuário, senha e nome do banco.

### 4. Popule o banco com dados iniciais

```bash
# Ainda na pasta backend/
npm run seed
```

Isso criará o **usuário Gestor inicial** com as credenciais definidas no `.env`:

| Campo | Valor Padrão |
|:------|:-------------|
| E-mail | `gestor@lotepim.com` |
| Senha | `senha123` |
| Perfil | `gestor` |

### 5. Inicie o servidor backend

```bash
npm run dev
```

O servidor estará disponível em **`http://localhost:3000`** com hot-reload via `tsx watch`.

### 6. Configure e inicie o frontend

```bash
# Em outro terminal, na raiz do projeto
cd frontend

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
ng serve --open
```

A aplicação abrirá automaticamente em **`http://localhost:4200`**.

---

## 🔐 Variáveis de Ambiente

O arquivo `.env` deve ser criado na pasta `backend/` a partir do template `.env.example`:

```env
# Banco de Dados (usados pelo Docker Compose e pelo TypeORM)
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=sistema_lotes_db

# Autenticação
JWT_SECRET=sua_chave_secreta_aqui    # ⚠️ Altere em produção!

# Servidor
PORT=3000
NODE_ENV=development

# Seed (credenciais do primeiro usuário gestor)
SEED_USER_EMAIL=gestor@lotepim.com
SEED_USER_PASSWORD=senha123
```

> ⚠️ **Nunca commite o `.env` real.** O arquivo já está no `.gitignore`.

---

## 📡 Endpoints da API

Todos os endpoints estão sob o prefixo `/api`. Exceto `/api/auth/login`, todas as rotas exigem o header `Authorization: Bearer <token>`.

### Autenticação
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `POST` | `/api/auth/login` | Autentica e retorna JWT |

### Usuários
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `POST` | `/api/usuarios` | Criar usuário *(Gestor)* |
| `GET` | `/api/usuarios` | Listar usuários |

### Produtos
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `GET` | `/api/produtos` | Listar com filtros (`?ativo=true&search=&sort=mais_produzidos`) |
| `POST` | `/api/produtos` | Criar produto *(Gestor)* |
| `GET` | `/api/produtos/metrics` | Métricas do dashboard de produtos |
| `POST` | `/api/produtos/sku-suggestion` | Gerar SKU automático |
| `GET` | `/api/produtos/categorias` | Categorias existentes |

### Lotes
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `GET` | `/api/lotes` | Listar com filtros (`?produto_id=&status=&dataInicio=&dataFim=`) |
| `POST` | `/api/lotes` | Abrir novo lote *(Operador)* |
| `GET` | `/api/lotes/:id` | Detalhe completo do lote |
| `PATCH` | `/api/lotes/:id/encerrar` | Encerrar produção *(Operador)* |

### Insumos do Lote
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `GET` | `/api/lotes/:loteId/insumos` | Listar insumos do lote |
| `POST` | `/api/lotes/:loteId/insumos` | Vincular insumo ao lote |
| `DELETE` | `/api/lotes/:loteId/insumos/:id` | Remover insumo (apenas em produção) |

### Inspeção de Qualidade
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `POST` | `/api/lotes/:loteId/inspecao` | Registrar inspeção *(Inspetor)* |

### Rastreabilidade
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `GET` | `/api/rastreabilidade/lote/:numero` | Rastreabilidade direta (lote → insumos) |
| `GET` | `/api/rastreabilidade/insumo/:codigo` | Rastreabilidade reversa / recall (insumo → lotes) |

### Métricas do Dashboard
| Método | Rota | Descrição |
|:------:|:-----|:----------|
| `GET` | `/api/metricas/dashboard` | KPIs de produção (lotes do dia, taxa aprovação) |

---

## 👥 Perfis de Acesso

| Perfil | Pode fazer |
|:-------|:-----------|
| **Operador** | Abrir lote, vincular insumos, encerrar produção |
| **Inspetor** | Registrar resultado de inspeção de qualidade |
| **Gestor** | Dashboard, rastreabilidade, gestão de produtos, criar usuários |

---

## 📜 Scripts Disponíveis

### Backend (`cd backend`)

| Script | Comando | Descrição |
|:-------|:--------|:----------|
| `npm run dev` | `tsx watch src/server.ts` | Servidor com hot-reload |
| `npm run seed` | `tsx src/config/seed.ts` | Popula o banco com o gestor inicial |
| `npm run build` | `tsc` | Compila TypeScript para produção |
| `npm start` | `node dist/server.js` | Executa build de produção |
| `npm run db:up` | `docker compose up -d` | Sobe o container PostgreSQL |
| `npm run db:down` | `docker compose down` | Para o container |
| `npm run db:reset` | `docker compose down -v && up -d` | Reseta o banco (apaga todos os dados) |

### Frontend (`cd frontend`)

| Script | Comando | Descrição |
|:-------|:--------|:----------|
| `ng serve` | `ng serve` | Servidor dev na porta 4200 |
| `ng serve -o` | `ng serve --open` | Abre o navegador automaticamente |
| `npm run build` | `ng build` | Build de produção |
| `npm test` | `ng test` | Executa testes unitários |

---

## 📁 Estrutura do Projeto

```
Rastreamento-lotes/
├── backend/
│   ├── docker-compose.yml          # PostgreSQL containerizado
│   ├── .env.example                # Template de variáveis de ambiente
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── server.ts               # Entry point (Express + CORS + TypeORM)
│       ├── config/
│       │   ├── AppDataSource.ts    # Configuração TypeORM + PostgreSQL
│       │   └── seed.ts             # Seed do usuário gestor inicial
│       ├── entities/               # Entidades TypeORM
│       │   ├── Usuario.ts
│       │   ├── Produto.ts
│       │   ├── Lote.ts
│       │   ├── InsumoLote.ts
│       │   ├── Insumo.ts
│       │   └── InspecaoLote.ts
│       ├── dto/                    # Validação com Zod
│       ├── controllers/            # Camada de requisição HTTP
│       ├── services/               # Regras de negócio
│       ├── routes/                 # Definição de rotas
│       ├── middlewares/            # authGuard, errorHandler
│       ├── errors/                 # AppError customizado
│       └── utils/                  # Helpers de autenticação
│
└── frontend/
    ├── package.json
    └── src/
        └── app/
            ├── core/               # AuthService, Interceptors, Guards
            ├── shared/             # Sidebar, Header, Models
            └── features/
                ├── login/          # Tela de autenticação
                ├── dashboard/      # KPIs de produção
                ├── lote/           # CRUD + listagem de lotes
                │   └── pages/
                │       ├── lote-novo/
                │       └── lote-detail/
                ├── produtos/       # Gestão de catálogo (Gestor)
                │   └── pages/
                │       └── produto-novo/
                ├── rastreabilidade/ # Consulta direta e reversa
                └── configuracoes/  # Gestão de usuários
```

---

## 🛠 Stack Técnica

| Camada | Tecnologia | Versão |
|:-------|:-----------|:------:|
| Frontend | Angular | 21 |
| Estilização | Tailwind CSS | 4 |
| State Management | Angular Signals + RxJS | — |
| Backend | Node.js + Express | 22 / 5 |
| ORM | TypeORM | 0.3 |
| Validação | Zod | 4 |
| Banco de Dados | PostgreSQL | 15 |
| Autenticação | JWT + bcrypt | — |
| Container | Docker Compose | 2 |
| Linguagem | TypeScript | 6 (back) / 5.9 (front) |

---

<div align="center">

**LotePIM** · Módulo 10 Full Stack · INDT

*Transformando um processo de recall que levaria dias em uma consulta de segundos.*

</div>
