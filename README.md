# Dev Burguer API

API desenvolvida durante o curso do DevClub para praticar os principais conceitos de desenvolvimento back-end com Node.js.

O projeto simula parte do sistema de uma hamburgueria. Por meio da API, é possível cadastrar usuários, validar um login, cadastrar produtos com imagens e consultar os produtos disponíveis.

## Como a API funciona

Quando um cliente, como um front-end, Postman ou Insomnia, envia uma requisição, ela percorre este caminho:

```text
Cliente -> Rota -> Controller -> Model -> PostgreSQL
Cliente <- Resposta em JSON <- Controller
```

- **Rotas** definem os endereços disponíveis na API.
- **Controllers** validam os dados e executam as regras da aplicação.
- **Models** representam as tabelas e fazem a comunicação com o banco.
- **PostgreSQL** armazena os usuários e produtos.

## Funcionalidades

- Cadastro de usuários;
- Verificação de e-mail já cadastrado;
- Armazenamento seguro de senhas com hash;
- Validação de login por e-mail e senha;
- Cadastro de produtos;
- Upload de imagens dos produtos;
- Listagem dos produtos cadastrados;
- Geração da URL usada para acessar cada imagem.

> A rota de login valida as credenciais, mas a versão atual ainda não gera um token de autenticação.

## Tecnologias

- **Node.js:** executa JavaScript no servidor.
- **Express:** cria o servidor, as rotas e as respostas HTTP.
- **PostgreSQL:** banco de dados relacional utilizado pela aplicação.
- **Sequelize:** ORM que facilita a comunicação entre JavaScript e PostgreSQL.
- **Sequelize CLI:** executa as migrations do banco.
- **Yup:** valida os dados enviados para a API.
- **bcrypt:** gera e compara os hashes das senhas.
- **Multer:** recebe e armazena as imagens dos produtos.
- **UUID:** gera identificadores únicos para usuários e arquivos.
- **Biome:** auxilia na formatação e análise do código.

## Estrutura do projeto

```text
src/
|-- app/
|   |-- controllers/       # Regras executadas pelas rotas
|   `-- models/            # Representação das tabelas do banco
|-- config/                # Banco, upload e arquivos estáticos
|-- database/
|   |-- migrations/        # Criação e remoção das tabelas
|   `-- index.js           # Inicialização da conexão com o banco
|-- app.js                 # Configuração do Express
|-- routes.js              # Endpoints da API
`-- server.js              # Inicialização do servidor

uploads/                   # Imagens enviadas para a API
```

## Pré-requisitos

Antes de iniciar, instale:

- [Node.js](https://nodejs.org/);
- [pnpm](https://pnpm.io/);
- [PostgreSQL](https://www.postgresql.org/).

Também é necessário ter um servidor PostgreSQL em execução e criar um banco para a aplicação.

## Instalação

Clone o repositório e entre na pasta do projeto:

```bash
git clone URL_DO_REPOSITORIO
cd dev-burguer-api
```

Instale as dependências:

```bash
pnpm install
```

Configure a conexão com o PostgreSQL no arquivo:

```text
src/config/database.cjs
```

Exemplo de configuração:

```js
module.exports = {
  dialect: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'SEU_USUARIO',
  password: 'SUA_SENHA',
  database: 'dev-burguer-db',
};
```

Execute as migrations para criar as tabelas:

```bash
pnpm exec sequelize db:migrate
```

Inicie a aplicação:

```bash
pnpm dev
```

O servidor será iniciado em:

```text
http://localhost:3001
```

## Endpoints

| Método | Endpoint | Descrição | Formato do corpo |
|---|---|---|---|
| `POST` | `/users` | Cadastra um usuário | JSON |
| `POST` | `/session` | Valida e-mail e senha | JSON |
| `POST` | `/products` | Cadastra produto e imagem | multipart/form-data |
| `GET` | `/products` | Lista todos os produtos | Sem corpo |

## Cadastrar um usuário

```http
POST /users
Content-Type: application/json
```

```json
{
  "name": "Joao Silva",
  "email": "joao@email.com",
  "password": "123456",
  "admin": false
}
```

Antes de salvar o usuário, a API:

1. Valida os campos com Yup;
2. Verifica se o e-mail já está cadastrado;
3. Gera o hash da senha com bcrypt;
4. Cria um identificador UUID;
5. Salva o usuário no PostgreSQL.

A senha original não é armazenada nem devolvida na resposta.

## Validar o login

```http
POST /session
Content-Type: application/json
```

```json
{
  "email": "joao@email.com",
  "password": "123456"
}
```

A API procura o usuário pelo e-mail e usa o bcrypt para comparar a senha recebida com o hash armazenado.

Na versão atual, uma resposta válida confirma que as credenciais estão corretas, mas não cria uma sessão persistente nem devolve um token JWT.

## Cadastrar um produto

```http
POST /products
Content-Type: multipart/form-data
```

Campos do formulário:

| Campo | Tipo | Exemplo |
|---|---|---|
| `name` | Texto | X-Bacon |
| `price` | Número inteiro | 2590 |
| `category` | Texto | Hambúrgueres |
| `file` | Arquivo | x-bacon.png |

O campo da imagem deve se chamar `file`.

O Multer salva a imagem na pasta `uploads` com um nome único. O banco armazena apenas o nome desse arquivo.

Uma prática recomendada é enviar o preço em centavos. Dessa forma, `2590` representa `R$ 25,90`. A aplicação atual recebe um número inteiro, portanto essa convenção deve ser mantida pelo cliente.

## Listar os produtos

```http
GET /products
```

Exemplo simplificado de resposta:

```json
[
  {
    "id": 1,
    "name": "X-Bacon",
    "price": 2590,
    "category": "Hambúrgueres",
    "path": "uuid-x-bacon.png",
    "url": "http://localhost:3001/product-file/uuid-x-bacon.png"
  }
]
```

O campo `url` é virtual: ele não existe na tabela. O Sequelize monta esse endereço a partir do nome da imagem.

## Banco de dados e migrations

O projeto possui duas tabelas principais:

### `users`

- `id`: UUID do usuário;
- `name`: nome;
- `email`: e-mail único;
- `password_hash`: hash da senha;
- `admin`: informa se é administrador;
- `created_at` e `updated_at`: datas de criação e atualização.

### `products`

- `id`: identificador numérico;
- `name`: nome do produto;
- `price`: preço inteiro;
- `category`: categoria;
- `path`: nome do arquivo da imagem;
- `created_at` e `updated_at`: datas de criação e atualização.

Para desfazer a migration mais recente:

```bash
pnpm exec sequelize db:migrate:undo
```

## Próximas melhorias

- Gerar um token JWT no login;
- Criar middleware de autenticação;
- Permitir que apenas administradores cadastrem produtos;
- Armazenar configurações sensíveis em variáveis de ambiente;
- Validar o tipo e o tamanho das imagens;
- Centralizar o tratamento de erros;
- Criar testes automatizados;
- Remover URLs fixas de ambiente local.

## Aprendizados praticados

Este projeto ajuda a compreender o fluxo completo de uma API: receber uma requisição, interpretar os dados, validá-los, executar uma regra, acessar o banco e devolver uma resposta HTTP.

Também demonstra como diferentes ferramentas trabalham juntas em uma aplicação back-end, mantendo responsabilidades separadas entre rotas, controllers, models e configurações.
