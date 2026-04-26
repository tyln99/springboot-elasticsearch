# Demo Elasticsearch - Spring Boot Integration

This is a Spring Boot 3.4.3 application demonstrating integration with Elasticsearch using Spring Data Elasticsearch. The application provides a REST API for managing products with full-text search capabilities.

## Build Commands

### Install Dependencies
```bash
./mvnw clean install
```

### Build the Project
```bash
./mvnw clean package
```

### Skip Tests During Build
```bash
./mvnw clean package -DskipTests
```

## Test Commands

### Run All Tests
```bash
./mvnw test
```

### Run a Single Test Class
```bash
./mvnw test -Dtest=DemoElasticsearchApplicationTests
```

### Run a Single Test Method
```bash
./mvnw test -Dtest=DemoElasticsearchApplicationTests#testMethodName
```

## Development Commands

### Start Elasticsearch and Kibana
First, start the required infrastructure using Docker Compose:
```bash
docker-compose up -d
```

This will start:
- Elasticsearch on port 9200
- Kibana on port 5601

### Run the Application
```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`

### Access Services
- **Application API**: http://localhost:8080/product-list
- **Elasticsearch**: http://localhost:9200
- **Kibana**: http://localhost:5601

### Testing API Endpoints
Use the provided `demo.http` file with an HTTP client (IntelliJ, VS Code REST Client) or use curl:
```bash
# Get all products
curl http://localhost:8080/product-list

# Create a product
curl -X POST http://localhost:8080/product-list \
  -H "Content-Type: application/json" \
  -d '{"id":"1","name":"Laptop","description":"Gaming laptop","price":1200.00}'

# Search by name
curl "http://localhost:8080/product-list/find-by-name?name=Laptop"

# Search by description
curl "http://localhost:8080/product-list/search-by-description?description=gaming"
```

### Stop Services
```bash
docker-compose down
```

## Project Structure

```
├── src/
│   ├── main/
│   │   ├── java/com/example/demoelasticsearch/
│   │   │   ├── controller/       # REST API endpoints
│   │   │   │   └── ProductController.java
│   │   │   ├── entity/           # Elasticsearch document models
│   │   │   │   └── Product.java
│   │   │   ├── repository/       # Spring Data Elasticsearch repositories
│   │   │   │   └── ProductRepository.java
│   │   │   ├── service/          # Business logic layer
│   │   │   │   └── ProductService.java
│   │   │   └── DemoElasticsearchApplication.java
│   │   └── application.yaml      # Application configuration
│   └── test/                     # Test classes
├── docker-compose.yaml           # Docker setup for Elasticsearch & Kibana
├── demo.http                     # HTTP request examples for testing
├── pom.xml                       # Maven build configuration
└── mvnw / mvnw.cmd              # Maven wrapper scripts
```

### Directory Purpose

- **controller/**: REST API controllers exposing HTTP endpoints for product operations
- **entity/**: Domain models annotated with `@Document` for Elasticsearch indexing
- **repository/**: Spring Data Elasticsearch repositories with custom query methods
- **service/**: Business logic layer mediating between controllers and repositories

## Architecture Notes

### Technology Stack
- **Spring Boot 3.4.3**: Application framework
- **Java 17**: Required Java version
- **Spring Data Elasticsearch**: Elasticsearch integration with repository abstractions
- **Lombok**: Reduces boilerplate code with annotations (`@Data`, `@AllArgsConstructor`, etc.)
- **Maven**: Build and dependency management

### Key Patterns

#### Layered Architecture
The application follows a standard three-tier architecture:
1. **Controller Layer** (`@RestController`): Handles HTTP requests/responses
2. **Service Layer** (`@Service`): Contains business logic
3. **Repository Layer** (Spring Data): Data access abstraction for Elasticsearch

#### Elasticsearch Integration
- **Document Mapping**: `@Document` annotation defines index name on entities
- **Field Types**: `@Field` annotations specify Elasticsearch field types (`Keyword`, `Text`) and analyzers
- **Repository Pattern**: Extends `ElasticsearchRepository<Product, String>` for CRUD and custom queries
- **Derived Query Methods**: Method names like `findByName()` are automatically implemented by Spring Data

#### Search Capabilities
The application demonstrates various Elasticsearch search patterns:
- **Exact match**: `findByName()` for keyword fields
- **Full-text search**: `findByDescription()` for text fields with analyzers
- **Nested queries**: `findByComments_user()` searches within nested comment objects
- **Custom queries**: Commented example shows native Elasticsearch query DSL with fuzziness

### Configuration
- **Elasticsearch Connection**: Configured in `application.yaml` at `spring.elasticsearch.uris`
- **Index Management**: Automatic index creation via Spring Data Elasticsearch
- **Logging**: Enhanced logging for Elasticsearch client operations (TRACE/DEBUG level)

### Docker Setup
The `docker-compose.yaml` provides:
- Elasticsearch 8.7.1 in single-node mode
- Kibana 8.7.1 for data visualization
- Disabled security for development simplicity
- Persistent volume for Elasticsearch data

## Code Style

### Java Conventions
- **Package Structure**: Organized by layer (controller, service, repository, entity)
- **Naming**: 
  - Classes use PascalCase
  - Methods use camelCase
  - Repository methods follow Spring Data naming conventions (`findBy*`, `searchBy*`)

### Lombok Usage
The project extensively uses Lombok annotations:
- `@Data`: Generates getters, setters, toString, equals, and hashCode
- `@NoArgsConstructor` / `@AllArgsConstructor`: Constructor generation
- `@RequiredArgsConstructor`: Constructor for final fields (dependency injection)

### Spring Annotations
- `@SpringBootApplication`: Main application entry point
- `@RestController`: Marks controller classes
- `@RequestMapping`: Base path mapping
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`: HTTP method mappings
- `@RequestBody`, `@RequestParam`, `@PathVariable`: Parameter binding

### Elasticsearch Annotations
- `@Document(indexName = "...")`: Maps entity to Elasticsearch index
- `@Id`: Marks the document identifier field
- `@Field(type = FieldType.*, analyzer = "...")`: Defines field mappings

### Formatting
This project follows standard Java/Spring Boot conventions. Maven enforces build standards through the Spring Boot Maven Plugin.

### Best Practices
- Use constructor injection with `@RequiredArgsConstructor` for dependencies
- Keep controllers thin - delegate business logic to service layer
- Leverage Spring Data's derived query methods when possible
- Use meaningful names for search methods that reflect query intent
