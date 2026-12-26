# API de Cadastro de Usuários

API REST de cadastro de usuários com **Node.js, Express, Prisma e MongoDB**, integrada ao front-end em React do repositório [User-Registration](https://github.com/ruanoliveira93/User-Registration).

**Portfólio:** https://portfolio-ruan-oliveira.vercel.app

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| POST | `/usuarios` | Cria um usuário com `name`, `email` e `age` |
| GET | `/usuarios` | Lista usuários, com filtro opcional por `name`, `email` ou `age` |
| PUT | `/usuarios/:id` | Atualiza um usuário |
| DELETE | `/usuarios/:id` | Remove um usuário |

## Como rodar

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Copie `.env.example` para `.env` e preencha `DATABASE_URL` com a sua conexão do MongoDB. Nunca envie o `.env` para o GitHub.

3. Gere o cliente do Prisma:

   ```bash
   npx prisma generate
   ```

4. Inicie a API:

   ```bash
   node --watch server.js
   ```

A API sobe em `http://localhost:3000`.
