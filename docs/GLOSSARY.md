# GLOSSARY — photo-analysis-server

> **Data de geração:** 2026-12-22 | **Repositório:** photo-analysis-server | **Branch:** master | **Commit:** 4e6c8f0

## Termos de domínio

| Termo | Definição |
| --- | --- |
| **Análise de foto** (photo-analysis) | Envio de uma imagem (upload multipart) a um serviço externo que descreve a cena; resultado pode ser persistido. |
| **Análise de anúncio** (ad-analysis) | Análise de um anúncio a partir de uma URL de imagem; gera três blocos: `comparador`, `estrategia`, `melhoria`. |
| **Análise de vídeo do YouTube** (youtube-analysis) | Extração de metadados do player a partir da página pública de um vídeo, com persistência. |
| **comparador** | Bloco de análise de anúncio com dados comparativos da marca (posicionamento, concorrentes, SWOT, insight). |
| **estrategia** | Bloco de análise de anúncio com a estratégia recomendada (posicionamento, proposta de valor, mensagem, tom). |
| **melhoria** | Bloco de análise de anúncio com sugestões de melhoria (concorrente principal, comparativo, CTA, reformulação). |
| **analysisId** | Identificador UUID que agrupa as três entidades de uma análise de anúncio. |
| **Perfil de usuário** (user-profile) | Dados complementares opcionais (nome, nascimento, endereço, profissão), relação 1:1 com o usuário. |
| **Ranking top-views / top-likes** | Listagens de vídeos do usuário ordenadas por `viewCount` ou `likeCount` (descendente). |

## Termos técnicos

| Termo | Definição |
| --- | --- |
| **JWT** | JSON Web Token emitido no login, com expiração de 1h, usado como Bearer token nas rotas protegidas. |
| **Guard** (`JwtAuthGuard`) | Mecanismo Nest/Passport que valida o token antes de executar o handler. |
| **Strategy** (`JwtStrategy`) | Extrai o JWT do header `Authorization: Bearer` e monta `req.user = { userId, username }`. |
| **DTO** | Objeto de transferência de dados usado para entrada/saída e validação. |
| **Entity** | Classe TypeORM mapeada para uma tabela. |
| **Repository** | Objeto de acesso a dados do TypeORM injetado nos serviços de persistência. |
| **ResultService** | Serviço dedicado ao acesso ao banco dentro de um módulo de análise. |
| **Client** | Classe que encapsula a integração HTTP com um serviço externo (axios). |
| **Module** | Unidade de composição do NestJS que agrupa controllers/providers/imports. |
| **Pino / nestjs-pino** | Biblioteca de logging estruturado; logs carregam `requestId` e `service`. |
| **requestId** | Identificador de correlação por requisição (de `x-request-id` ou UUID gerado). |
| **synchronize** | Flag TypeORM que ajusta o schema do banco a partir das entidades automaticamente. |
| **better-sqlite3** | Driver SQLite síncrono usado pelo TypeORM. |
| **ytInitialPlayerResponse** | Objeto JSON embutido no HTML do YouTube do qual a análise extrai os metadados do vídeo. |
| **missingAttributes** | Lista de atributos nulos/ausentes retornada no erro 422 da análise de YouTube. |
| **Paginação** | Contrato `{ data, total, page, limit, totalPages }` usado nas listagens. |
| **OpenSpec** | Estrutura `openspec/` com especificações de mudança (capability `youtube-top-videos-ranking`). |

## Siglas

| Sigla | Significado |
| --- | --- |
| API | Application Programming Interface |
| JWT | JSON Web Token |
| DTO | Data Transfer Object |
| ORM | Object-Relational Mapping |
| CTA | Call To Action (usado no domínio de anúncio) |
| SWOT | Forças, Fraquezas, Oportunidades, Ameaças (representado por forças/fraquezas/oportunidades/ameaças em `comparador`) |
| PII | Personally Identifiable Information |

## Notas

- Definições baseadas na leitura do código e da documentação em `docs/` e `openspec/`.
