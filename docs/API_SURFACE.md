# API_SURFACE — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Visão geral

API REST sob o prefixo padrão (sem prefixo global). Base local: `http://localhost:3000`. Todos os endpoints de análise e perfil exigem JWT `Authorization: Bearer <token>`, com exceção dos endpoints públicos de autenticação e do health.

## Endpoints

| Método | Rota | Auth | Entrada | Saída | Evidência |
| --- | --- | --- | --- | --- | --- |
| GET | `/` | Não | — | `"Status: OK"` (texto) | `app.controller.ts` |
| POST | `/auth/register` | Não | `{ username, password }` | `{ userId, username }` | `auth.controller.ts` |
| POST | `/auth/login` | Não | `{ username, password }` | `{ access_token }` (200) | `auth.controller.ts` |
| POST | `/auth/profile` | JWT | — | `{ userId, username }` | `auth.controller.ts` |
| GET | `/auth/users` | **Não** | — | `Array<{ id, username, createdAt, updatedAt }>` | `auth.controller.ts` |
| POST | `/user-profiles` | JWT | `CreateUserProfileDto` | `UserProfileResponseDto` (201) | `user-profile.controller.ts` |
| PUT | `/user-profiles` | JWT | `UpdateUserProfileDto` | `UserProfileResponseDto` (200) | `user-profile.controller.ts` |
| GET | `/user-profiles` | JWT | — | `UserProfileResponseDto` | `user-profile.controller.ts` |
| POST | `/photo-analysis/analyze` | JWT | multipart `imagem` + query `saveResult?` | `PhotoAnalysisResponse` (`analise`) | `photo-analysis.controller.ts` |
| POST | `/photo-analysis/results` | JWT | `{ description, location?, style?, feeling? }` | `PhotoAnalysisResult` | `photo-analysis.controller.ts` |
| GET | `/photo-analysis/results` | JWT | query `page`, `limit` | `PaginatedAnalysisResultsDto` | `photo-analysis.controller.ts` |
| GET | `/photo-analysis/results/:id` | JWT | param `id` | `PhotoAnalysisResult` (completo) | `photo-analysis.controller.ts` |
| GET | `/ad-analysis/analyze` | JWT | query `image_url` | `AdAnalysisExecutionResult` | `ad-analysis.controller.ts` |
| GET | `/ad-analysis/results` | JWT | query `page`, `limit` | `PaginatedAdAnalysisResultsDto` | `ad-analysis.controller.ts` |
| GET | `/ad-analysis/results/:analysisId` | JWT | param `analysisId` | `AdAnalysisExecutionResult` | `ad-analysis.controller.ts` |
| GET | `/youtube-analysis/analyze` | JWT | query `url` | `YoutubeAnalysisSummary` | `youtube-analysis.controller.ts` |
| GET | `/youtube-analysis/results` | JWT | query `page`, `limit` | `PaginatedYoutubeAnalysisResultsDto` | `youtube-analysis.controller.ts` |
| GET | `/youtube-analysis/top-views` | JWT | query `limit?` | `YoutubeTopVideosRankingResponseDto` | `youtube-analysis.controller.ts` |
| GET | `/youtube-analysis/top-likes` | JWT | query `limit?` | `YoutubeTopVideosRankingResponseDto` | `youtube-analysis.controller.ts` |
| GET | `/youtube-analysis/results/:id` | JWT | param `id` | `YoutubeAnalysisSummary` | `youtube-analysis.controller.ts` |
| DELETE | `/youtube-analysis/results/:id` | JWT | param `id` | vazio (204) | `youtube-analysis.controller.ts` |

## Detalhes de contratos relevantes

### Autenticação

