# Sales Guru+

A graduate software engineering project for organizing customer, product and invoice workflows in a web application. It demonstrates business rule implementation, relational persistence and web interface development.

## Features

- Browse companies and products.
- Create products and invoices with customer, representative, sale date and multiple line items.
- View invoice details and handle invalid form submissions.
- Validate quantities, discount ranges, customer relationships and sale dates in the service layer.

## Architecture

```mermaid
flowchart TD
  UI[Thymeleaf pages] --> C[Page controllers]
  API[API controllers] --> S[Services]
  C --> S
  S --> R[JPA repositories]
  R --> DB[(PostgreSQL)]
```

The diagram summarizes the checked-in application structure. Transactional invoice creation and server-side validation keep business rules separate from presentation. Decimal arithmetic supports monetary calculations.

## Stack

Java 21, Spring Boot 3.5.6, Spring MVC, Spring Data JPA, Spring Security, Thymeleaf, PostgreSQL and Maven. See [Maven configuration](pom.xml), [application source](src/main/java/) and [database scripts](src/main/resources/sql/).

## Local development

Install JDK 21 and configure a disposable PostgreSQL database and local authentication/TLS settings compatible with the application's configuration. Review the SQL scripts and application properties locally; do not reuse or publish embedded credentials or keys. Configuration and schema compatibility must be verified before startup.

From this project directory, use `./mvnw test` and `./mvnw spring-boot:run` on Unix-like systems, or `mvnw.cmd test` and `mvnw.cmd spring-boot:run` on Windows.

## Testing and limitations

The [test source](src/test/java/) includes invoice, item service and application tests. The tests were not executed in this documentation review. Database access, authentication, TLS and startup were not validated.

## Future improvements

Provide safe sample configuration, reproducible database setup, verified screenshots and a documented test run. Capture login, invoice list, invoice creation, invoice detail and validation feedback using synthetic data only.
