# CONVENTIONS — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Convenções de código observadas

### Estrutura de arquivos por módulo

Cada domínio em `src/<modulo>/` segue (quando aplicável):

```
<modulo>/
├── <modulo>.module.ts
├── <modulo>.controller.ts
├── <modulo>.service.ts
├── <modulo>-result.service.ts      # persistência
├── <modulo>.client.ts              # integração externa
├── <modulo>-result.entity.ts       # ou entities/
├── types.ts                        # interfaces/tipos
├── dto/                            # DTOs com class-validator
└── index.ts                        # barrel de exports
```

### Nomenclatura

- Classes: `PascalCase` com sufixo de papel — `*Controller`, `*Service`, `*ResultService`, `*Client`, `*Module`, `*Entity`, `*Dto`.
- Arquivos: `kebab-case` com o papel no sufixo (ex.: `photo-analysis-result.service.ts`).
- Métodos: `camelCase`; verbos de domínio (`analyzeByImageUrl`, `saveSummary`, `findByUserIdPaginated`, `getTopVideosByViews`).
- Colunas de banco: `snake_case` com `@Column({ name: ... })` quando difere do nome da propriedade; propriedades TS em `camelCase`.

### Formatação e lint

- **Prettier** (`.prettierrc`): `singleQuote: true`, `trailingComma: "all"`.
- **ESLint** flat config (`eslint.config.mjs`): `typescript-eslint` `recommendedTypeChecked` + `eslint-plugin-prettier`; `@typescript-eslint/no-explicit-any` desligado; `no-floating-promises` e `no-unsafe-argument` como `warn`; `prettier/prettier` com `endOfLine: auto`.
- `npm run lint` usa `--fix`.

### TypeScript

- `module`/`moduleResolution`: `nodenext`; `target` ES2023; `strictNullChecks: true`; `noImplicitAny: false`.
- Decorators habilitados (`experimentalDecorators`, `emitDecoratorMetadata`).
- Propriedades de entidade usam frequentemente o operador de asserção `!` (`id!: number`) ou são declaradas sem inicialização.

### Autenticação e identidade

- Guard único `JwtAuthGuard` aplicado por controller (`@UseGuards` na classe) ou por handler.
- Identidade sempre lida de `@Request() req` → `req.user.userId` / `req.user.username`.
- `userId` chega como `string` no `req.user` (payload `sub`) e é convertido com `parseInt(..., 10)` antes de consultas.
- Todas as consultas de resultados filtram por `userId`.

### Logging

- Injeção via `@InjectPinoLogger(Classe.name)` + `PinoLogger`.
- Chamadas sempre com objeto de contexto: `this.logger.info({ userId, ... }, 'mensagem')`.
- Níveis usados: `debug` (detalhe interno), `info` (fluxo normal), `warn` (situação inesperada), `error` (falha).

### Tratamento de erros

- Lançamento de `HttpException`/subclasses (`BadRequestException`, `NotFoundException`, `BadGatewayException`, `UnprocessableEntityException`) dentro de controllers/services.
- Clients normalizam erros HTTP externos em `{ message, status, details }`.
- Mensagens de negócio, em geral, em pt-BR (com exceções em inglês para paginação).

### DTOs e validação

- DTOs com `class-validator` (`@IsOptional`, `@IsString`) no módulo `user-profile`.
- `ValidationPipe` global com `transform: true` e `enableImplicitConversion: true`.
- Query params validados por pipes (`ParseIntPipe`, `ParseBoolPipe`, `DefaultValuePipe`) e checagens manuais.

### Respostas

- Campos de resposta em `camelCase` (mapeados de payloads externos em `snake_case`/pt-BR).
- Respostas paginadas seguem o contrato `{ data, total, page, limit, totalPages }`.
- Entidades sensíveis (ex.: `password`) nunca são retornadas; usuários são projetados para `{ id, username, createdAt, updatedAt }`.

### Commits

- Mensagens em pt-BR, prefixadas por `[master]`, descrevendo a mudança (histórico observado).

## Convenções por ferramenta

| Ferramenta | Convenção |
| --- | --- |
| Nest | Feature module + injeção via construtor; `forFeature` para entidades |
| TypeORM | Entidades decoradas; `synchronize: true`; timestamps com `@CreateDateColumn`/`@UpdateDateColumn` e `CURRENT_TIMESTAMP` |
| Jest | `*.spec.ts` em `src`; e2e em `test/*.e2e-spec.ts` |
| Docker | `node:24-bookworm-slim`; `ENTRYPOINT ["node", "dist/main.js"]` |

## Notas

- As convenções refletem o que predomina no código; há desvios pontuais (imports com `.js`, `console.log` residual, mensagens em inglês) listados em [TECH_DEBT.md](./TECH_DEBT.md).
