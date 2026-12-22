# DOMAIN_MODEL — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Entidades persistentes

O modelo é centrado na entidade `User`. Cada análise (foto, anúncio, YouTube) e o perfil pertencem a um usuário.

```mermaid
erDiagram
    users ||--o| user_profiles : "1:1 opcional"
    users ||--o{ photo_analysis_results : "1:N"
    users ||--o{ ad_analysis_comparador : "1:N"
    users ||--o{ ad_analysis_estrategia : "1:N"
    users ||--o{ ad_analysis_melhoria : "1:N"
    users ||--o{ youtube_analysis_results : "1:N"

    users {
        int id PK
        varchar username UK
        varchar password
        datetime created_at
        datetime updated_at
    }
    user_profiles {
        int id PK
        int user_id FK
        varchar name
        date birthDate
        varchar address
        varchar profession
        datetime created_at
        datetime updated_at
    }
    photo_analysis_results {
        int id PK
        int user_id FK
        text description
        varchar location
        varchar style
        varchar feeling
        datetime created_at
    }
    ad_analysis_comparador {
        int id PK
        varchar analysis_id
        int user_id FK
        text marca_analisada
        int quantidade_concorrentes
        datetime created_at
    }
    ad_analysis_estrategia {
        int id PK
        varchar analysis_id
        int user_id FK
        text posicionamento_sugerido
        datetime created_at
    }
    ad_analysis_melhoria {
        int id PK
        varchar analysis_id
        int user_id FK
        text principal_concorrente
        datetime created_at
    }
    youtube_analysis_results {
        int id PK
        int user_id FK
        text youtube_url
        varchar video_id
        varchar view_count
        varchar like_count
        datetime created_at
    }
```

> O diagrama mostra apenas os campos principais de `ad_analysis_*` e `youtube_analysis_results` para legibilidade; a lista completa está em [DATA_LAYER.md](./DATA_LAYER.md).

## Descrição das entidades

### User (`users`)

Representa o usuário autenticável.

- `id` (PK, autoincremental)
- `username` (único) — validado como e-mail no cadastro
- `password` — armazenado como hash `bcrypt`
- `createdAt`, `updatedAt`

### UserProfile (`user_profiles`)

Dados complementares opcionais do usuário. Relação **1:1** com `User` (`@OneToOne`, `onDelete: CASCADE`).

- `id` (PK), `userId` (FK → users)
- `name`, `birthDate` (tipo `date`), `address`, `profession` (todos opcionais)
- `createdAt`, `updatedAt`

> A entidade `UserProfile` está fisicamente em `src/auth/user-profile.entity.ts`, mas é consumida pelo módulo `user-profile`.

### PhotoAnalysisResult (`photo_analysis_results`)

Resultado de uma análise de foto. Relação **N:1** com `User`.

- `id` (PK), `userId` (FK → users)
- `description` (mapeado de `descricao_cena`)
- `location` (de `local_ambiente`), `style` (de `estilo_foto`), `feeling` (de `sentimento_transmitido`)
- `createdAt`

### AdAnalysisComparador / Estrategia / Melhoria

Três entidades que juntas compõem o resultado de uma análise de anúncio, agrupadas pelo mesmo `analysisId` (UUID). Cada uma tem relação **N:1** com `User` e índices em `analysis_id` e `user_id`.

- `AdAnalysisComparador`: marca analisada, resumo de posicionamento, quantidade de concorrentes, forças/fraquezas/oportunidades/ameaças e insight final.
- `AdAnalysisEstrategia`: posicionamento sugerido, proposta de valor reforçada, mensagem principal e tom de voz sugerido.
- `AdAnalysisMelhoria`: concorrente principal, critério de escolha, comparativo cliente/concorrente, sugestões (mensagem, elementos visuais, tom de voz, CTA, proposta de valor, exemplo de reformulação) e `url`.

### YoutubeAnalysisResult (`youtube_analysis_results`)

Metadados extraídos da página do vídeo do YouTube. Relação **N:1** com `User`.

- `id`, `userId`, `youtubeUrl`
- `videoId`, `title`, `lengthSeconds`, `channelId`, `shortDescription`, `viewCount`, `author`, `isLiveContent`, `likeCount`, `category`, `ownerProfileUrl`
- `createdAt`

`viewCount` e `likeCount` são armazenados como `varchar` (vêm como string do YouTube) e convertidos para inteiro nas consultas de ranking.

## Regras de negócio verificáveis

| Regra | Evidência |
| --- | --- |
| `username` deve ser um e-mail válido (regex no cadastro) | `src/auth/auth.service.ts` (`createUser`) |
| Senha é armazenada como hash `bcrypt` (salt 10) e comparada com `bcrypt.compare` | `src/auth/auth.service.ts` |
| Login inválido retorna 401 com mensagem "Usuário ou senha inválidos" | `src/auth/auth.controller.ts` |
| JWT expira em 1h e carrega `{ username, sub }` | `src/auth/auth.module.ts`, `auth.service.ts` |
| Um usuário só pode ter um perfil (criação bloqueada se já existir) | `src/user-profile/user-profile.service.ts` |
| Datas de nascimento são recebidas/formatadas no padrão `DD/MM/YYYY` | `src/user-profile/user-profile.service.ts` |
| Todo resultado de análise é filtrado pelo `userId` do token | controllers de `photo-analysis`, `ad-analysis`, `youtube-analysis` |
| Análise de anúncio exige conteúdo mínimo em `comparador`, `estrategia` e `melhoria`; senão retorna 502 e não salva | `src/ad-analysis/*` |
| URL de YouTube válida: `youtube.com/watch?v=...`, `youtube.com/shorts/...` ou `youtu.be/...` | `src/youtube-analysis/youtube-analysis.controller.ts` |
| Se algum atributo do resumo do YouTube for nulo, retorna 422 e não salva | `src/youtube-analysis/youtube-analysis.service.ts` |
| Ranking do YouTube aceita `limit` entre 1 e 50 (default 10) | `src/youtube-analysis/youtube-analysis.service.ts` |
| Paginação de resultados aceita `page >= 1` e `limit` entre 1 e 100 | controllers de análise |

## Ciclo de vida / estados

Não há máquina de estados explícita. Os resultados de análise são imutáveis após gravação (não há endpoints de atualização, exceto deleção de resultado do YouTube).

## Notas

- O relacionamento `ad_analysis_*` é **lógico** (agrupamento por `analysisId`), não uma FK entre as três tabelas; a integridade é garantida na camada de serviço.
- "Não foi possível determinar a partir da análise do código" se existe regra de unicidade de `analysisId` no banco (não há constraint única declarada na entidade, apenas índices não-únicos).
