# CODEBASE — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Resumo executivo

`photo-analysis-server` é uma API REST construída com **NestJS 11** e **TypeScript** cujo objetivo é oferecer autenticação de usuários (JWT) e execução de análises de mídia. O sistema cobre quatro domínios funcionais: **análise de fotos** (upload de imagem), **análise de anúncios** (a partir de uma URL de imagem), **análise de vídeos do YouTube** (extração de metadados do player a partir da URL) e **perfil de usuário**. Há também autenticação e listagem de usuários.

A persistência usa **TypeORM** sobre **SQLite** (`better-sqlite3`). A observabilidade é feita com **nestjs-pino** (logs estruturados com `requestId` e `service`). As integrações externas (análise de foto e de anúncio) usam **axios** contra um serviço configurável por `PHOTO_ANALYSIS_URL`; a análise do YouTube faz *scraping* da página pública do vídeo. O projeto empacota-se via **Docker/Docker Compose**.

O código é organizado em módulos por domínio, cada um com controller, service, cliente de integração (quando aplicável) e serviço de persistência. O estado atual tem **baixa cobertura de testes** (apenas o controller raiz) e usa `synchronize: true` no TypeORM (sem migrações).

## Sumário

- [Visão geral e índice](#resumo-executivo)
- [Arquitetura](./ARCHITECTURE.md)
- [Tech Stack](./TECH_STACK.md)
- [Modelo de Domínio](./DOMAIN_MODEL.md)
- [Módulos](./MODULES.md)
- [Padrões](./PATTERNS.md)
- [Camada de Dados](./DATA_LAYER.md)
- [Superfície de API](./API_SURFACE.md)
- [Testes](./TESTING.md)
- [Build e Deploy](./BUILD_AND_DEPLOY.md)
- [Dívida Técnica](./TECH_DEBT.md)
- [Convenções](./CONVENTIONS.md)
- [Glossário](./GLOSSARY.md)

## Índice de arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Arquitetura em camadas, fluxos de dados e fronteiras externas |
| [TECH_STACK.md](./TECH_STACK.md) | Stack completa, versões e dependências |
| [DOMAIN_MODEL.md](./DOMAIN_MODEL.md) | Entidades, relacionamentos e regras de negócio |
| [MODULES.md](./MODULES.md) | Mapa de módulos e responsabilidades |
| [PATTERNS.md](./PATTERNS.md) | Padrões recorrentes de código |
| [DATA_LAYER.md](./DATA_LAYER.md) | Persistência, entidades e configuração TypeORM |
| [API_SURFACE.md](./API_SURFACE.md) | Endpoints, autenticação e contratos |
| [TESTING.md](./TESTING.md) | Estratégia e cobertura de testes |
| [BUILD_AND_DEPLOY.md](./BUILD_AND_DEPLOY.md) | Build, scripts, Docker e deploy |
| [TECH_DEBT.md](./TECH_DEBT.md) | Dívidas técnicas e pontos de risco |
| [CONVENTIONS.md](./CONVENTIONS.md) | Convenções e padrões de código |
| [GLOSSARY.md](./GLOSSARY.md) | Termos de domínio |

## Estado do repositório na geração

- Branch: `master`
- Commit curto: `4e6c8f0`
- Total de commits no histórico: 23
- Arquivos TypeScript em `src/`: 43 (~3.326 linhas em `.ts`)
- Arquivos de teste: 1 unitário (`src/app.controller.spec.ts`) + 1 e2e (`test/app.e2e-spec.ts`)
- Banco SQLite (`db.sqlite`) presente no diretório raiz (não versionado)
- Documentação funcional adicional pré-existente em `docs/` (por módulo): `ad-analysis-api.md`, `photo-analysis-results.md`, `pagination-examples.md`, `user-profile-api.md`, `youtube-analysis-api.md`
- Especificações OpenSpec em `openspec/` (capability `youtube-top-videos-ranking`)

## Notas

- Este documento foi gerado a partir da inspeção local de código, configuração e documentação versionada. Fatos não verificáveis no código são marcados como "Não foi possível determinar a partir da análise do código".
- Os documentos funcionais pré-existentes em `docs/` (por módulo) são complementares a este conjunto e não foram removidos.
