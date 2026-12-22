# PATTERNS — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Padrões recorrentes verificados

### 1. Módulo NestJS por domínio (feature module)

Cada domínio é um módulo autônomo com `*.module.ts`, `*.controller.ts`, `*.service.ts`, mais arquivos auxiliares (`*.client.ts`, `*-result.service.ts`, `types.ts`, `entities/`, `dto/`, `index.ts`). O registro de entidades se dá via `TypeOrmModule.forFeature([...])`.

Evidência: `src/photo-analysis/photo-analysis.module.ts`, `src/ad-analysis/ad-analysis.module.ts`, `src/youtube-analysis/youtube-analysis.module.ts`.

### 2. Client adapter para integração externa

Os serviços externos são encapsulados em classes `*Client` (não injetáveis via DI do Nest; instanciadas manualmente no service). O client:

- Recebe opções (baseUrl, path, timeout) com defaults lidos de `process.env`;
- Cria uma instância `axios` própria;
- Faz logging estruturado (`info`/`error`) por operação;
- Normaliza erros em um objeto `{ message, status, details }` e relança `Error` com a propriedade `error`.

```ts
// src/photo-analysis/photo-analysis.client.ts (resumo)
this.axios = axios.create({ baseURL: this.baseUrl, timeout: this.timeoutMs, headers: options.headers });
// ...
catch (err) { const error = { message, status, details }; throw Object.assign(new Error(error.message), { error }); }
```

Evidência: `src/photo-analysis/photo-analysis.client.ts`, `src/ad-analysis/ad-analysis.client.ts`.

### 3. Repository pattern via injeção TypeORM

Serviços de persistência injetam `Repository<Entity>` com `@InjectRepository`. O `AdAnalysisResultService` também injeta `DataSource` para executar transações.

Evidência: `photo-analysis-result.service.ts`, `youtube-analysis-result.service.ts`, `ad-analysis-result.service.ts`.

### 4. Transação atômica para gravação multi-entidade

A análise de anúncio grava as três entidades em uma única transação (`dataSource.transaction`), garantindo consistência entre `comparador`, `estrategia` e `melhoria`.

Evidência: `src/ad-analysis/ad-analysis-result.service.ts` (`saveFromAnalysisResponse`).

### 5. Guard de autenticação (JWT)

`JwtAuthGuard` estende `AuthGuard('jwt')` e é aplicado por controller (`@UseGuards` no nível da classe) ou por handler. A identidade é lida de `req.user` (`{ userId, username }`).

Evidência: `src/auth/jwt-auth.guard.ts`, uso em `ad-analysis.controller.ts`, `user-profile.controller.ts`, `youtube-analysis.controller.ts`, `photo-analysis.controller.ts`.

### 6. Mapeamento entidade → DTO

Serviços expõem métodos `toSummary` / `toExecutionResult` / `buildResponseDto` para converter entidades em objetos de resposta com campos normalizados (camelCase), evitando vazar colunas sensíveis.

Evidência: `youtube-analysis-result.service.ts` (`toSummary`, `toTopVideoSummary`), `ad-analysis-result.service.ts` (`toExecutionResult`), `user-profile.service.ts` (`buildResponseDto`).

### 7. Helpers de normalização de texto

Métodos privados `normalizeText` (trim + nulo se vazio) são usados para tratar strings opcionais vindas de payloads externos.

Evidência: `ad-analysis-result.service.ts`, `youtube-analysis.service.ts`.

### 8. Validação de entrada por pipes e checagem manual

Uso de `ParseIntPipe`, `ParseBoolPipe`, `DefaultValuePipe` para query params, e checagens manuais lançando `HttpException` (paginação, limites, parâmetros obrigatórios).

Evidência: `photo-analysis.controller.ts`, `youtube-analysis.controller.ts`, `ad-analysis.controller.ts`.

### 9. Logging estruturado injetado

`@InjectPinoLogger(Classe.name)` + `PinoLogger` em controllers/services, sempre com objeto de contexto e mensagem.

Evidência: presente em todos os controllers e services principais.

### 10. Barrel exports por módulo

`index.ts` reexporta tipos, client, service e entidades dos módulos de análise.

Evidência: `src/photo-analysis/index.ts`, `src/ad-analysis/index.ts`, `src/youtube-analysis/index.ts`.

### 11. Parser dedicado de JSON embutido no HTML (YouTube)

`extractJsonObjectAfterMarker` implementa um parser de chaves balanceadas respeitando strings/escapes para extrair `ytInitialPlayerResponse` do HTML — padrão específico de scraping.

Evidência: `src/youtube-analysis/youtube-analysis.service.ts`.

## Inconsistências / padrões divergentes observados

| Observação | Evidência |
| --- | --- |
| Imports de módulos do `auth` usam extensão `.js` (`./auth.service.js`), enquanto a maioria dos imports não usa extensão | `src/auth/auth.module.ts` vs `src/photo-analysis/photo-analysis.controller.ts` |
| Paginação validada manualmente e repetida em 4 controllers (código duplicado) | `photo-analysis.controller.ts`, `ad-analysis.controller.ts`, `youtube-analysis.controller.ts` |
| Endpoints de análise por GET realizam efeitos colaterais (gravação), divergindo do padrão REST idempotente | `GET /ad-analysis/analyze`, `GET /youtube-analysis/analyze` |
| Formato de retorno divergente: `GET /photo-analysis/results` retorna subconjunto de campos, `GET /photo-analysis/results/:id` retorna a entidade completa | `photo-analysis.controller.ts` |
| `console.log(date)` residual no serviço de perfil | `src/user-profile/user-profile.service.ts` |

## Notas

- Os padrões acima são os que aparecem de forma recorrente e verificável. Não foi identificado uso de CQRS, event bus, filas, cache ou camada de domínio rica (entidades são anêmicas, com lógica nos serviços).
