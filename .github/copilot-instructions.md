<!-- START-CODEBASE-CONTEXT-MAPPER -->
# photo-analysis-server — Copilot Instructions

> Generated: 2026-12-22 | Repo: photo-analysis-server | Branch: master

## Project Overview
API REST em NestJS 11 + TypeScript para autenticação de usuários (JWT) e análises de mídia (fotos, anúncios e vídeos do YouTube), com persistência em SQLite via TypeORM e logs estruturados com nestjs-pino. Integra-se a um serviço externo de análise (axios) e faz scraping da página pública do YouTube.

## How This Project Is Organized

When working on this codebase, consult the following context files before
making changes. They contain the authoritative description of how the system
is structured and why.

- [CODEBASE.md](./docs/CODEBASE.md) — Project overview and navigation index
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Architecture, layers, and data flows
- [TECH_STACK.md](./docs/TECH_STACK.md) — Complete technology stack
- [DOMAIN_MODEL.md](./docs/DOMAIN_MODEL.md) — Domain entities and business rules
- [MODULES.md](./docs/MODULES.md) — Module map and responsibilities
- [PATTERNS.md](./docs/PATTERNS.md) — Recurring code patterns
- [DATA_LAYER.md](./docs/DATA_LAYER.md) — Data layer and persistence
- [API_SURFACE.md](./docs/API_SURFACE.md) — API surface (endpoints, contracts)
- [TESTING.md](./docs/TESTING.md) — Testing strategy and coverage
- [BUILD_AND_DEPLOY.md](./docs/BUILD_AND_DEPLOY.md) — Build, CI/CD, and deploy
- [TECH_DEBT.md](./docs/TECH_DEBT.md) — Known technical debt
- [CONVENTIONS.md](./docs/CONVENTIONS.md) — Code conventions and standards
- [GLOSSARY.md](./docs/GLOSSARY.md) — Domain terminology glossary

Complementary context sources beyond the codebase docs:

- Documentação funcional por módulo em `docs/`: `photo-analysis-results.md`, `pagination-examples.md`, `user-profile-api.md`, `ad-analysis-api.md`, `youtube-analysis-api.md`.
- Especificações de mudança em `openspec/` (capability `youtube-top-videos-ranking`; config em `openspec/config.yaml`).
- Configuração de deploy em `Dockerfile`, `docker-compose.yml` e `Makefile` na raiz do repositório.

## Key Conventions
- Organize código em módulos NestJS por domínio (`*.module.ts`, `*.controller.ts`, `*.service.ts`, `*-result.service.ts`, `*.client.ts`, `types.ts`, `entities/`, `dto/`, `index.ts`).
- Encapsule integrações externas em classes `*Client` (axios) e persistência em `*ResultService` (Repository/DataSource).
- Aplique `JwtAuthGuard` por controller ou handler e sempre filtre consultas pelo `userId` de `req.user`.
- Use `@InjectPinoLogger(Classe.name)` com `PinoLogger` e logging estruturado por objeto de contexto.
- Valide entradas com pipes do Nest (`ParseIntPipe`, `ParseBoolPipe`, `DefaultValuePipe`) e DTOs com `class-validator`.
- Mapeie entidades para DTOs de resposta em `camelCase` (payloads externos vêm em `snake_case`/pt-BR); nunca exponha `password`.
- Use o contrato de paginação `{ data, total, page, limit, totalPages }`.
- Siga Prettier (`singleQuote`, `trailingComma: all`) e ESLint flat config (`typescript-eslint` type-checked).

## Tech Stack Summary
Node.js 24 + TypeScript 5.7 + NestJS 11 + TypeORM 0.3 (SQLite/better-sqlite3), com nestjs-pino, axios, @nestjs/jwt + passport-jwt, class-validator, Jest e Docker/Docker Compose.

## Entry Points
- `src/main.ts` — bootstrap NestFactory, ValidationPipe global, CORS e `listen(PORT || 3000)`.
- `src/app.module.ts` — módulo raiz (ConfigModule, LoggerModule/pino, TypeOrmModule, e os módulos Auth, UserProfile, PhotoAnalysis, AdAnalysis, YoutubeAnalysis).
- `GET /` — health simples ("Status: OK") em `AppController`.
- Rotas principais: `/auth/*`, `/user-profiles`, `/photo-analysis/*`, `/ad-analysis/*`, `/youtube-analysis/*`.

## Important Constraints
- Não há migrações: o schema é gerado por `synchronize: true` no TypeORM — mudanças de entidade alteram o SQLite automaticamente.
- Toda consulta de resultado deve ser filtrada por `userId` (isolamento por usuário); atenção ao endpoint `GET /auth/users`, que está sem guard.
- Endpoints de análise por `GET` gravam no banco (efeito colateral) — mantenha compatibilidade de contrato.
- A análise de YouTube depende de scraping de `ytInitialPlayerResponse` (frágil a mudanças/consent/429) e de flags de TLS (`YOUTUBE_INSECURE_TLS`, `YOUTUBE_CA_CERT_PATH`).
- A imagem Docker copia `node_modules` e `dist` do host (sem build na imagem); o build deve ser feito antes (`npm ci && npm run build`).
- Autenticação JWT expira em 1h; segredo em `JWT_SECRET`.
<!-- END-CODEBASE-CONTEXT-MAPPER -->
