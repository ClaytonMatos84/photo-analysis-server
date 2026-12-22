# DATA_LAYER — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Configuração do TypeORM

Definida em `src/app.module.ts`:

```ts
TypeOrmModule.forRoot({
  type: 'better-sqlite3',
  database:
    process.env.NODE_ENV !== 'production'
      ? 'db.sqlite'
      : process.env.DATABASE_PATH,
  autoLoadEntities: true,
  synchronize: true,
});
```

| Item | Valor |
| --- | --- |
| Driver | `better-sqlite3` (síncrono) |
| Banco (dev) | `db.sqlite` na raiz do projeto |
| Banco (prod) | `process.env.DATABASE_PATH` (Compose: `/usr/src/app/data/db.sqlite`, volume `./app-data`) |
| Sincronização de schema | `synchronize: true` (**sem migrações**) |
| Entidades | `autoLoadEntities: true` (carregadas via `forFeature`) |

> `synchronize: true` faz o TypeORM criar/alterar tabelas automaticamente a partir das entidades. Não há diretório de migrações nem scripts de migração.

## Entidades e tabelas

| Entidade | Tabela | Arquivo |
| --- | --- | --- |
| `User` | `users` | `src/auth/user.entity.ts` |
| `UserProfile` | `user_profiles` | `src/auth/user-profile.entity.ts` |
| `PhotoAnalysisResult` | `photo_analysis_results` | `src/photo-analysis/photo-analysis-result.entity.ts` |
| `AdAnalysisComparador` | `ad_analysis_comparador` | `src/ad-analysis/entities/ad-analysis-comparador.entity.ts` |
| `AdAnalysisEstrategia` | `ad_analysis_estrategia` | `src/ad-analysis/entities/ad-analysis-estrategia.entity.ts` |
| `AdAnalysisMelhoria` | `ad_analysis_melhoria` | `src/ad-analysis/entities/ad-analysis-melhoria.entity.ts` |
| `YoutubeAnalysisResult` | `youtube_analysis_results` | `src/youtube-analysis/youtube-analysis-result.entity.ts` |

Tabelas confirmadas no banco `db.sqlite`: `users`, `user_profiles`, `photo_analysis_results`, `ad_analysis_comparador`, `ad_analysis_estrategia`, `ad_analysis_melhoria`, `youtube_analysis_results`.

## Detalhamento de colunas

### users

| Coluna | Tipo | Restrições |
| --- | --- | --- |
| `id` | int | PK, autoincrement |
| `username` | varchar | unique |
| `password` | varchar | hash bcrypt |
| `created_at` | datetime | default `CURRENT_TIMESTAMP` |
| `updated_at` | datetime | default `CURRENT_TIMESTAMP`, onUpdate |

### user_profiles

| Coluna | Tipo | Restrições |
| --- | --- | --- |
| `id` | int | PK |
| `user_id` | int | FK → users (`onDelete: CASCADE`), OneToOne |
| `name` | varchar | nullable |
| `birthDate` | date | nullable |
| `address` | varchar | nullable |
| `profession` | varchar | nullable |
| `created_at`, `updated_at` | datetime | timestamps |

### photo_analysis_results

| Coluna | Tipo | Restrições |
| --- | --- | --- |
| `id` | int | PK |
| `user_id` | int | FK → users (ManyToOne) |
| `description` | text | obrigatório |
| `location`, `style`, `feeling` | varchar | nullable |
| `created_at` | datetime | default `CURRENT_TIMESTAMP` |

### ad_analysis_comparador

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | int | PK |
| `analysis_id` | varchar(64) | índice `idx_ad_analysis_comparador_analysis_id` |
| `user_id` | int | FK → users; índice `idx_ad_analysis_comparador_user_id` |
| `marca_analisada` | text | nullable |
| `resumo_posicionamento_marca` | text | nullable |
| `quantidade_concorrentes` | int | default 0 |
| `forcas_da_marca`, `fraquezas_da_marca`, `oportunidades_de_mercado`, `ameacas`, `insight_final` | text | nullable |
| `created_at` | datetime | default `CURRENT_TIMESTAMP` |

### ad_analysis_estrategia

`id`, `analysis_id` (índice), `user_id` (índice, FK), `posicionamento_sugerido`, `proposta_de_valor_reforcada`, `mensagem_principal`, `tom_de_voz_sugerido` (todos `text` nullable), `created_at`.

### ad_analysis_melhoria

`id`, `analysis_id` (índice), `user_id` (índice, FK), `principal_concorrente`, `criterio_de_escolha_do_concorrente`, `pontos_fortes_do_cliente`, `pontos_fortes_do_concorrente`, `oportunidades_de_melhoria_para_o_cliente`, `mensagem`, `elementos_visuais`, `tom_de_voz`, `call_to_action`, `proposta_de_valor_reforcada`, `exemplo_resumido_de_reformulacao`, `url` (todos `text` nullable), `created_at`.

### youtube_analysis_results

| Coluna | Tipo |
| --- | --- |
| `id` | int PK |
| `user_id` | int FK → users |
| `youtube_url` | text |
| `video_id` | varchar nullable |
| `title` | varchar nullable |
| `length_seconds` | varchar nullable |
| `channel_id` | varchar nullable |
| `short_description` | text nullable |
| `view_count` | varchar nullable |
| `author` | varchar nullable |
| `is_live_content` | boolean default false |
| `like_count` | varchar nullable |
| `category` | varchar nullable |
| `owner_profile_url` | text nullable |
| `created_at` | datetime |

## Relacionamentos

- `users` 1:1 `user_profiles` (opcional; cascade delete).
- `users` 1:N com todas as tabelas de resultado de análise (via `@ManyToOne` + `@JoinColumn({ name: 'user_id' })`).
- `ad_analysis_*` não têm FK entre si; são correlacionadas logicamente por `analysis_id`.

## Padrões de consulta

- **Paginação**: `findAndCount({ where, order, skip, take })` com `skip = (page-1)*limit` e `totalPages = ceil(total/limit)`. Usado em photo, ad (sobre `comparador`) e youtube.
- **Ranking YouTube**: `createQueryBuilder` com `orderBy('CAST(COALESCE(NULLIF(result.view_count,''),'0') AS INTEGER)', 'DESC')` + `addOrderBy('created_at','DESC')` + `take(limit)`. Faz cast de string para inteiro na ordenação.
- **Combinação de 3 entidades (ad)**: busca comparadores paginados e, com `In(analysisIds)`, busca estratégias e melhorias; combina em memória via `Map` por `analysisId`.
- **Transação**: `dataSource.transaction(async (manager) => { manager.create(...); manager.save(...) })`.

## Observações de integridade

- Não há constraint única em `analysis_id`; a unicidade lógica depende do serviço.
- `view_count`/`like_count` armazenados como `varchar` exigem cast para ordenação numérica; valores não numéricos caem para 0 na normalização.
- `synchronize: true` em produção implica risco de alteração automática de schema (ver [TECH_DEBT.md](./TECH_DEBT.md)).

## Notas

- Tipos de coluna refletem as declarações nas entidades TypeORM; o DDL efetivo é gerado automaticamente pelo `synchronize`.
- Não foi possível determinar a partir da análise do código se há backup/retenção do SQLite em produção.
