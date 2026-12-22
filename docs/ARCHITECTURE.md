# ARCHITECTURE — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Visão geral

A aplicação é um monólito HTTP modular NestJS. Não há frontend nem workers; apenas a API. O ponto de entrada é `src/main.ts`, que cria a aplicação a partir de `AppModule`, registra o logger do `nestjs-pino`, aplica um `ValidationPipe` global e habilita CORS antes de escutar na porta configurada.

```mermaid
flowchart TD
    Client[Cliente HTTP] -->|REST + JWT| Main[main.ts / NestFactory]
    Main --> AppModule[AppModule]
    AppModule --> Auth[AuthModule]
    AppModule --> Profile[UserProfileModule]
    AppModule --> Photo[PhotoAnalysisModule]
    AppModule --> Ad[AdAnalysisModule]
    AppModule --> Yt[YoutubeAnalysisModule]

    Auth --> DB[(SQLite via TypeORM)]
    Profile --> DB
    Photo --> DB
    Ad --> DB
    Yt --> DB

    Photo -->|HTTP multipart| ExtPhoto[Serviço externo de análise - PHOTO_ANALYSIS_URL]
    Ad -->|HTTP GET| ExtAd[Serviço externo de análise - PHOTO_ANALYSIS_URL]
    Yt -->|HTTPS scraping| YouTube[YouTube - página pública do vídeo]
```

## Camadas por módulo

Cada módulo de domínio segue, no geral, a mesma estratificação interna:

```mermaid
flowchart LR
    C[Controller\nrotas + guards + validação de entrada] --> S[Service\norquestração de regra de negócio]
    S --> R[ResultService\npersistência via Repository]
    S --> CL[Client\nintegração HTTP externa]
    R --> Repo[(TypeORM Repository)]
```

- **Controller**: define rotas HTTP, aplica `JwtAuthGuard`, valida parâmetros de entrada (`ParseIntPipe`, `ParseBoolPipe`, validações manuais) e traduz erros para `HttpException`.
- **Service**: orquestra o fluxo (chamada externa, validação de payload, combinação de dados, mapeamento para DTO de resposta).
- **ResultService**: encapsula o acesso ao banco (Repository/`DataSource`), incluindo paginação, transações e mapeamentos entidade→DTO.
- **Client**: encapsula a integração HTTP com serviços externos (`axios`), incluindo timeout, logging estruturado e normalização de erros.

Nem todos os módulos têm todas as camadas: `user-profile` não possui `Client`; `auth` não possui `ResultService` separado (usa `Repository` diretamente no `AuthService`).

## Bootstrap e configuração global

`src/main.ts` e `src/app.module.ts` concentram a configuração transversal:

- `ConfigModule.forRoot({ isGlobal: true })` — variáveis de ambiente disponíveis globalmente.
- `LoggerModule.forRoot(...)` (`nestjs-pino`) — logs HTTP + aplicação, com `genReqId` a partir de `x-request-id` (ou `randomUUID`), `customProps` com `requestId` e `service: 'photo-analysis-server'`, `redact` de `authorization`, `cookie` e `password`. Em desenvolvimento usa `pino-pretty`; em produção, saída JSON.
- `TypeOrmModule.forRoot(...)` — `better-sqlite3`, `autoLoadEntities: true`, `synchronize: true`. Em desenvolvimento usa o arquivo `db.sqlite`; em produção usa `DATABASE_PATH`.
- `ValidationPipe` global com `transform: true` e `enableImplicitConversion: true`.
- CORS habilitado; `origin` vem de `CORS_ORIGINS` (lista separada por vírgula) ou libera tudo quando ausente/`*`. Métodos permitidos: GET, POST, PUT, PATCH, DELETE, OPTIONS; headers `Content-Type` e `Authorization`; `credentials: true`.
- Porta: `process.env.PORT` ou `3000`.

## Fluxos de dados

### Análise de foto (upload)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as PhotoAnalysisController
    participant S as PhotoAnalysisService
    participant CL as PhotoAnalysisClient
    participant Ext as Serviço externo
    participant R as PhotoAnalysisResultService
    participant DB as SQLite

    U->>C: POST /photo-analysis/analyze (multipart "imagem")
    C->>S: analyzeImage(buffer, filename)
    S->>CL: analyzeImage(...)
    CL->>Ext: POST {PHOTO_ANALYSIS_URL}/analise-foto (multipart)
    Ext-->>CL: { analise: {...} }
    CL-->>S: PhotoAnalysisResponseService
    S-->>C: analise
    alt saveResult = true
        C->>R: saveFromAnalysisResponse(userId, analise)
        R->>DB: INSERT photo_analysis_results
    end
    C-->>U: analise (descricao_cena, etc.)
