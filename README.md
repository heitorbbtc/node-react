# node-react

Projeto monorepo com frontend React + Vite (`web`) e backend Fastify + Drizzle ORM (`api`).

## Tecnologias

- `pnpm` workspace
- `React` 19
- `Vite`
- `TypeScript`
- `Fastify`
- `Drizzle ORM`
- `PostgreSQL` (`pg`)
- `Zod`
- `UUIDv7`
- `Swagger` / OpenAPI
- `biome` para formatação

## Estrutura do projeto

- `api/` - backend Fastify com rotas e banco de dados
- `web/` - frontend React com Vite

## Instalação

No diretório raiz do projeto:

```bash
pnpm install
```

## Uso

### Iniciar o backend

```bash
cd api
pnpm dev
```

### Iniciar o frontend

```bash
cd web
pnpm dev
```

### Build

Frontend:

```bash
cd web
pnpm build
```

Backend:

```bash
cd api
pnpm start
```

## Banco de dados

O backend usa `drizzle-kit` para geração de esquema e migrações. Exemplos:

```bash
cd api
pnpm db:generate
pnpm db:migrate
pnpm db:studio
```

> Ajuste as variáveis de ambiente no `api` conforme necessário para conectar ao seu banco PostgreSQL.

## Observações

- `api` usa `tsx` para execução em modo de desenvolvimento.
- `web` é um app React moderno rodando em Vite.
- Mantenha o `pnpm` na versão compatível indicada em `package.json`.
