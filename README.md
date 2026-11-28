# First REST API with Spring Boot

A REST API for managing products, created for **Exercise 16 – Task 2** (Vistula University).

**Author:** Subhrajit Dey (77751)

## Technologies
- Java
- Spring Boot (Spring Web, Spring Data JPA, Spring Boot DevTools)
- H2 in-memory database + Hibernate
- springdoc-openapi (Swagger UI)
- Maven, IntelliJ IDEA

## Project structure
- `product/domain/Product` – JPA entity (table `products`)
- `product/api/ProductController` – REST controller
- `product/api/request/ProductRequest`, `UpdateProductRequest` – data sent by the client
- `product/api/response/ProductResponse` – data returned to the client
- `product/service/ProductService` – business logic
- `product/repository/ProductRepository` – Spring Data JPA repository
- `product/support/ProductMapper` – converts between request, entity and response
- `product/support/exception/ProductNotFoundException` – custom exception
- `product/support/ProductExceptionSupplier` – creates the exception
- `product/support/ProductExceptionAdvisor` – `@ControllerAdvice` that returns 404 with a clear message
- `shared/api/response/ErrorMessageResponse` – error message sent to the client

## How to run
1. Open the project in IntelliJ IDEA and run `FirstRestApiSpringApplication`.
2. API: `http://localhost:8080/api/v1/products`
3. Swagger UI: `http://localhost:8080/swagger-ui/index.html`
4. H2 console: `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`, user: `sa`, no password)

![App running](screenshots/app-running.png)

## Endpoints

| Method | URL | Description | Success code |
|---|---|---|---|
| POST | `/api/v1/products` | Create product | 201 Created |
| GET | `/api/v1/products/{id}` | Find product by id | 200 OK |
| GET | `/api/v1/products` | Find all products | 200 OK |
| PUT | `/api/v1/products/{id}` | Update product | 200 OK |
| DELETE | `/api/v1/products/{id}` | Delete product | 204 No Content |

![Swagger UI](screenshots/swagger.png)

## Use cases

### 1. Create a product (POST)
Body: `{"name": "First product"}` → the product is saved and returned with a generated id and status **201 Created**.

![POST](screenshots/post-request.png)

### 2. Find a product by id (GET)
`GET /api/v1/products/1` → returns the product with status **200 OK**. Can be tested in Swagger, Postman or directly in the browser.

![GET by id](screenshots/get-product.png)

### 3. Product not found – exception handling
Requesting, updating or deleting a product that does not exist (e.g. id 99) throws `ProductNotFoundException`. `ProductExceptionAdvisor` catches it and returns **404 Not Found** with a clear message instead of a general error 500:

```json
{ "message": "Product with 99 not found" }
```

![Not found](screenshots/not-found.png)

### 4. Update a product (PUT)
`PUT /api/v1/products/2` with body `{"name": "twoAfterUpdate", "id": 2}` → the name is changed, status **200 OK**.

### 5. Find all products (GET)
`GET /api/v1/products` → returns a list of all products, status **200 OK** (an empty list if there are none).

![GET all](screenshots/get-all.png)

### 6. Delete a product (DELETE)
`DELETE /api/v1/products/1` → the product is removed, status **204 No Content**. Deleting it again returns 404.

![DELETE](screenshots/delete-product.png)

### 7. Database (H2 + Hibernate)
Hibernate creates the `PRODUCTS` table automatically from the `Product` entity (`ID` BIGINT primary key, `NAME` VARCHAR).

![H2 table](screenshots/h2-table.png)

After creating three products, updating product 2 and deleting a duplicate, the database contains:

![H2 database](screenshots/h2-database.png)

## Why does ProductRepository work without any code? (slide 62)
`ProductRepository` is an interface that extends `JpaRepository<Product, Long>`. At startup, Spring Data JPA automatically creates an implementation of this interface (a proxy) and registers it as a bean. `JpaRepository` already declares methods such as `save()`, `findById()`, `findAll()` and `deleteById()`, and Spring Data implements them using Hibernate. So `ProductService` can call these methods even though we did not write them ourselves.

## Notes
- springdoc-openapi **3.2.0** is used instead of 2.0.0 from the slides, because the project uses Spring Boot 4.
- Spring Boot 4 also requires the extra dependency `spring-boot-h2console` for the H2 console to work.
- The H2 database is in-memory, so data is lost when the application restarts.
