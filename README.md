# First REST API with Spring Boot

A simple REST API for managing products, created for **Exercise 16 – Task 2** (Vistula University).

**Author:** Subhrajit Dey (77751)

## Technologies
- Java
- Spring Boot (Spring Web, Spring Boot DevTools)
- springdoc-openapi (Swagger UI)
- Maven
- IntelliJ IDEA

## Project structure
The application is split into layers, each in its own package under `product`:

- `domain/Product` – the product entity (`id`, `name`)
- `api/request/ProductRequest` – data sent by the client
- `api/response/ProductResponse` – data returned to the client
- `api/ProductController` – REST controller, handles HTTP requests
- `service/ProductService` – business logic
- `repository/ProductRepository` – stores products (in-memory `HashMap`, assigns IDs 1, 2, 3…)
- `support/ProductMapper` – converts between request, entity and response

Request flow: **Controller → Service → Mapper → Repository → Mapper → Controller**

## How to run
1. Open the project in IntelliJ IDEA.
2. Run `FirstRestApiSpringApplication`.
3. The API starts on `http://localhost:8080`.

![App running](screenshots/app-running.png)

## Use cases

### Use case 1 – Create a new product
**Request:** `POST http://localhost:8080/api/v1/products`

**Request body:**
```json
{
  "name": "First product"
}
```

The controller receives the JSON, the service converts it into a `Product`, the repository saves it and assigns the next ID, and the API returns the saved product with status **201 Created**.

**Response body:**
```json
{
  "id": 3,
  "name": "First product"
}
```

(The ID increases with every product created, so it depends on how many requests were sent before.)

![POST request in Swagger](screenshots/post-request.png)

### Use case 2 – Browse and test the API in Swagger UI
**URL:** `http://localhost:8080/swagger-ui/index.html`

Swagger UI generates interactive documentation from the code. It shows the API title and description (set with `@OpenAPIDefinition`), all endpoints and the request/response schemas. The **Try it out** button lets you send requests directly from the browser.

![Swagger UI](screenshots/swagger.png)

## Notes
- Products are stored in memory, so they are lost when the application restarts.
- springdoc-openapi **3.2.0** is used instead of 2.0.0 from the slides, because the project uses Spring Boot 4, which requires the 3.x version.