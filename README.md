<p align="center"><img src="./assets/banner.svg" alt="Petora Vet API — Veterinary Clinic & Petshop" width="100%" /></p>

<div align="center">

# Petora Vet API

**API REST para gestão de clínica veterinária e petshop com autenticação JWT, controle de acesso por perfil (RBAC), Prisma e PostgreSQL.**

[![CI](https://github.com/JorgeBublitz/petora-vet-api/actions/workflows/ci.yml/badge.svg)](https://github.com/JorgeBublitz/petora-vet-api/actions/workflows/ci.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=node.js&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=flat-square&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Zod](https://img.shields.io/badge/Zod-4-3E67B1?style=flat-square&logo=zod&logoColor=white)](https://zod.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-3-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

[Visão Geral](#visão-geral) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Endpoints](#principais-endpoints) · [Segurança](#segurança--qualidade) · [Como Rodar](#como-rodar)

</div>

---

## Visão Geral

A **Petora Vet API** é uma API REST construída com Node.js, Express 5, TypeScript, Prisma e PostgreSQL para o gerenciamento completo de um petshop e clínica veterinária. O sistema centraliza o cadastro de gerentes, veterinários, tutores, pets, consultas veterinárias e agendamentos de serviços (como banho e tosa), aplicando autenticação JWT e permissões por perfil.

## Funcionalidades

- **Autenticação Unificada:** login via JWT (`POST /api/auth/login`) para perfis `GERENTE` e `VETERINARIO` e consulta de perfil autenticado (`GET /api/auth/me`).
- **Controle de Acesso (RBAC):**
  - `GERENTE`: acesso administrativo total (incluindo CRUD de gerentes, cadastro/edição/exclusão de veterinários e exclusão de registros de tutores, pets, consultas e agendamentos).
  - `VETERINARIO`: leitura de equipe e leitura/criação/atualização de tutores, pets, consultas e agendamentos, sem permissão de exclusão destrutiva.
- **Domínio Relacional Completo:** vínculo entre `Tutor` e `Pet` (1:N), histórico de `Consulta` associado a `Pet` e `Veterinario`, e `Agendamento` de serviços vinculado ao `Pet`.
- **Documentação OpenAPI 3.0:** especificação em `src/docs/openapi.yaml` servida via Swagger UI em `/api-docs`.
- **Seed e Graceful Shutdown:** seed inicial em `src/prisma/seed.ts` e encerramento gracioso do servidor HTTP e do Prisma em `SIGINT`/`SIGTERM`.

## Arquitetura

```mermaid
flowchart LR
    Client["Cliente HTTP / Swagger UI"] --> App["Express 5\nHelmet · RateLimit · CORS · no-store"]
    App --> Routes["Routes (/api)\nauthenticate · authorize · validate (Zod)"]
    Routes --> Controllers["Controllers\n(CRUD + Auth)"]
    Controllers --> Services["Services\n(Regras de Negócio + HashUtil)"]
    Services --> Prisma["Prisma ORM"]
    Prisma --> DB[("PostgreSQL")]
```

```text
petora-vet-api/
├── .github/workflows/ci.yml      # Pipeline CI (Postgres 16, migrate diff, typecheck, lint, test, build)
├── prisma/
│   ├── schema.prisma             # Gerente, Veterinario, Tutor, Pet, Consulta, Agendamento
│   └── migrations/               # Migrations SQL versionadas
├── src/
│   ├── config/                   # env.ts e swagger.ts
│   ├── controllers/              # auth, gerente, veterinario, tutor, pet, consulta, agendamento
│   ├── db/                       # prismaClient.ts
│   ├── docs/                     # openapi.yaml
│   ├── middlewares/              # auth.ts (JWT + RBAC), validate.ts (Zod), errorHandler.ts
│   ├── prisma/                   # seed.ts
│   ├── routes/                   # index.routes.ts e rotas por recurso
│   ├── schemas/                  # Schemas Zod por entidade + id.schema.ts
│   ├── services/                 # Regras de negócio e consultas Prisma
│   ├── utils/                    # hash.util.ts (bcrypt)
│   ├── app.ts                    # Middlewares globais, Swagger e errorHandler
│   └── server.ts                 # Bootstrap HTTP e graceful shutdown
├── tests/                        # api.test.ts e helpers.ts (Vitest + Supertest)
├── Dockerfile
└── docker-compose.yml            # PostgreSQL 17 + API
```

## Principais Endpoints

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Público | Health check da API (`{ "status": "ok" }`) |
| `GET` | `/api-docs` | Público | Documentação interativa Swagger UI |
| `POST` | `/api/auth/login` | Público | Autentica gerente ou veterinário e retorna token JWT |
| `GET` | `/api/auth/me` | Autenticado | Retorna dados do usuário logado |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/gerente` e `/api/gerente/:id` | `GERENTE` | Gestão administrativa de gerentes |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/veterinario` e `/api/veterinario/:id` | Leitura: Autenticado · Escrita: `GERENTE` | Gestão da equipe veterinária |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/tutor` e `/api/tutor/:id` | Leitura/Escrita: Autenticado · Delete: `GERENTE` | Gestão de tutores |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/pet` e `/api/pet/:id` | Leitura/Escrita: Autenticado · Delete: `GERENTE` | Gestão de pets |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/consulta` e `/api/consulta/:id` | Leitura/Escrita: Autenticado · Delete: `GERENTE` | Registro e gestão de consultas veterinárias |
| `GET` / `POST` / `PUT` / `DELETE` | `/api/agendamento` e `/api/agendamento/:id` | Leitura/Escrita: Autenticado · Delete: `GERENTE` | Agendamento de serviços (banho, tosa, etc.) |

## Segurança & Qualidade

- **Autenticação JWT (`HS256`):** verificação estrita com `algorithms: ["HS256"]`, validação do payload (`sub` numérico positivo e `tipo` em `GERENTE | VETERINARIO`) e expiração configurável (`JWT_EXPIRES_IN`, padrão `8h`).
- **Rate Limiting:** limite global de `100 req / 15 min` em `/api` e limite dedicado de `10 req / 1 min` em `/api/auth/login`.
- **Hardening HTTP:** `helmet()`, limite de corpo de `100kb`, `Cache-Control: no-store` em `/api` e CORS restrito a `CORS_ORIGIN` em produção.
- **Validação e Criptografia:** senhas com hash `bcrypt` e validação de `body` e `params` com Zod v4.
- **Testes e CI:** testes de integração com Vitest + Supertest (`tests/api.test.ts`) e pipeline GitHub Actions com PostgreSQL 16, `prisma migrate diff`, `typecheck`, `lint`, `test` e `build`.

## Como Rodar

### Com Docker Compose (recomendado)

```bash
docker compose up --build
```

A API sobe em `http://localhost:3000/api` e o Swagger UI em `http://localhost:3000/api-docs`.

### Execução Local

```bash
cp .env.example .env
# Configure DATABASE_URL e JWT_SECRET no arquivo .env

npm install
npm run prisma:generate
npx prisma migrate deploy
npm run prisma:seed   # opcional: popula dados iniciais
npm run dev
```

### Scripts úteis

| Comando | Descrição |
| :--- | :--- |
| `npm run dev` | Inicia o servidor em desenvolvimento (`nodemon` + `ts-node`) |
| `npm test` | Executa os testes automatizados (`vitest run`) |
| `npm run typecheck` | Verifica tipos TypeScript (`tsc --noEmit`) |
| `npm run lint` | Executa ESLint |
| `npm run build` / `npm start` | Compila com `tsc` e executa `dist/server.js` |
| `npm run prisma:seed` | Popula o banco com dados iniciais |

---

Desenvolvido por Jorge Bublitz

