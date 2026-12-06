# Product Service

A lab exercise: a Spring Boot REST API for managing products, with Spring Data JPA and an in-memory H2 database.

## Tech Stack

- Java 17
- Spring Boot 4.0.2
- Spring Data JPA
- H2 (in-memory database)
- springdoc-openapi (Swagger UI)
- Maven

## Running it

```bash
./mvnw spring-boot:run
```

The service starts on `http://localhost:8080`.

| URL | What it is |
| --- | --- |
| `http://localhost:8080/swagger-ui.html` | Swagger UI to try the endpoints |
| `http://localhost:8080/h2-console` | H2 console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, no password) |

The database lives in memory, so all products are cleared when the service stops.

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/products` | List all products |
| `GET` | `/products/{id}` | Get a product by ID (empty response if it doesn't exist) |
| `POST` | `/products` | Create a product |
| `DELETE` | `/products/{id}` | Delete a product |

Example request body for `POST /products`:

```json
{
  "name": "Keyboard",
  "price": 4500.00
}
```

## Project Structure

```
src/main/java/com/sliit/product_service/
├── ProductServiceApplication.java
├── controller/ProductController.java   REST endpoints
├── model/Product.java                  JPA entity (id, name, price)
└── repository/ProductRepository.java   Spring Data JPA repository
```