```

### Análise de anúncio (URL de imagem)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as AdAnalysisController
    participant S as AdAnalysisService
    participant CL as AdAnalysisClient
    participant Ext as Serviço externo
    participant R as AdAnalysisResultService
    participant DB as SQLite

    U->>C: GET /ad-analysis/analyze?image_url=...
    C->>S: analyzeByImageUrl(userId, imageUrl)
    S->>CL: analyzeAdByImageUrl(imageUrl)
    CL->>Ext: GET {PHOTO_ANALYSIS_URL}/analise-anuncio?image_url=...
    Ext-->>CL: { comparador, estrategia, melhoria }
    CL-->>S: AdAnalysisResponseService
    S->>R: validateResponseForSave(response)
    alt payload válido
        S->>R: saveFromAnalysisResponse(userId, analysisId, response)
        R->>DB: transação INSERT comparador + estrategia + melhoria
        S-->>C: AdAnalysisExecutionResult
        C-->>U: 200
    else payload inválido
        S-->>C: BadGatewayException (502)
    end
```

### Análise de vídeo do YouTube

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as YoutubeAnalysisController
    participant S as YoutubeAnalysisService
    participant YT as YouTube (HTTPS)
    participant R as YoutubeAnalysisResultService
    participant DB as SQLite

    U->>C: GET /youtube-analysis/analyze?url=...
    C->>C: valida URL (watch/shorts/youtu.be)
    C->>S: analyzeByVideoUrl(userId, url)
    S->>YT: GET página do vídeo (até 3 tentativas, backoff)
    YT-->>S: HTML
    S->>S: extrai ytInitialPlayerResponse (parser de JSON balanceado)
    S->>S: mapToSummary + valida atributos obrigatórios
    alt resumo completo
        S->>R: saveSummary(...)
        R->>DB: INSERT youtube_analysis_results
        S-->>C: YoutubeAnalysisSummary
    else atributo nulo
        S-->>C: UnprocessableEntityException (422)
    end
```

## Fronteiras externas

| Fronteira | Tecnologia | Evidência |
| --- | --- | --- |
| Serviço de análise de foto | HTTP multipart (`axios` + `form-data`), base `PHOTO_ANALYSIS_URL`, path `/analise-foto` | `src/photo-analysis/photo-analysis.client.ts` |
| Serviço de análise de anúncio | HTTP GET (`axios`), base `PHOTO_ANALYSIS_URL`, path `/analise-anuncio` | `src/ad-analysis/ad-analysis.client.ts` |
| YouTube | HTTPS scraping da página do vídeo, `axios` com `https.Agent` configurável | `src/youtube-analysis/youtube-analysis.service.ts` |
| Banco de dados | SQLite via `better-sqlite3` | `src/app.module.ts` |

## Autenticação e autorização

- Login emite JWT (`@nestjs/jwt`) com payload `{ username, sub }` e expiração de `1h`; assinatura com `JWT_SECRET`.
- `JwtStrategy` (`passport-jwt`) extrai o token do header `Authorization: Bearer`.
- `JwtAuthGuard` protege controllers/handlers. `AdAnalysisController`, `UserProfileController` e `YoutubeAnalysisController` aplicam o guard no nível do controller; `PhotoAnalysisController` e os endpoints protegidos de `AuthController` aplicam por handler.
- Autorização é feita por escopo de usuário: consultas de resultados filtram por `userId` extraído do token. Exceção observada: `GET /auth/users` não possui guard (ver [TECH_DEBT.md](./TECH_DEBT.md)).

## Restrições arquiteturais observadas

- Não há camada de migração de banco; o schema é criado/ajustado por `synchronize: true`.
- Não há filtro global de exceções; erros são lançados como `HttpException`/subclasses dentro de controllers e services.
- Não há rate limiting, cache, filas ou processamento assíncrono; as análises são síncronas no request.
- A análise de YouTube depende de *scraping* de HTML público (acoplamento frágil a mudanças do provedor).

## Notas

- Diagramas em Mermaid conforme exigido. Todos os caminhos referenciados são relativos ao repositório.
- A arquitetura descrita reflete o estado do commit `4e6c8f0`.
