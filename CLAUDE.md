# demo-elasticsearch

A Spring Boot 3.4.3 application demonstrating Elasticsearch integration with a Product search API.

## Build Commands

### Prerequisites
- Java 17 or higher
- Docker and Docker Compose (for Elasticsearch and Kibana)

### Install dependencies
```bash
./mvnw clean install
```

### Build the project
```bash
./mvnw clean package
```

### Start Elasticsearch and Kibana
```bash
docker-compose up -d
```

To verify Elasticsearch is running:
```bash
curl http://localhost:9200
```

## Test Commands

### Run all tests
```bash
./mvnw test
```

### Run a specific test class
```bash
./mvnw test -Dtest=DemoElasticsearchApplicationTests
```

### Run a specific test method
```bash
./mvnw test -Dtest=DemoElasticsearchApplicationTests#testMethodName
```

### Run tests with coverage
```bash
./mvnw clean verify
```

## Development Commands

### Start the application
```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`.

### Start in debug mode
```bash
./mvnw spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"
```

### Hot reload during development
```bash
./mvnw spring-boot:run -Dspring-boot.run.fork=false
```

### Run with specific profile
```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### Test API endpoints
Use the `demo.http` file with an HTTP client (IntelliJ IDEA, VS Code REST Client, etc.) or use curl:

```bash
# Create a product
curl -X POST http://localhost:8080/product-list \
  -H "Content-Type: application/json" \
  -d '{"id":"1","name":"Laptop","description":"Gaming laptop","price":1200.00}'

# Search products
curl http://localhost:8080/product-list/search?name=Laptop
```

### Access Kibana
Visit `http://localhost:5601` to use Kibana for Elasticsearch management and visualization.

## Project Structure

```
.
├── src/
│   ├── main/
│   │   ├── java/com/example/demoelasticsearch/
│   │   │   ├── DemoElasticsearchApplication.java  # Main Spring Boot application
│   │   │   ├── controller/
│   │   │   │   └── ProductController.java         # REST API endpoints
│   │   │   ├── entity/
│   │   │   │   └── Product.java                   # Elasticsearch document model
│   │   │   ├── repository/
│   │   │   │   └── ProductRepository.java         # Elasticsearch repository
│   │   │   └── service/
│   │   │       └── ProductService.java            # Business logic layer
│   │   └── application.yaml                        # Application configuration
│   └── test/
│       └── java/com/example/demoelasticsearch/
│           └── DemoElasticsearchApplicationTests.java  # Test classes
├── docker-compose.yaml                             # Elasticsearch & Kibana setup
├── demo.http                                       # HTTP request examples
├── pom.xml                                         # Maven project configuration
└── mvnw / mvnw.cmd                                 # Maven wrapper scripts
```

### Key Directories
- **`src/main/java/`** - Java source code organized by layer (controller, service, repository, entity)
- **`src/test/java/`** - Test classes following the same package structure
- **`src/main/application.yaml`** - Spring Boot configuration including Elasticsearch connection settings
- **`docker-compose.yaml`** - Local Elasticsearch (port 9200) and Kibana (port 5601) setup

## Architecture Notes

### Technology Stack
- **Spring Boot 3.4.3** - Application framework
- **Spring Data Elasticsearch** - Elasticsearch integration and repository abstraction
- **Elasticsearch 8.7.1** - Search and analytics engine (via Docker)
- **Lombok** - Reduces boilerplate code with annotations
- **Maven** - Build and dependency management

### Architecture Pattern
The application follows a layered architecture:

1. **Controller Layer** (`ProductController`) - Handles HTTP requests and responses
2. **Service Layer** (`ProductService`) - Contains business logic
3. **Repository Layer** (`ProductRepository`) - Elasticsearch data access using Spring Data
4. **Entity Layer** (`Product`) - Domain models annotated as Elasticsearch documents

### Key Design Decisions

**Elasticsearch Document Model**: The `Product` entity is annotated with `@Document(indexName = "products")` and uses:
- `@Id` for document identifier
- `@Field` annotations to specify Elasticsearch field types and analyzers
- Nested `Comment` objects to demonstrate nested document structures

**Repository Pattern**: `ProductRepository` extends `ElasticsearchRepository` which provides:
- CRUD operations out of the box
- Custom query methods following Spring Data naming conventions (e.g., `findByName`, `findByComments_user`)
- Support for complex queries using method name derivation

**Configuration**: 
- Elasticsearch connection configured in `application.yaml` (default: `http://localhost:9200`)
- Debug logging enabled for Elasticsearch client interactions
- Security disabled in Docker Compose for local development simplicity

**Docker Setup**: 
- Single-node Elasticsearch cluster
- Heap size limited to 512MB (suitable for development)
- Persistent volume for data storage

### Important Notes
- Ensure Elasticsearch is running via Docker Compose before starting the application
- The application connects to Elasticsearch on `localhost:9200` by default
- Indexes are created automatically when documents are first saved
- The `demo.http` file contains example API requests for testing

## Code Style

### Java Conventions
- **Package naming**: Lowercase, hierarchical structure (`com.example.demoelasticsearch.controller`)
- **Class naming**: PascalCase (e.g., `ProductController`, `ProductService`)
- **Method naming**: camelCase (e.g., `findByName`, `saveProduct`)
- **Constants**: UPPER_SNAKE_CASE (if any are defined)

### Annotations and Lombok
- Use Lombok annotations to reduce boilerplate:
  - `@Data` - Generates getters, setters, toString, equals, and hashCode
  - `@NoArgsConstructor` / `@AllArgsConstructor` - Constructor generation
- Spring annotations:
  - `@SpringBootApplication` - Main application class
  - `@RestController` - Controller classes
  - `@Service` - Service classes
  - `@Repository` - Repository interfaces (implicit with Spring Data)

### Elasticsearch Annotations
- `@Document` - Marks entity as Elasticsearch document with index name
- `@Id` - Identifies the document ID field
- `@Field` - Configures field type and analyzers

### Code Organization
- One public class per file
- Group related functionality in packages (controller, service, repository, entity)
- Keep configuration in `application.yaml` rather than Java config classes

### Maven Configuration
Defined in `pom.xml`:
- Java source/target version: 17
- Spring Boot parent POM manages dependency versions
- Standard Spring Boot plugin for packaging

### Formatting
This project follows standard Spring Boot conventions. No explicit formatter configuration files are present, so use IDE defaults or standard Java conventions:
- 4 spaces for indentation (not tabs)
- Opening braces on same line
- One statement per line
