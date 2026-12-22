# BUILD_AND_DEPLOY — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Scripts npm (package.json)

| Script | Comando | Finalidade |
| --- | --- | --- |
| `build` | `nest build` | Compila para `dist/` |
| `format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` | Formatação |
| `start` | `nest start` | Executa via CLI |
| `start:dev` | `nest start --watch` | Dev com watch |
| `start:debug` | `nest start --debug --watch` | Dev debug |
| `start:prod` | `node dist/main` | Produção (a partir do build) |
| `lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` | Lint com autofix |
| `test` / `test:watch` / `test:cov` / `test:debug` | Jest | Testes |
| `test:e2e` | `jest --config ./test/jest-e2e.json` | Testes e2e |

## Build

- Compilador: `@nestjs/cli` (`nest build`) + TypeScript (`tsconfig.build.json` estende `tsconfig.json`).
- Saída: `dist/` (há um `dist/` já gerado no diretório, contendo `main.js` e os módulos compilados).
- `nest-cli.json`: `sourceRoot: "src"`, `deleteOutDir: true`.
- Alvo/runtime: Node v24 (`.nvmrc`), `target: ES2023`, módulo `nodenext`.

## Empacotamento Docker

### Dockerfile

```dockerfile
FROM node:24-bookworm-slim
WORKDIR /usr/src/app
ENV NODE_ENV=production
COPY package*.json ./
COPY node_modules ./node_modules
COPY dist ./dist
EXPOSE 3000
ENTRYPOINT ["node", "dist/main.js"]
```

Características observadas:

- **Single-stage**; **não** executa `npm install` nem `npm run build` no build da imagem — copia `node_modules` e `dist` do host.
- Portanto, exige que o host já tenha `node_modules` e `dist` construídos (o build precisa ser feito antes: `npm ci && npm run build`).
- Executa como usuário root (sem `USER`).
- `NODE_ENV=production` fixado na imagem.
- Inclui `node_modules` completo (inclusive devDependencies), pois não faz `--omit=dev`.

### docker-compose.yml

| Item | Valor |
| --- | --- |
| Serviço | `photo-analysis-server` |
| Porta host→container | `9292:3000` |
| `NODE_ENV` | `production` |
| `JWT_SECRET` | `${JWT_SECRET}` |
| `PHOTO_ANALYSIS_URL` | `${PHOTO_ANALYSIS_URL_PROD}` |
| `CORS_ORIGINS` | `${CORS_ORIGINS}` |
| `DATABASE_PATH` | `/usr/src/app/data/db.sqlite` |
| `YOUTUBE_*` | repassadas do ambiente |
| Volume | `./app-data:/usr/src/app/data` (persistência do SQLite) |
| Restart | `unless-stopped` |

### Makefile

```makefile
create:
	docker compose build && docker compose down && docker compose up -d
```

Fluxo de deploy implícito: `npm ci` → `npm run build` → `make create` (build da imagem + compose down/up).

## Fluxo de build/deploy

```mermaid
flowchart LR
    Dev[Desenvolvedor] -->|npm ci| Install[Dependências no host]
    Install -->|npm run build| Dist[dist/ gerado]
    Dist -->|docker compose build| Image[Imagem Docker\nnode_modules + dist copiados]
    Image -->|docker compose up -d| Container[Container :3000 -> host :9292]
    Container --> Volume[(volume ./app-data)]
```

## CI/CD

- **Não foi possível determinar a partir da análise do código** — não existe `.github/workflows` nem pipeline versionado no repositório.
- O histórico de commits (23 commits, mensagens em pt-BR) sugere deploy manual/por imagem.

## Requisitos de ambiente

- Node.js v24 para build local.
- Banco: nenhum serviço externo de banco; usa SQLite (arquivo). Em produção, o arquivo fica em `DATABASE_PATH` (volume `app-data`).
- Serviço externo de análise deve estar acessível em `PHOTO_ANALYSIS_URL` (ex.: webhook n8n `/webhook`, conforme `.env` local).

## Observações de robustez do build

- A cópia de `node_modules` e `dist` do host torna a imagem sensível ao ambiente onde foi construída (binários nativos como `better-sqlite3`/`bcrypt` precisam ser compatíveis com a imagem `bookworm-slim`).
- Sem `.dockerignore` dedicado ao build (a imagem não instala, então não é crítico aqui, mas o `node_modules` do host é copiado inteiro).

## Notas

- Detalhes de infraestrutura de orquestração além do Docker Compose (Kubernetes, registry, rede) não estão no repositório: "Não foi possível determinar a partir da análise do código".
- O arquivo `.env` existe no diretório de trabalho (com valores de dev), mas está no `.gitignore` e **não é versionado**.
