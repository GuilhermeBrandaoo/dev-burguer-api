# Dev Burguer API

API REST de uma hamburgueria, desenvolvida com Node.js e Express para praticar autenticação, autorização, upload de arquivos e persistência em bancos SQL e NoSQL.

A aplicação permite cadastrar usuários, realizar login com JWT, administrar categorias e produtos e registrar pedidos.

## Funcionalidades

- Cadastro de usuários com senha protegida por hash;
- Login com geração de token JWT;
- Autenticação de rotas e autorização de administradores;
- Cadastro, edição e listagem de categorias;
- Cadastro, edição e listagem de produtos;
- Associação entre produtos e categorias;
- Upload de imagens de produtos e categorias;
- Criação e listagem de pedidos;
- Atualização do status de pedidos por administradores.

## Tecnologias

- **Node.js:** ambiente de execução do JavaScript no servidor;
- **Express:** servidor HTTP e definição das rotas;
- **PostgreSQL:** armazenamento de usuários, categorias e produtos;
- **Sequelize:** ORM utilizado com o PostgreSQL;
- **Sequelize CLI:** execução das migrations;
- **MongoDB:** armazenamento dos pedidos;
- **Mongoose:** modelagem e acesso aos documentos do MongoDB;
- **JWT:** autenticação por token;
- **bcrypt:** geração e comparação do hash das senhas;
- **Yup:** validação dos dados recebidos;
- **Multer:** recebimento e armazenamento das imagens;
- **UUID:** geração de identificadores únicos;
- **Biome:** análise e formatação do código.

## Arquitetura e fluxo

Quando um cliente, como um front-end, Postman ou Insomnia, envia uma requisição, ela percorre este fluxo:

```text
Cliente -> Rota -> Middleware(s) -> Controller -> Model/Schema -> Banco de dados
Cliente <- Resposta JSON <-----------------------------------------------|
```

- **Rotas** definem os endpoints e a sequência de middlewares;
- **Middlewares** validam o token, a permissão de administrador e os arquivos enviados;
- **Controllers** validam os dados e executam as regras da aplicação;
- **Models do Sequelize** representam usuários, produtos e categorias no PostgreSQL;
- **Schema do Mongoose** representa os pedidos no MongoDB;
- **Migrations** controlam a estrutura das tabelas do PostgreSQL.

O projeto utiliza dois bancos de dados:

```text
PostgreSQL
├── users
├── categories
└── products

MongoDB
└── orders
```

Uma categoria pode possuir vários produtos. Cada produto pertence a uma categoria por meio da coluna `category_id`.

## Estrutura do projeto

```text
src/
├── app/
│   ├── controllers/       # Regras executadas pelos endpoints
│   ├── middlewares/       # Autenticação e autorização
│   ├── models/            # Models do Sequelize
│   └── schemas/           # Schemas do Mongoose
├── config/                # JWT, PostgreSQL, upload e arquivos estáticos
├── database/
│   ├── migrations/        # Histórico da estrutura do PostgreSQL
│   └── index.js           # Conexões com PostgreSQL e MongoDB
├── app.js                 # Configuração do Express
├── routes.js              # Endpoints da API
└── server.js              # Inicialização do servidor

uploads/                   # Imagens enviadas para a API
```

## Pré-requisitos

Antes de iniciar, instale:

