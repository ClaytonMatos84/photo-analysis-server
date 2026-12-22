# TECH_STACK — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Resumo

**Node.js + TypeScript + NestJS 11 + TypeORM (SQLite/better-sqlite3)**, com logs estruturados via `nestjs-pino`, integrações HTTP via `axios`, autenticação JWT (`@nestjs/jwt` + `passport-jwt`), testes com Jest e empacotamento em Docker.

## Runtime e linguagem

| Item | Versão/Config | Evidência |
| --- | --- | --- |
| Node.js | v24 (`.nvmrc` = `v24`; Dockerfile usa `node:24-bookworm-slim`) | `.nvmrc`, `Dockerfile` |
| TypeScript | `^5.7.3` | `package.json` |
| Módulo TS | `nodenext` / `moduleResolution: nodenext` | `tsconfig.json` |
| Target | `ES2023` | `tsconfig.json` |
| Gerenciador | npm (`package-lock.json` presente) | raiz do projeto |

## Dependências de produção (package.json)

| Pacote | Versão | Uso observado |
| --- | --- | --- |
| `@nestjs/common` | `^11.0.1` | Decorators, pipes, exceptions |
| `@nestjs/core` | `^11.0.1` | Bootstrap Nest |
| `@nestjs/platform-express` | `^11.0.1` | `FileInterceptor` (upload), Express |
| `@nestjs/config` | `^4.0.2` | Variáveis de ambiente (`ConfigModule`) |
| `@nestjs/jwt` | `^11.0.2` | Emissão de JWT |
| `@nestjs/passport` | `^11.0.5` | `PassportStrategy`, `AuthGuard` |
| `@nestjs/typeorm` | `^11.0.0` | Integração TypeORM (`forRoot`, `forFeature`, `InjectRepository`) |
| `typeorm` | `^0.3.6` | ORM, entidades, `DataSource`, QueryBuilder |
| `better-sqlite3` | `^12.9.0` | Driver SQLite síncrono |
| `nestjs-pino` | `^4.5.0` | Logger estruturado (`LoggerModule`, `PinoLogger`) |
| `pino` | `^10.1.0` | Engine de log |
| `pino-http` | `^11.0.0` | Log HTTP |
| `pino-pretty` | `^13.1.3` | Formatação legível em dev |
| `axios` | `^1.13.2` | Cliente HTTP (integrações externas) |
| `form-data` | `^4.0.5` | Multipart para o serviço de análise de foto |
| `bcrypt` | `^6.0.0` | Hash de senha |
| `passport` | `^0.7.0` | Middleware de autenticação |
| `passport-jwt` | `^4.0.1` | Estratégia JWT |
| `class-validator` | `^0.14.3` | Validação de DTOs |
| `class-transformer` | `^0.5.1` | Transformação de DTOs |
| `moment` | `^2.30.1` | Formatação de data (perfil) |
| `reflect-metadata` | `^0.2.2` | Metadados de decorators |
| `rxjs` | `^7.8.1` | Dependência do ecossistema Nest |

## Dependências de desenvolvimento

| Pacote | Versão | Uso |
| --- | --- | --- |
| `@nestjs/cli` | `^11.0.0` | `nest build`, `nest start` |
| `@nestjs/testing` | `^11.0.1` | Módulo de testes |
| `jest` | `^30.0.0` | Runner de testes |
| `ts-jest` | `^29.2.5` | Transform TS para Jest |
| `supertest` | `^7.0.0` | Testes e2e HTTP |
| `ts-node` | `^10.9.2` | Execução TS |
| `typescript` | `^5.7.3` | Compilador |
| `eslint` | `^9.18.0` | Lint (flat config) |
| `typescript-eslint` | `^8.20.0` | Regras TS |
| `prettier` | `^3.4.2` | Formatação |
| `@types/*` | várias | Tipos (`node`, `express`, `jest`, `bcrypt`, `moment`, `supertest`) |

## Infraestrutura

| Item | Evidência |
| --- | --- |
| Docker (`node:24-bookworm-slim`) | `Dockerfile` |
| Docker Compose (porta host `9292` → container `3000`, volume `./app-data`) | `docker-compose.yml` |
| Makefile (`create` → `docker compose build && down && up -d`) | `Makefile` |
| CI/CD | **Não foi possível determinar a partir da análise do código** — não há `.github/workflows` nem pipeline versionado |

## Variáveis de ambiente (observadas)

| Variável | Papel | Origem |
| --- | --- | --- |
| `PORT` | Porta HTTP (default 3000) | `src/main.ts` |
| `JWT_SECRET` | Segredo de assinatura do JWT | `src/auth/*` |
| `PHOTO_ANALYSIS_URL` | Base do serviço externo de análise (foto e anúncio) | `src/photo-analysis/*`, `src/ad-analysis/*` |
| `AD_ANALYSIS_TIMEOUT_MS` | Timeout da análise de anúncio (default 120000) | `src/ad-analysis/ad-analysis.client.ts` |
| `CORS_ORIGINS` | Origens permitidas (vírgula ou `*`) | `src/main.ts` |
| `LOG_LEVEL` | Nível de log | `src/app.module.ts` |
| `NODE_ENV` | Ambiente (afeta log, DB path) | `src/app.module.ts` |
| `DATABASE_PATH` | Caminho do SQLite em produção | `src/app.module.ts` |
| `YOUTUBE_FETCH_TIMEOUT_MS` | Timeout do fetch do YouTube (default 30000) | `src/youtube-analysis/youtube-analysis.service.ts` |
| `YOUTUBE_CA_CERT_PATH` | CA custom para HTTPS do YouTube | `src/youtube-analysis/youtube-analysis.service.ts` |
| `YOUTUBE_INSECURE_TLS` | Desabilita validação TLS (`true`) | `src/youtube-analysis/youtube-analysis.service.ts` |
| `PHOTO_ANALYSIS_URL_PROD` | Base do serviço externo em Docker Compose | `docker-compose.yml`, `.env` |

## Notas

- As versões acima são as declaradas em `package.json`. As versões resolvidas podem diferir dentro do range semver; consulte `package-lock.json` para valores exatos.
- `better-sqlite3` é síncrono; combinado a `synchronize: true`, indica ambiente de baixa escala/persistência simples.
