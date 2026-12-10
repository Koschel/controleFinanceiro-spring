# Sistema de Controle Financeiro

Aplicação Full Stack desenvolvida com Java e Spring Boot para gerenciamento de finanças pessoais, permitindo o controle de receitas, despesas e acompanhamento do saldo financeiro.

O projeto foi desenvolvido com foco na aplicação de conceitos de desenvolvimento Backend, APIs REST, arquitetura em camadas, persistência de dados e segurança com autenticação JWT.

## Tecnologias utilizadas

### Backend
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA / Hibernate
- Spring Security
- JWT (JSON Web Token)
- Bean Validation
- Maven
- Swagger / OpenAPI

### Banco de dados
- PostgreSQL
- Docker

### Frontend
- HTML5
- CSS3
- JavaScript
- Fetch API
- Chart.js

## Funcionalidades

### Autenticação e segurança
- Cadastro e autenticação de usuários.
- Autenticação utilizando JWT.
- Proteção de endpoints.
- Controle de acesso às movimentações por usuário.
- Isolamento dos dados financeiros de cada usuário.

### Gerenciamento financeiro
- Cadastro de receitas.
- Cadastro de despesas.
- Edição de movimentações.
- Exclusão de movimentações.
- Listagem de movimentações.
- Cálculo automático do saldo financeiro.
- Resumo de receitas e despesas.

### Organização e visualização
- Classificação por categorias.
- Filtro por tipo de movimentação.
- Pesquisa de movimentações.
- Ordenação de registros.
- Gráficos para acompanhamento financeiro.

### Documentação da API
- Documentação dos endpoints com Swagger/OpenAPI.
- Interface para visualizar e testar requisições da API.

## Arquitetura do projeto

O Backend utiliza arquitetura em camadas, separando as responsabilidades da aplicação.

```text
controleFinanceiro/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com.financeiro.controleFinanceiro/
│   │   │       ├── config/
│   │   │       ├── controller/
│   │   │       ├── dto/
│   │   │       ├── exception/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── security/
│   │   │       ├── service/
│   │   │       └── ControleFinanceiroApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── css/
│   │       │   ├── js/
│   │       │   ├── index.html
│   │       │   └── login.html
│   │       │
│   │       ├── templates/
│   │       ├── application.properties
│   │       └── application-example.properties
│   │
│   └── test/
│
├── .gitignore
├── pom.xml
└── README.md
```

**Responsabilidades das camadas:**

- `controller`: recebe e responde às requisições HTTP.
- `service`: concentra as regras de negócio.
- `repository`: realiza o acesso e a persistência dos dados.
- `model`: representa as entidades e enums do sistema.
- `dto`: organiza os dados utilizados na comunicação da API.
- `config`: concentra as configurações da aplicação.
- `exception`: centraliza o tratamento de exceções.

## Banco de dados

O projeto utiliza PostgreSQL para persistência dos dados.

O ambiente de desenvolvimento pode utilizar Docker para executar o banco de dados.

As configurações de conexão são definidas localmente, sem exposição de credenciais no repositório.

## Segurança

A aplicação utiliza Spring Security e JWT para autenticação e autorização.

As requisições aos endpoints protegidos devem utilizar o token de autenticação, garantindo que cada usuário acesse somente suas próprias movimentações financeiras.

## Objetivos de aprendizado

Este projeto permitiu praticar e desenvolver conhecimentos em:

- Desenvolvimento de APIs REST com Java e Spring Boot.
- Arquitetura em camadas.
- Programação orientada a objetos.
- Persistência de dados com Spring Data JPA.
- Consultas e relacionamentos com banco de dados relacional.
- Autenticação e autorização com Spring Security e JWT.
- Validação de dados.
- Tratamento global de exceções.
- Integração entre Backend e Frontend.
- Versionamento de código com Git e GitHub.
- Documentação de APIs com Swagger/OpenAPI.

## 💻 Autor

**Diego Koschel**

Projeto desenvolvido para fins de aprendizado, evolução técnica e construção de portfólio profissional na área de desenvolvimento de software.

GitHub: https://github.com/Koschel