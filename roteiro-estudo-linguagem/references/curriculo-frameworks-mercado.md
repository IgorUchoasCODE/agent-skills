# Currículo Universal para Frameworks e Ecossistemas de Mercado

Use este guia sempre que construir uma trilha focada em **frameworks aplicados no mercado** (ex.: Spring Boot/Security/AI, React/Next.js, NestJS, FastAPI/Django, ASP.NET Core).

> **Regra de Ouro:** Trilha de framework **nunca** deve se misturar dentro da trilha core da linguagem. Crie-a em pasta dedicada (ex.: `guia-frameworks-separado/`) declarando os pré-requisitos da linguagem e consultando **documentação oficial via ferramentas** antes de definir versões, BOMs, pacotes e APIs.

---

## Camada 00 — Preparação do Ambiente, Toolchain, BOM & Arquitetura do Ecossistema
- Instalação do runtime na versão estável mais atual exigida pelo framework + gerenciador de build/pacotes (`Maven`/`Gradle`, `pnpm`/`npm`, `uv`/`poetry`, `dotnet`).
- Gerenciador de versões e inicializador oficial (`Spring Initializr`, `create-next-app`, `nest new`, `dotnet new`).
- Anatomia do manifesto de dependências (BOM / lockfile / starters oficiais), separação de variáveis de ambiente (`.env`, nunca hardcoded) e subida de serviços auxiliares locais (Docker / Compose / Testcontainers).
- Ciclo de inicialização do framework (auto-configuração, entrypoint, servidor embutido ou SSR).

## Camada 01 — Core: Inversão de Controle (IoC), Injeção de Dependência (DI), Configuração e Profiles
- Como o container/runtime resolve dependências (construtor vs campo, escopos singleton/request/transient).
- Configuração tipada e validada na subida (`@ConfigurationProperties`, schemas Zod/Pydantic, `IOptions`).
- Ambientes e Profiles (`dev`, `test`, `prod`), precedência de configurações e boas práticas de imutabilidade.
- **Quando NÃO usar:** evitar DI excessiva para objetos de domínio puros (VOs/entidades).

## Camada 02 — Camada Web / APIs REST, Validação, Versionamento e Erros Padronizados
- Roteamento, controllers/handlers, serialização JSON atual do ecossistema e DTOs imutáveis.
- Validação declarativa na borda de entrada (`Bean Validation`, `Pydantic`, `Zod`) e sanitização.
- Tratamento global de exceções com formato padrão de mercado (**RFC 9457 Problem Details**).
- Versionamento nativo de APIs e documentação OpenAPI/Swagger sem acoplar domínio ao protocolo HTTP.

## Camada 03 — Clientes HTTP Declarativos, Contratos e Resiliência
- Clientes HTTP modernos e não depreciados (ex.: `RestClient` e `@HttpExchange` no Spring moderno, `fetch`/`undici`, `httpx`), com timeouts explícitos (connect/read).
- **Proibido** ensinar clientes legados/depreciados como padrão.
- Resiliência nativa e explícita: *retry* com *backoff* exponencial e *jitter*, limite de concorrência (*bulkhead*), *circuit breaker* e idempotência.

## Camada 04 — Persistência SQL, Migrations e Testes Reais com Testcontainers
- Acesso relacional explícito/leve (`JdbcClient`, SQLAlchemy Core, Dapper, Prisma/Drizzle) antes de ORMs pesados.
- Versionamento de schema determinístico em produção (`Flyway`, `Liquibase`, `Alembic`, `Prisma Migrate`) — nunca depender de auto-DDL em produção.
- Testes de integração reais contra o mesmo motor de banco da produção usando **Testcontainers**.

## Camada 05 — ORM Avançado, Transações e Performance em Produção
- Entidades vs DTOs (nunca expor entidade diretamente na API HTTP).
- Limites transacionais (`ACID`, propagação, `readOnly`), *optimistic/pessimistic locking*.
- Diagnóstico e prevenção de **N+1 queries**, *fetch joins*, projeções e paginação eficiente (*keyset/cursor* vs *offset*).

