# MODULES — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Mapa de módulos

```mermaid
flowchart TD
    App[AppModule] --> Auth[AuthModule]
    App --> Profile[UserProfileModule]
    App --> Photo[PhotoAnalysisModule]
    App --> Ad[AdAnalysisModule]
    App --> Yt[YoutubeAnalysisModule]
```

`AppModule` (`src/app.module.ts`) importa a configuração global (`ConfigModule`, `LoggerModule`, `TypeOrmModule.forRoot`) e os cinco módulos de domínio abaixo.

## Módulos e responsabilidades

| Módulo | Diretório | Controller(s) | Service(s) | Entidades | Exporta |
| --- | --- | --- | --- | --- | --- |
| `AppModule` | `src/` | `AppController` | `AppService` | — | — |
| `AuthModule` | `src/auth/` | `AuthController` | `AuthService`, `JwtStrategy` | `User`, `UserProfile` | — |
| `UserProfileModule` | `src/user-profile/` | `UserProfileController` | `UserProfileService` | `UserProfile`, `User` | — |
| `PhotoAnalysisModule` | `src/photo-analysis/` | `PhotoAnalysisController` | `PhotoAnalysisService`, `PhotoAnalysisResultService` | `PhotoAnalysisResult` | `PhotoAnalysisService`, `PhotoAnalysisResultService` |
| `AdAnalysisModule` | `src/ad-analysis/` | `AdAnalysisController` | `AdAnalysisService`, `AdAnalysisResultService` | `AdAnalysisComparador`, `AdAnalysisEstrategia`, `AdAnalysisMelhoria` | `AdAnalysisService`, `AdAnalysisResultService` |
| `YoutubeAnalysisModule` | `src/youtube-analysis/` | `YoutubeAnalysisController` | `YoutubeAnalysisService`, `YoutubeAnalysisResultService` | `YoutubeAnalysisResult` | `YoutubeAnalysisService`, `YoutubeAnalysisResultService` |

## Detalhamento por módulo

### AppModule / AppController (`src/app.controller.ts`)

- `GET /` → retorna `"Status: OK"` (health simples, sem dependências). Serviço `AppService.health()`.

### AuthModule (`src/auth/`)

- **Responsabilidade**: cadastro, login e identidade do usuário; emite e valida JWT.
- `AuthController`: `POST /auth/login`, `POST /auth/register`, `POST /auth/profile` (guard), `GET /auth/users`.
- `AuthService`: valida credenciais (`bcrypt.compare`), emite token (`JwtService.sign`), cria usuário (valida e-mail, hasheia senha), lista usuários.
- `JwtStrategy` + `JwtAuthGuard`: extração/validação do Bearer token.
- Entidades `User` e `UserProfile` são registradas aqui via `TypeOrmModule.forFeature([User, UserProfile])`.

### UserProfileModule (`src/user-profile/`)

- **Responsabilidade**: CRUD do perfil complementar do usuário autenticado.
- `UserProfileController`: `POST /user-profiles` (201), `PUT /user-profiles` (200), `GET /user-profiles`. Guard no controller.
- `UserProfileService`: cria/atualiza/busca perfil, converte data `DD/MM/YYYY`, monta `UserProfileResponseDto`.
- DTOs: `CreateUserProfileDto`, `UpdateUserProfileDto`, `UserProfileResponseDto` (class-validator).

### PhotoAnalysisModule (`src/photo-analysis/`)

- **Responsabilidade**: análise de imagem por upload e persistência/listagem de resultados.
- `PhotoAnalysisController`: `POST /photo-analysis/analyze` (multipart `imagem`), `POST /photo-analysis/results`, `GET /photo-analysis/results` (paginado), `GET /photo-analysis/results/:id`.
- `PhotoAnalysisService` → `PhotoAnalysisClient`: envia imagem multipart para `{PHOTO_ANALYSIS_URL}/analise-foto`.
- `PhotoAnalysisResultService`: persiste e consulta `PhotoAnalysisResult`.
- Tipos em `types.ts` (payload externo em pt-BR: `descricao_cena`, `objetos_identificados`, `pessoas`, etc.).

### AdAnalysisModule (`src/ad-analysis/`)

- **Responsabilidade**: análise de anúncio a partir de URL de imagem; salva em 3 entidades por `analysisId`.
- `AdAnalysisController`: `GET /ad-analysis/analyze?image_url=`, `GET /ad-analysis/results`, `GET /ad-analysis/results/:analysisId`. Guard no controller.
- `AdAnalysisService` → `AdAnalysisClient`: chama `{PHOTO_ANALYSIS_URL}/analise-anuncio?image_url=`.
- `AdAnalysisResultService`: valida payload, mapeia dados externos (`snake_case` em pt-BR) para entidades, salva em transação e monta `AdAnalysisExecutionResult`.
- `entities/`: `ad-analysis-comparador.entity.ts`, `ad-analysis-estrategia.entity.ts`, `ad-analysis-melhoria.entity.ts`.

### YoutubeAnalysisModule (`src/youtube-analysis/`)

- **Responsabilidade**: análise de vídeo por URL (scraping de metadados) e ranking por views/likes.
- `YoutubeAnalysisController`: `GET /youtube-analysis/analyze`, `/results` (paginado), `/top-views`, `/top-likes`, `/results/:id`, `DELETE /results/:id`. Guard no controller.
- `YoutubeAnalysisService`: faz fetch da página do vídeo (3 tentativas com backoff), extrai `ytInitialPlayerResponse`, mapeia e valida o resumo, calcula rankings.
- `YoutubeAnalysisResultService`: persiste, pagina, busca por usuário e consulta top por métrica (QueryBuilder com `CAST` para inteiro).

## Dependências entre módulos

- Todos os módulos de análise dependem de autenticação JWT, mas importam apenas o **guard** (`../auth/jwt-auth.guard`), não o `AuthModule` como módulo. O guard depende da `JwtStrategy` registrada no `AuthModule`/Passport global.
- `UserProfileModule` registra `User` e `UserProfile` via `forFeature`, reutilizando a entidade de `auth`.
- Não há dependência direta de serviço entre módulos de análise (acoplamento baixo; cada um exporta serviços para uso futuro, mas nenhum módulo os importa atualmente).

## Notas

- `index.ts` (barrel) existe nos módulos de análise (`photo-analysis`, `ad-analysis`, `youtube-analysis`) exportando tipos, serviços, entidades e clients; `auth` e `user-profile` não têm barrel.
- O número de módulos está bem abaixo do limiar de agrupamento por domínio (regra de escalonamento de 50+ módulos); não foi necessário agrupar.
