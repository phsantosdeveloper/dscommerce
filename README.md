# DSCommerce API

> API REST de e-commerce com Spring Boot, OAuth2/JWT e PostgreSQL

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Sobre

Backend de uma loja virtual com catálogo de produtos, categorias e pedidos. A autenticação usa um servidor OAuth2 próprio que emite tokens JWT, e cada rota é liberada conforme o perfil do usuário (`CLIENT` ou `ADMIN`).

**Destaques:**

- Catálogo paginado com busca por nome
- CRUD de produtos restrito a administradores
- Clientes só acessam os próprios pedidos
- Validação de dados e respostas de erro padronizadas
- Ambiente com Docker Compose

## Tecnologias

Java 25 · Spring Boot 4.1 · Spring Data JPA · Spring Security (OAuth2 + JWT) · PostgreSQL · H2 · Maven · Docker · JUnit 5 / MockMvc

## Como executar

```bash
git clone https://github.com/phsantosdeveloper/dscommerce.git
cd dscommerce
cp .env.example .env   # defina POSTGRES_USER e POSTGRES_PASSWORD
docker compose up --build
```

A API sobe em `http://localhost:8080`. Na primeira execução, carregue os dados de exemplo:

```bash
docker exec -i dscommerce-db psql -U <seu_usuario> -d dscommerce < src/main/resources/import.sql
```

**Sem Docker:** `./mvnw spring-boot:run -Dspring-boot.run.profiles=test` usa o banco H2 em memória e já carrega os dados de exemplo.

## Autenticação

```bash
curl -X POST http://localhost:8080/oauth2/token \
  -u myclientid:myclientsecret \
  -d grant_type=password \
  -d username=alex@gmail.com \
  -d password=123456
```

Envie o token nas rotas protegidas com o header `Authorization: Bearer <token>`.

| Usuário | Senha | Perfis |
| --- | --- | --- |
| `maria@gmail.com` | `123456` | CLIENT |
| `alex@gmail.com` | `123456` | CLIENT, ADMIN |

## Endpoints

| Método | Rota | Acesso |
| --- | --- | --- |
| `GET` | `/products?name=&page=&size=` | Público |
| `GET` | `/products/{id}` | Público |
| `POST` `PUT` `DELETE` | `/products` · `/products/{id}` | ADMIN |
| `GET` | `/categories` | Público |
| `GET` | `/users/me` | CLIENT, ADMIN |
| `GET` | `/orders/{id}` | CLIENT (próprios), ADMIN |
| `POST` | `/orders` | CLIENT |

Exemplo de pedido:

```json
{ "items": [{ "productId": 1, "quantity": 2 }, { "productId": 3, "quantity": 1 }] }
```

**Erros:** `401` sem token · `403` sem permissão · `404` recurso não encontrado · `409` violação de integridade · `422` dados inválidos

## Testes

```bash
SPRING_PROFILES_ACTIVE=test ./mvnw test
```

## Autor

Desenvolvido por [phsantosdeveloper](https://github.com/phsantosdeveloper).
