# CRUD de Usuários (Docker + Node.js + PostgreSQL)

## Descrição

Projeto de **CRUD de Usuários** utilizando:

- **Frontend**: HTML, CSS e JavaScript
- **Backend**: Node.js + Express  
- **Banco de Dados**: PostgreSQL  
- **Containerização**: Docker e Docker Compose  

Permite **adicionar, listar, atualizar e remover usuários**, com validações básicas e comunicação via API REST.

---

## Tecnologias

- Node.js  
- Express  
- PostgreSQL  
- Docker & Docker Compose  
- HTML, CSS e JavaScript (Frontend)

---

## Estrutura do Projeto

```project-root/
│
├─ backend/
│  ├─ server.js
│  ├─ package.json
│  ├─ package-lock.json
│  └─ Dockerfile
│
├─ frontend/
│  ├─ index.html
│  ├─ app.js
│  └─ Dockerfile
│
├─ db/
│  └─ init.sql
│
├─ docker-compose.yml
└─ .env.example
```



---

## Variáveis de Ambiente

Crie um arquivo `.env` com as seguintes variáveis:

```env
# Backend
PORT=3000
CORS_ORIGIN=http://localhost:8080

# PostgreSQL
POSTGRES_USER=seu_usuario
POSTGRES_PASSWORD=sua_senha
POSTGRES_DB=seu_banco
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_NAME=seu_banco
DB_HOST=db
DB_PORT=5432
```

# Como Rodar o Projeto
## Clone o repositório:

```
git clone https://github.com/Guilh3rme/projeto_web_aula_27.git
cd PROJETO_WEB_AULA_27-master
```

# Inicie todos os serviços via Docker Compose

```
docker-compose up --build
```

# Funcionalidades

Listar todos os usuários

Adicionar novos usuários

Atualizar usuários existentes

Excluir usuários

Validação simples:

Nome mínimo 2 caracteres

Email deve conter @

Checagem de saúde da API (GET /api/health)

# Endpoints da API

| Método | Rota            | Descrição                  |
| ------ | --------------- | -------------------------- |
| GET    | /api/health     | Verifica status da API/DB  |
| GET    | /api/users      | Lista todos os usuários    |
| GET    | /api/users/\:id | Retorna usuário por ID     |
| POST   | /api/users      | Cria um novo usuário       |
| PUT    | /api/users/\:id | Atualiza usuário existente |
| DELETE | /api/users/\:id | Remove usuário por ID      |

# Estrutura do Banco de Dados
## Tabela users

| Coluna | Tipo         | Observação          |
| ------ | ------------ | ------------------- |
| id     | SERIAL       | Chave primária      |
| name   | VARCHAR(100) | Obrigatório         |
| email  | VARCHAR(120) | Obrigatório e único |


# Observações

1. O Frontend comunica-se diretamente com a API via fetch.

2. O Docker Compose garante que o backend só inicie depois que o banco estiver saudável.

3. Volumes permitem persistência e atualização instantânea do backend/frontend durante desenvolvimento.





