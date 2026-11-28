# Baozi Store - API REST

Java 17 + Spring Boot 3 + Spring Data JPA + MySQL (ou H2).

## Como rodar
1. Configure o banco em `src/main/resources/application.properties`
   (MySQL: crie o banco `RALV_STORE`; ou use a opção H2).
2. `./mvnw spring-boot:run`  (ou rode `BaoziStoreApplication` na IDE)
3. API em `http://localhost:8080`

## Endpoints
| Método | Rota | Descrição |
|---|---|---|
| POST | /clientes, /produtos, /pedidos | criar |
| GET | /clientes, /produtos, /pedidos | listar todos |
| GET | /{entidade}/{id} | consultar por ID |
| DELETE | /{entidade}/{id} | apagar |
| PUT | /clientes/{id}, /produtos/{id} | atualizar (opcional) |

## Exemplos de JSON
POST /clientes
{ "nome": "SeuNome123456" }

POST /produtos
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }

POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 3 }