- [Node.js](https://nodejs.org/);
- [pnpm](https://pnpm.io/);
- [PostgreSQL](https://www.postgresql.org/);
- [MongoDB](https://www.mongodb.com/).

Os servidores PostgreSQL e MongoDB devem estar em execução antes de iniciar a API.

## Instalação

Clone o repositório, entre na pasta e instale as dependências:

```bash
git clone URL_DO_REPOSITORIO
cd dev-burguer-api
pnpm install
```

Crie o banco PostgreSQL utilizado pela aplicação. Por padrão, o projeto espera um banco chamado `dev-burguer-db`.

Configure a conexão com o PostgreSQL em `src/config/database.cjs`:

```js
module.exports = {
  dialect: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'SEU_USUARIO',
  password: 'SUA_SENHA',
  database: 'dev-burguer-db',
  define: {
    timestamps: true,
    underscored: true,
    underscoredAll: true,
  },
}
```

A conexão atual com o MongoDB está definida em `src/database/index.js` e utiliza:

```text
mongodb://localhost:27017/devburguer
```

Execute as migrations para criar as tabelas do PostgreSQL:

```bash
pnpm exec sequelize db:migrate
```

Inicie a aplicação:

```bash
pnpm dev
```

O servidor ficará disponível em:

```text
http://localhost:3001
```

Para desfazer a migration mais recente:

```bash
pnpm exec sequelize db:migrate:undo
```

## Autenticação e autorização

As rotas de cadastro e login são públicas. As demais exigem um token JWT.

Depois do login, envie o token no cabeçalho das requisições protegidas:

```http
Authorization: Bearer SEU_TOKEN
```

O token contém o ID, o nome e a permissão do usuário e expira em sete dias.

Algumas operações exigem que o campo `admin` do usuário seja `true`:

- criar ou editar produtos;
- criar ou editar categorias;
- atualizar o status de um pedido.

## Endpoints

| Método | Endpoint | Acesso | Descrição | Corpo |
| --- | --- | --- | --- | --- |
| `POST` | `/users` | Público | Cadastra um usuário | JSON |
| `POST` | `/sessions` | Público | Realiza login e gera um JWT | JSON |
| `GET` | `/products` | Autenticado | Lista produtos e suas categorias | Sem corpo |
| `POST` | `/products` | Administrador | Cadastra produto e imagem | multipart/form-data |
| `PUT` | `/products/:id` | Administrador | Atualiza um produto | multipart/form-data |
| `GET` | `/categories` | Autenticado | Lista categorias | Sem corpo |
| `POST` | `/categories` | Administrador | Cadastra categoria e imagem | multipart/form-data |
| `PUT` | `/categories/:id` | Administrador | Atualiza uma categoria | multipart/form-data |
| `GET` | `/orders` | Autenticado | Lista os pedidos | Sem corpo |
| `POST` | `/orders` | Autenticado | Cria um pedido | JSON |
| `PUT` | `/orders/:id` | Administrador | Atualiza o status de um pedido | JSON |

## Exemplos de uso

### Cadastrar um usuário

```http
POST /users
Content-Type: application/json
```

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "123456",
  "admin": false
}
```

A senha original não é armazenada nem devolvida na resposta. O bcrypt gera o hash antes de o usuário ser salvo no PostgreSQL.

> Na implementação atual, o endpoint aceita o campo `admin`. Em uma aplicação em produção, a criação de administradores deve ser restrita a um fluxo protegido.

### Realizar login

```http
POST /sessions
Content-Type: application/json
```

```json
{
  "email": "joao@email.com",
  "password": "123456"
}
```

Exemplo de resposta:

```json
{
  "id": "uuid-do-usuario",
  "name": "João Silva",
  "email": "joao@email.com",
  "admin": false,
  "token": "token-jwt"
}
```

### Cadastrar uma categoria

```http
POST /categories
Authorization: Bearer SEU_TOKEN_DE_ADMIN
Content-Type: multipart/form-data
```

Campos do formulário:

| Campo | Tipo | Exemplo |
| --- | --- | --- |
| `name` | Texto | Hambúrgueres |
| `file` | Arquivo | hamburgueres.png |

O nome do campo da imagem deve ser `file`.

### Cadastrar um produto

```http
POST /products
Authorization: Bearer SEU_TOKEN_DE_ADMIN
Content-Type: multipart/form-data
```

Campos do formulário:

| Campo | Tipo | Exemplo |
| --- | --- | --- |
| `name` | Texto | X-Bacon |
| `price` | Número | 2590 |
| `category_id` | ID | 1 |
| `offer` | Booleano | true |
| `file` | Arquivo | x-bacon.png |

O preço é armazenado como número inteiro. É recomendável trabalhar em centavos: `2590` representa `R$ 25,90`.

O Multer salva a imagem em `uploads` com um UUID no nome. O banco armazena apenas o nome do arquivo.

Ao listar os produtos, o campo virtual `url` gera o endereço da imagem:

```text
http://localhost:3001/product-file/nome-do-arquivo.png
```

As imagens das categorias são disponibilizadas em:

```text
http://localhost:3001/category-file/nome-do-arquivo.png
```

### Criar um pedido

```http
POST /orders
Authorization: Bearer SEU_TOKEN
Content-Type: application/json
```

```json
{
  "products": [
    {
      "id": 1,
      "quantity": 2
    },
    {
      "id": 3,
      "quantity": 1
    }
  ]
}
```

A API busca os produtos no PostgreSQL e grava no MongoDB uma cópia com nome, preço, categoria, imagem e quantidade. O pedido é criado com o status `Pedido realizado` e também recebe os dados do usuário obtidos pelo JWT.

### Atualizar o status de um pedido

```http
PUT /orders/ID_DO_PEDIDO
Authorization: Bearer SEU_TOKEN_DE_ADMIN
Content-Type: application/json
```

```json
{
  "status": "Pedido em preparação"
}
```

## Banco de dados

### PostgreSQL

#### `users`

- `id`: UUID do usuário;
- `name`: nome;
- `email`: e-mail único;
- `password_hash`: hash da senha;
- `admin`: permissão de administrador;
- `created_at` e `updated_at`: datas de criação e atualização.

#### `categories`

- `id`: identificador numérico;
- `name`: nome único;
- `path`: nome do arquivo da imagem;
- `created_at` e `updated_at`: datas de criação e atualização.

#### `products`

- `id`: identificador numérico;
- `name`: nome;
- `price`: preço inteiro;
- `path`: nome do arquivo da imagem;
- `offer`: indica se o produto está em oferta;
- `category_id`: referência para a categoria;
- `created_at` e `updated_at`: datas de criação e atualização.

### MongoDB

Cada documento da coleção de pedidos guarda:

- usuário que realizou o pedido;
- produtos, quantidades, preços, categorias e URLs das imagens;
- status do pedido;
- datas de criação e atualização.

## Pontos de melhoria

- Mover credenciais, segredo JWT, URLs e porta para variáveis de ambiente;
- Restringir a criação de usuários administradores;
- Garantir que usuários comuns vejam apenas os próprios pedidos;
- Validar existência de categorias e produtos antes das operações;
- Validar tipo e tamanho das imagens enviadas;
- Corrigir o tratamento de imagem opcional na atualização de categoria;
- Excluir arquivos antigos quando uma imagem for substituída;
- Padronizar mensagens e códigos HTTP;
- Centralizar o tratamento de erros;
- Criar testes automatizados;
- Adicionar paginação às listagens.

## Aprendizados praticados

Este projeto demonstra o fluxo completo de uma API: receber uma requisição, validar os dados, autenticar o usuário, verificar permissões, aplicar regras de negócio, acessar bancos de dados e devolver uma resposta HTTP.

Também mostra como separar responsabilidades entre rotas, middlewares, controllers, models, schemas, configurações e migrations.
