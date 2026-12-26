# Layer audit

- A: Pass. There are no repository references in the controllers.
- B: Pass. No service uses ResponseEntity, HttpStatus or org.springframework.http.
- C: Fixed. The sample customer data was moved from `CustomerController.getById` to `CustomerService.getCustomerById`. The product controller methods each call one service method.
- D: Pass. `ProductService` throws `ProductNotFoundException`, and only `GlobalExceptionHandler` turns it into a 404.
- E: Pass. `ProductService` depends on the `ProductRepository` interface.
- F: Pass. All injection is done via constructors.
- G: Pass. Services and controllers only hold final collaborators.

# Architecture rationale

## 1. Architecture
The application consists of three layers: `ProductController` processes the HTTP requests, `ProductService` contains the business logic, and `InMemoryProductRepository` stores the data behind the `ProductRepository` interface.

## 2. Quality
The coupling between the business logic and storage is low, as `ProductService` is injected with the `ProductRepository` interface in its constructor and does not mention the concrete class name. Cohesion is high because each class has one job: for example, errors become HTTP responses only in `GlobalExceptionHandler`.

## 3. Evidence
The class diagram in Figure 1 shows the service pointing at the repository interface, and the sequence diagram of POST /products in Figure 2 shows that no layer is skipped. `ProductServiceTest` uses Mockito to mock the repository, and the layer audit above shows that one violation was found and resolved.

## 4. Trade-off
Storage in memory is straightforward, but the data disappears on restart and can't be shared between multiple servers. To move to a database, a new `ProductRepository` implementation would be required and the model classes would need to be made persistence-aware, but the service logic would remain the same.

# Coursework self-audit

| LO | Evidence | Status |
|---|---|---|
| LO1 | `Product`, its two subclasses and `Discountable` | Not sure (validation only covers some fields) |
| LO2 | Controllers and `GlobalExceptionHandler` | Done |
| LO3 | Layer audit, `src/test/java` (23 tests) | Done |
| LO4 | This file and `TESTING-NOTES.md` | Missing sustainability and ethics points |
| LO5 | `docs/diagrams`, `docs/images`, Git history | Missing AI-use notes |

# Still to do

1. Write the sustainability and ethics points (by 9 January 2027).
2. Write the AI-use notes (by 9 January 2027).
3. Check the validation rules against the assessment specification (by 16 January 2027).