# TECH_DEBT — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Resumo

A base de código é pequena e coesa, mas concentra dívidas relevantes em **segurança**, **testes**, **persistência (synchronize)** e **build Docker**. Abaixo, os itens verificados, ordenados por risco.

## Dívidas e riscos verificados

### Alta prioridade

| # | Item | Evidência | Impacto |
| --- | --- | --- | --- |
| 1 | `GET /auth/users` **sem autenticação** expõe a lista de todos os usuários (ids, usernames, timestamps) | `src/auth/auth.controller.ts` (`getUsers` sem `@UseGuards`) | Vazamento de dados / exposição de PII |
| 2 | Cobertura de testes quase nula; único teste cobre `AppController`; e2e desatualizado (espera `Hello World!`) | `src/app.controller.spec.ts`, `test/app.e2e-spec.ts` | Regressões silenciosas em regras críticas |
| 3 | `synchronize: true` em produção | `src/app.module.ts` | Alterações automáticas de schema; sem migrações versionadas; risco de perda de dados |

### Média prioridade

| # | Item | Evidência | Impacto |
| --- | --- | --- | --- |
| 4 | Dockerfile copia `node_modules` e `dist` do host (sem build na imagem), rodando como root e incluindo devDependencies | `Dockerfile` | Build não reprodutível, imagem maior, binários nativos dependentes do host |
| 5 | Endpoints `GET /ad-analysis/analyze` e `GET /youtube-analysis/analyze` têm efeito colateral (grava no banco) | controllers de ad-analysis/youtube-analysis | Semântica REST incorreta; risco de cache/replay de GET causar gravações |
| 6 | Validação de paginação duplicada em 4 controllers | `photo-analysis`, `ad-analysis`, `youtube-analysis` | Divergência futura de regras; manutenção repetitiva |
| 7 | Scraping de HTML do YouTube + parser próprio de `ytInitialPlayerResponse` | `src/youtube-analysis/youtube-analysis.service.ts` | Fragilidade a mudanças do provedor, consent pages, bloqueios (429) |
| 8 | `YOUTUBE_INSECURE_TLS=true` no `.env` de dev | `.env` | Desabilita validação TLS; perigoso se propagado a produção |

### Baixa prioridade

| # | Item | Evidência | Impacto |
| --- | --- | --- | --- |
| 9 | `console.log(date)` residual em produção | `src/user-profile/user-profile.service.ts` (`formatToBrazilianDate`) | Ruído em logs, fora do logger estruturado |
| 10 | Inconsistência de formato de retorno em `GET /photo-analysis/results` (subconjunto) vs `/:id` (entidade completa) | `photo-analysis.controller.ts` | Contrato de resposta inconsistente |
| 11 | Imports com e sem extensão `.js` misturados | `src/auth/auth.module.ts` vs demais | Manutenção/consistência ESM |
| 12 | Mensagens de erro misturam pt-BR e inglês | controllers/serviços | UX/consistência de contrato |
| 13 | Mapeamento de anúncio duplicado entre `AdAnalysisService.analyzeByImageUrl` e `AdAnalysisResultService.toExecutionResult` | `ad-analysis.service.ts`, `ad-analysis-result.service.ts` | Duplicação de lógica de projeção |
| 14 | `ad_analysis_*` sem constraint única de `analysis_id` | entidades de ad-analysis | Possível duplicidade lógica |

## Hotspots de risco (por concentração de lógica/complexidade)

| Arquivo | Linhas (aprox.) | Motivo |
| --- | --- | --- |
| `src/ad-analysis/ad-analysis-result.service.ts` | ~433 | Muitos mapeamentos, transação, validação e paginação combinada |
| `src/youtube-analysis/youtube-analysis.service.ts` | ~440 | Scraping, parser de JSON balanceado, retry/backoff, ranking |
| `src/ad-analysis/ad-analysis.service.ts` | ~95 | Projeção extensa e duplicada |

## Pontos positivos (não-dívida)

- Nenhum `TODO`/`FIXME`/`HACK` encontrado no código (`src`/`test`).
- Logging estruturado consistente com `requestId`.
- Escopo de usuário aplicado na maioria das consultas.
- Módulos de análise com baixo acoplamento entre si.

## Notas

- A ausência de testes e o `synchronize: true` são os riscos mais prováveis de gerar incidentes em produção.
- Não foi possível determinar a partir da análise do código a existência de backup do SQLite, monitoramento de erros ou WAF/proxy à frente da API.
