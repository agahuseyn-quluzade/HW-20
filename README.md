# Market Place Service - ORM Lesson

Spring Boot REST API for basic marketplace entities: items, categories and brands.
The project demonstrates CRUD operations, JPA relationships and bulk update usage.

## Tech Stack

- Java 21
- Spring Boot 3.4.3
- Spring Web
- Spring Data JPA / JDBC
- PostgreSQL
- Gradle

## Run Locally

Start PostgreSQL:

```bash
docker compose up -d
```

Run the application with the local profile:

```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```

On Windows PowerShell:

```powershell
.\gradlew.bat bootRun --args='--spring.profiles.active=local'
```

Base URL:

```text
http://localhost:8080/api/market-place
```

## Bulk Update

Bulk update is implemented for items and categories. Each request sends a JSON array.
Every object must include an existing `id`; the service loads that entity, updates the fields and persists the list with `saveAll`.

Implementation files:

- `src/main/java/com/abbtech/controller/ItemController.java`
- `src/main/java/com/abbtech/service/impl/ItemServiceImpl.java`
- `src/main/java/com/abbtech/controller/CategoryController.java`
- `src/main/java/com/abbtech/service/impl/CategoryServiceImpl.java`

### Update Multiple Items

Endpoint:

```http
PUT /api/market-place/items/bulk
Content-Type: application/json
```

Example:

```bash
curl -X PUT "http://localhost:8080/api/market-place/items/bulk" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "id": 1,
      "name": "iPhone 15 Pro",
      "price": 2199.99,
      "image": "https://example.com/iphone-15-pro.png",
      "description": "Updated phone description"
    },
    {
      "id": 2,
      "name": "Samsung Galaxy S24",
      "price": 1899.99,
      "image": "https://example.com/galaxy-s24.png",
      "description": "Updated Android phone description"
    }
  ]'
```

### Update Multiple Categories

Endpoint:

```http
PUT /api/market-place/categories/bulk
Content-Type: application/json
```

Example:

```bash
curl -X PUT "http://localhost:8080/api/market-place/categories/bulk" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "id": 1,
      "name": "Electronics",
      "description": "Updated electronics category",
      "image": "https://example.com/electronics.png"
    },
    {
      "id": 2,
      "name": "Accessories",
      "description": "Updated accessories category",
      "image": "https://example.com/accessories.png"
    }
  ]'
```

REST Client examples are also available in `docs/bulk-update.http`.

## Useful Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/market-place/items` | Get all items |
| `POST` | `/api/market-place/items` | Create an item |
| `POST` | `/api/market-place/items/all` | Create multiple items |
| `PUT` | `/api/market-place/items/bulk` | Bulk update items |
| `GET` | `/api/market-place/categories` | Get all categories |
| `POST` | `/api/market-place/categories` | Create a category |
| `PUT` | `/api/market-place/categories/bulk` | Bulk update categories |
| `GET` | `/api/market-place/brands` | Get all brands |
| `POST` | `/api/market-place/brands/items` | Create brand with items |
| `PUT` | `/api/market-place/brands/{id}/items` | Replace brand items |

## Build And Test

```bash
./gradlew clean build
```

On Windows PowerShell:

```powershell
.\gradlew.bat clean build
```