## Camada 06 — Segurança Moderna, Autenticação, Autorização e Proteção de Bordas
- Pipeline de filtros/middlewares de segurança na versão vigente (sem classes/APIs removidas).
- Autenticação stateless com **JWT**, **OAuth2 / OIDC** (Resource Server / Client), **Passkeys/WebAuthn** e **MFA** quando suportado nativamente.
- Autorização granular em nível de método/recurso, CORS estrito, proteção contra CSRF/XSS/SQL Injection e gestão segura de segredos.

## Camada 07 — Integração com IA Generativa, Structured Outputs, Tools, RAG e MCP
- Abstração oficial de modelos do ecossistema (ex.: Spring AI `ChatClient`, Vercel AI SDK, LangGraph/PydanticAI) com configuração por provedor sem travar chaves no código.
- **Structured Outputs** (schema JSON estrito mapeado para tipos da linguagem) e streaming SSE.
- **Tool / Function Calling** com validação de argumentos e **Human-in-the-loop** para ações críticas.
- **RAG (Retrieval-Augmented Generation):** ingestão, *chunking*, embeddings, banco vetorial (`pgvector`/Qdrant) + busca híbrida.
- **MCP (Model Context Protocol):** exposição e consumo padronizado de ferramentas e recursos com segurança contra *prompt injection*.

## Camada 08 — Mensageria Orientada a Eventos e Processamento Batch/Assíncrono
- Comunicação assíncrona desacoplada (Kafka, RabbitMQ, Redis Streams) com *dead-letter queues* (DLQ), idempotência de consumidor e *Outbox Pattern*.
- Processamento em lote (*Batch* / *Background Workers*) com controle de memória, *checkpointing* e retomada após falha.

## Camada 09 — Arquitetura Modular, Monólito Modular e Sistemas Distribuídos
- Quando usar **Monólito Modular** (ex.: Spring Modulith) antes de quebrar em **Microsserviços** (trade-offs reais de rede, latência, transações distribuídas e time).
- Descoberta de serviços, API Gateway, configuração centralizada e contratos entre módulos por eventos.

## Camada 10 — Observabilidade, Performance, Compilação Nativa/AOT e Produção
- Os 3 pilares via **OpenTelemetry** (Logs estruturados com `traceId`, Métricas RED/USE e Tracing distribuído).
- *Health checks* (`liveness` vs `readiness`), *graceful shutdown*, otimizações de startup/memória (AOT, CDS, Native Image, Tree-shaking, workers).

## Camada 11 — Projeto Final Integrador de Produção
- Sistema completo de ponta a ponta unindo API REST versionada, persistência com migrations + Testcontainers, segurança, recurso de IA/mensageria e observabilidade, acompanhado de guia de execução e critérios de qualidade profissional.

---

## Tabela Rápida de Equivalência entre Ecossistemas

| Camada | Java (Ecossistema Spring) | TypeScript / Node | Python |
|---|---|---|---|
| **00 Setup & BOM** | JDK LTS + Maven/Gradle + Spring Boot BOM | Node LTS + pnpm + tsconfig/Vite/Next | Python estável + `uv` + `pyproject.toml` |
| **01 Core & DI** | Spring Core / `@ConfigurationProperties` | NestJS DI / módulos TS | FastAPI `Depends` / `pydantic-settings` |
| **02 Web & Erros** | Spring WebMVC + Bean Validation + RFC 9457 | NestJS/Fastify + Zod + Problem Details | FastAPI + Pydantic v2 + Exception Handlers |
| **03 HTTP & Resiliência** | `RestClient` + `@HttpExchange` + Retry/Limit | `fetch`/`undici` + `p-retry`/circuit breaker | `httpx` + `tenacity` |
| **04 SQL & Migrations** | `JdbcClient` + Flyway + Testcontainers | Drizzle/Prisma + migrations + Testcontainers | SQLAlchemy Core + Alembic + Testcontainers |
| **06 Segurança** | Spring Security (FilterChain + OAuth2/JWT + MFA) | Auth.js / Passport / JWT + Guards | OAuth2 + JWT + Passlib/Argon2 |
| **07 IA & MCP** | Spring AI (`ChatClient`, `PgVectorStore`, MCP) | Vercel AI SDK + `@modelcontextprotocol/sdk` | PydanticAI / SDK oficial + `mcp` |
| **10 Observabilidade** | Micrometer + OpenTelemetry + Actuator + AOT | OpenTelemetry JS + Pino + Healthchecks | OpenTelemetry Python + structlog |
