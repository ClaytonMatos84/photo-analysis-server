# TESTING — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Estratégia de testes observada

O projeto usa **Jest** (`jest` ^30 + `ts-jest`) com duas configurações:

- **Unitários**: configurada no bloco `jest` do `package.json` — `rootDir: "src"`, `testRegex: ".*\\.spec\\.ts$"`, `testEnvironment: "node"`, coverage em `../coverage`. Executados por `npm run test` / `test:cov` / `test:watch`.
- **E2E**: configurada em `test/jest-e2e.json` — `rootDir: "."`, `testRegex: ".e2e-spec.ts$"`. Executados por `npm run test:e2e`.

## Inventário de testes

| Arquivo | Tipo | Conteúdo | Situação |
| --- | --- | --- | --- |
| `src/app.controller.spec.ts` | Unitário | Testa `AppController.health()` retornando `"Status: OK"` | Válido |
| `test/app.e2e-spec.ts` | E2E | `GET /` esperando `'Hello World!'` | **Desatualizado/incorreto** |

### Observação sobre o e2e

O teste e2e espera a resposta `'Hello World!'`, mas o endpoint `GET /` real retorna `"Status: OK"` (`src/app.service.ts`). Portanto, esse teste **falharia** caso executado. Também importa `AppModule`, que inicializa o TypeORM/SQLite e o logger.

## Cobertura por módulo

| Módulo | Testes |
| --- | --- |
| App (health) | 1 teste unitário |
| auth | Nenhum |
| user-profile | Nenhum |
| photo-analysis | Nenhum |
| ad-analysis | Nenhum |
| youtube-analysis | Nenhum |

**Não há testes** para serviços de negócio, clients de integração, controllers de análise, guards, DTOs, mapeamentos ou persistência.

## Ferramental disponível (não utilizado amplamente)

- `@nestjs/testing` (`Test.createTestingModule`) — usado apenas no spec do App e no e2e.
- `supertest` — usado no e2e.
- `ts-jest` — transform.
- Cobertura: `collectCoverageFrom: ["**/*.(t|j)s"]` — abrangeria toda a `src`, mas a base de testes é mínima.

## Scripts de teste (`package.json`)

| Script | Comando |
| --- | --- |
| `test` | `jest` |
| `test:watch` | `jest --watch` |
| `test:cov` | `jest --coverage` |
| `test:debug` | `node --inspect-brk ... jest --runInBand` |
| `test:e2e` | `jest --config ./test/jest-e2e.json` |

## Recomendações (evidenciadas pela lacuna)

- Corrigir o e2e para refletir `"Status: OK"` (ou alinhar o endpoint).
- Adicionar testes de unidade para: `AuthService.createUser` (regex de e-mail, hash), `AdAnalysisResultService.validateResponseForSave` (regra de payload mínimo), `YoutubeAnalysisService` (validação de URL, `normalizeRankingLimit`, parser de `ytInitialPlayerResponse`), paginação dos serviços de resultado.
- Cobrir autorização por escopo de usuário (acesso a resultado de outro usuário deve retornar 403/404).

## Notas

- A afirmação de que o e2e falharia é baseada na comparação entre o teste e `AppService.health()`; não foi executada a suíte nesta geração.
- Não foi possível determinar a partir da análise do código a cobertura percentual real (dependente de execução de `npm run test:cov`).
