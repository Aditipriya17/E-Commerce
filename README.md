# E-Commerce Product API

A Spring Boot REST API for a product catalogue, with image upload and keyword search.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/products` | List products |
| GET | `/api/product/{id}` | Get one product |
| GET | `/api/product/{id}/image` | Get the product image |
| GET | `/api/products/search?keyword=` | Search products |
| POST | `/api/product` | Add a product with an image |
| PUT | `/api/product/{id}` | Update a product |
| DELETE | `/api/product/{id}` | Delete a product |

## Tech stack

Java 21 · Spring Boot · Spring Data JPA · H2 in-memory database · Maven

## Run locally

```bash
mvn spring-boot:run
```

Data is stored in memory and is lost when the app stops.

## Next steps

- [ ] Cart and orders
- [ ] JWT authentication
- [ ] Persistent database
- [ ] Validation and tests

## Contact

Aditi Priya · [aditipriya@myyahoo.com](mailto:aditipriya@myyahoo.com)
