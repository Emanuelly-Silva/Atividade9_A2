# Sistema de Notificações em Tempo Real

Este projeto demonstra três formas de implementar o mesmo sistema em
diferentes níveis de senioridade: **Júnior, Pleno e Sênior**,
evidenciando como a arquitetura evolui conforme a complexidade e
experiência.

------------------------------------------------------------------------

# 1. Júnior

## Passos para desenvolvimento

1.  Criar o **frontend** com **Next.js, React e TypeScript**.
2.  Instalar dependências do projeto.

``` bash
npm install
```

3.  Configurar ferramentas básicas:
    -   Tailwind CSS
    -   ESLint e Prettier
    -   Axios para requisições HTTP
4.  Estruturar o projeto separando:
    -   componentes
    -   páginas
    -   serviços
5.  Implementar funcionalidades básicas:
    -   login e cadastro de usuários
    -   visualização de notificações
6.  Executar a aplicação.

``` bash
npm start
```

## Arquitetura desenvolvida

Arquitetura **simples focada no frontend**, funcionando como uma **SPA
(Single Page Application)**.

### Características

-   aplicação monolítica
-   componentes React reutilizáveis
-   consumo de API externa
-   baixa separação de camadas

### Estrutura do projeto

    frontend
     ├── components
     │   ├── NotificationItem
     │   └── NotificationList
     ├── pages
     │   ├── login
     │   └── dashboard
     ├── services
     │   └── api.js
     └── styles

### Tecnologias

-   Next.js
-   React
-   TypeScript
-   Tailwind CSS
-   Axios

### Fluxo da aplicação

    Usuário
       ↓
    React / Next.js
       ↓
    API externa

------------------------------------------------------------------------

# 2. Pleno

## Passos para desenvolvimento

1.  Criar uma **API backend** utilizando **ASP.NET Core**.
2.  Configurar banco de dados **SQL Server (LocalDB)**.
3.  Integrar **Entity Framework Core** como ORM.
4.  Criar entidades principais:
    -   User
    -   Notification
5.  Criar migrações do banco.

``` bash
dotnet ef migrations add InitialCreate
```

6.  Atualizar banco de dados.

``` bash
dotnet ef database update
```

7.  Implementar endpoints REST.

### Usuários

    GET /api/users
    GET /api/users/{id}
    POST /api/users
    PUT /api/users/{id}
    DELETE /api/users/{id}

### Notificações

    GET /api/notifications
    POST /api/notifications
    PATCH /mark-as-read

8.  Executar a API.

``` bash
dotnet run
```

## Arquitetura desenvolvida

Arquitetura **backend em camadas**, separando responsabilidades do
sistema.

### Camadas

    Controller
       ↓
    Service
       ↓
    Repository
       ↓
    Database

### Estrutura

    API
     ├── Controllers
     │   ├── UsersController
     │   └── NotificationsController
     ├── Services
     │   ├── UserService
     │   └── NotificationService
     ├── Repositories
     ├── Models
     │   ├── User
     │   └── Notification
     └── Database

### Tecnologias

-   ASP.NET Core
-   Entity Framework Core
-   SQL Server
-   C#

### Fluxo da aplicação

    Cliente
       ↓
    Controller
       ↓
    Service
       ↓
    Repository
       ↓
    Banco de dados

------------------------------------------------------------------------

# 3. Sênior

## Passos para desenvolvimento

1.  Separar **frontend e backend** em aplicações independentes.

2.  Configurar banco de dados **PostgreSQL**.

3.  Desenvolver backend com:

    -   Node.js
    -   Express
    -   TypeORM

4.  Implementar autenticação com **JWT**.

5.  Configurar sistema de mensageria com **RabbitMQ**.

6.  Implementar comunicação em tempo real com **WebSocket / Socket.io**.

7.  Desenvolver frontend com **Vue 3 + Vite**.

8.  Configurar variáveis de ambiente.

### Backend

    DB_HOST
    DB_PORT
    DB_USER
    DB_PASSWORD
    JWT_SECRET
    RABBITMQ_URL

### Frontend

    VITE_API_URL
    VITE_WS_URL

9.  Build e execução da aplicação.

``` bash
npm run build
npm start
```

## Arquitetura desenvolvida

Arquitetura **distribuída e orientada a eventos (Event-Driven)**, focada
em escalabilidade e desacoplamento.

### Componentes

    Frontend (Vue)
    Backend API (Node.js)
    RabbitMQ (fila de mensagens)
    PostgreSQL (banco de dados)
    WebSocket Server

### Fluxo de notificações

    Admin cria notificação
            ↓
    API
            ↓
    RabbitMQ
            ↓
    Consumer
            ↓
    WebSocket
            ↓
    Cliente recebe em tempo real

### Estrutura

    Frontend
     └── Vue 3

    Backend
     ├── Controllers
     ├── Services
     ├── Message Queue
     └── WebSocket

    Infraestrutura
     ├── PostgreSQL
     └── RabbitMQ

### Tecnologias

**Backend** - Node.js - Express - TypeORM - RabbitMQ - Socket.io

**Frontend** - Vue 3 - Vite - TypeScript

**Banco de dados** - PostgreSQL