- **Registro**: `username` deve casar com regex de e-mail (`^[^@\s]+@[^@\s]+\.[^@\s]+$`); senha sem regra mínima explícita no código. Erros: 400 "O username deve ser um email válido." / "Usuário já cadastrado.".
- **Login**: retorna `{ access_token }` (HTTP 200). Erro: 401 "Usuário ou senha inválidos".
- **Perfil (auth)**: `POST /auth/profile` retorna o payload do token (`{ userId, username }`).
- **GET /auth/users**: lista todos os usuários sem guard — ver risco em [TECH_DEBT.md](./TECH_DEBT.md).

### Perfil de usuário

- Corpo: `name?`, `birthDate?` (string `DD/MM/YYYY`), `address?`, `profession?`.
- Resposta: `{ id, username, name?, birthDate?, address?, profession? }`.
- `GET /user-profiles` retorna perfil (ou dados vazios do usuário se não houver perfil) — não lança 404 quando o perfil não existe, mas lança 404 se o usuário não existir.

### Photo Analysis

- `analyze`: campo multipart `imagem`; query `saveResult` (bool, default `true`) controla persistência automática. Sem arquivo → 400 "Arquivo não enviado". Serviço externo sem resultado → 500 "Falha na análise da imagem".
- `results` (lista): valida `page >= 1` (400 "Page must be greater than 0") e `limit` 1..100 (400 "Limit must be between 1 and 100"). Retorna `{ data:[{id,description,location,style,feeling}], total, page, limit, totalPages }`.
- `results/:id`: 404 "Resultado não encontrado"; 403 "Acesso negado" se o resultado não pertencer ao usuário.

### Ad Analysis

- `analyze?image_url=`: obrigatório (400 "Parametro image_url e obrigatorio"). Payload externo incompleto → 502 "Resposta de analise invalida: comparador, estrategia e melhoria devem conter dados.".
- `results` paginado: mesmas regras de paginação.
- `results/:analysisId`: 404 "Resultado não encontrado" se faltar qualquer das três entidades.

### YouTube Analysis

- `analyze?url=`: valida formato; 400 "Parametro url e obrigatorio" / "URL do YouTube invalida"; 422 quando não extrai player ou quando há atributos ausentes (`missingAttributes`); 502 em falha de comunicação (inclui mensagem específica para 429).
- `top-views` / `top-likes`: `limit` opcional, inteiro 1..50 (default 10). Erros: 400 para não-inteiro ou fora do intervalo. Resposta `{ metric, totalReturned, videos:[{id,youtubeUrl,videoId,title,author,viewCount,likeCount,createdAt}] }`.
- `results/:id` e `DELETE /results/:id`: 404 "Resultado nao encontrado" quando não pertence ao usuário.

## Códigos de status observados

| Código | Uso |
| --- | --- |
| 200 | Login, GETs, PUT de perfil, análises |
| 201 | Criação de perfil (`POST /user-profiles`) |
| 204 | `DELETE /youtube-analysis/results/:id` |
| 400 | Entrada inválida (parâmetros, paginação, e-mail) |
| 401 | Credenciais inválidas / sem token |
| 403 | Acesso a resultado de outro usuário (photo-analysis) |
| 404 | Recurso não encontrado |
| 422 | Falha de extração/validação de dados do YouTube |
| 500 | Falha genérica da análise de foto |
| 502 | Falha do serviço externo / payload inválido de anúncio |

## Documentação de API pré-existente

Há documentação funcional por módulo em `docs/`, com exemplos de requisição/resposta e já refletindo os contratos atuais:

- `docs/photo-analysis-results.md`
- `docs/pagination-examples.md`
- `docs/user-profile-api.md`
- `docs/ad-analysis-api.md`
- `docs/youtube-analysis-api.md`

## Notas

- Não há Swagger/OpenAPI configurado no código (`@nestjs/swagger` não está nas dependências).
- Rotas de análise por `GET` realizam gravação (efeito colateral), o que diverge de semântica REST idempotente — registrado em [TECH_DEBT.md](./TECH_DEBT.md).
- `POST /photo-analysis/analyze` aceita o campo de arquivo com nome `imagem` (não `file`).
