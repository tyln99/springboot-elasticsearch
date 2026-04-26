# Elasticsearch Demo - Spring Boot Application

A Spring Boot demonstration application showcasing Elasticsearch integration using Spring Data Elasticsearch.

## Build Commands

### Install Dependencies
```bash
./mvnw clean install
```

### Build the Project
```bash
./mvnw clean package
```

### Build Without Running Tests
```bash
./mvnw clean package -DskipTests
```

### Clean Build Artifacts
```bash
./mvnw clean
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
./mvnw test -Dtest=DemoElasticsearchApplicationTests#methodName
```

### Run Tests with Coverage
```bash
./mvnw clean test jacoco:report
```

## Development Commands

### Start Elasticsearch and Kibana (Required)
```bash
docker-compose up -d
```

### Stop Elasticsearch and Kibana
```bash
docker-compose down
```

### Start the Application
```bash
./mvnw spring-boot:run
```

The application will start on `http://localhost:8080`

### Access Kibana Dashboard
```
http://localhost:5601
```

### Access Elasticsearch
```
http://localhost:9200
```

### Hot Reload Development
Spring Boot DevTools is not explicitly configured, but you can add it to pom.xml for auto-restart on code changes.

### API Testing
Use the `demo.http` file with IntelliJ IDEA's HTTP Client or similar tools to test the REST endpoints:
- POST `/product-list` - Create a product
- POST `/product-list/bulk` - Create multiple products
- PUT `/product-list/{id}` - Update a product
- GET `/product-list` - Get all products
- GET `/product-list/find-by-name?name={name}` - Search by name
- GET `/product-list/search-by-description?description={desc}` - Search by description
- GET `/product-list/search-by-comment-user?user={user}` - Search by comment user
- GET `/product-list/search-by-comment?comment={comment}` - Search by comment text

## Project Structure

```
.
├── src/
│   ├── main/
│   │   ├── java/com/example/demoelasticsearch/
│   │   │   ├── controller/          # REST API controllers
│   │   │   ├── entity/               # Elasticsearch document entities
│   │   │   ├── repository/           # Spring Data Elasticsearch repositories
│   │   │   ├── service/              # Business logic services
│   │   │   └── DemoElasticsearchApplication.java  # Main application entry point
│   │   └── resources/
│   │       └── application.yaml      # Application configuration
│   └── test/
│       └── java/com/example/demoelasticsearch/
│           └── DemoElasticsearchApplicationTests.java  # Integration tests
├── .mvn/                             # Maven wrapper configuration
├── docker-compose.yaml               # Elasticsearch and Kibana setup
├── demo.http                         # HTTP request samples for API testing
├── mvnw / mvnw.cmd                  # Maven wrapper scripts
└── pom.xml                          # Maven project configuration
```

### Key Directories

- **controller/** - REST API endpoints exposing product search and CRUD operations
- **entity/** - Domain models annotated with `@Document` for Elasticsearch indexing
- **repository/** - Spring Data Elasticsearch repositories with custom query methods
- **service/** - Business logic layer between controllers and repositories
- **resources/** - Configuration files (application.yaml)

## Architecture Notes

### Technology Stack
- **Spring Boot 3.4.3** - Application framework
- **Java 17** - Programming language
- **Spring Data Elasticsearch** - Elasticsearch integration layer
- **Elasticsearch 8.7.1** - Search and analytics engine
- **Kibana 8.7.1** - Elasticsearch visualization (optional)
- **Lombok** - Reduces boilerplate code with annotations
- **Maven** - Build and dependency management

### Key Design Patterns

#### Repository Pattern
Uses Spring Data Elasticsearch's repository abstraction:
```java
public interface ProductRepository extends ElasticsearchRepository<Product, String> {
    List<Product> findByName(String name);
    List<Product> findByDescription(String description);
    List<Product> findByComments_user(String user);
}
```

Spring Data automatically implements these methods based on naming conventions.

#### Document Mapping
Entities are annotated with `@Document` to map to Elasticsearch indices:
- `@Document(indexName = "products")` - Maps to the "products" index
- `@Field(type = FieldType.Text)` - Defines field types and analyzers
- `@Id` - Marks the document identifier

#### Nested Objects
The `Product` entity includes a nested `Comment` structure demonstrating Elasticsearch's nested document capabilities.

### Elasticsearch Configuration
- **Connection**: `localhost:9200` (configured in application.yaml)
- **Security**: Disabled for development (xpack.security.enabled=false)
- **Logging**: TRACE level for Elasticsearch client debugging
- **Repositories**: Enabled via `spring.data.elasticsearch.repositories.enabled: true`

### Important Dependencies
- `spring-boot-starter-data-elasticsearch` - Core Elasticsearch integration
- `spring-boot-starter-web` - REST API support
- `lombok` - Code generation (@Data, @AllArgsConstructor, etc.)
- `spring-boot-starter-test` - Testing framework

## Code Style

### Lombok Usage
Heavily uses Lombok annotations to reduce boilerplate:
- `@Data` - Generates getters, setters, toString, equals, hashCode
- `@NoArgsConstructor` - Generates no-argument constructor
- `@AllArgsConstructor` - Generates all-argument constructor

### Naming Conventions
- **Packages**: lowercase, domain-based (controller, service, repository, entity)
- **Classes**: PascalCase (ProductController, ProductService)
- **Methods**: camelCase (findByName, searchByDescription)
- **Repository Methods**: Follow Spring Data naming conventions (findBy*, searchBy*)

### Annotations
Standard Spring annotations are used:
- `@SpringBootApplication` - Main application class
- `@RestController` - REST API controllers
- `@Service` - Service layer components
- `@Repository` (implicit) - Repository interfaces
- `@Document` - Elasticsearch document mapping
- `@Field` - Elasticsearch field configuration

### Package Organization
Follows Spring Boot best practices:
```
com.example.demoelasticsearch/
├── controller/    # Web layer
├── service/       # Business layer
├── repository/    # Data access layer
└── entity/        # Domain models
```

### Configuration
- **Format**: YAML (application.yaml)
- **Environment-specific**: Can be extended with application-{profile}.yaml
- **Properties**: Organized by feature (spring.elasticsearch, logging)

### Code Formatting
No explicit formatter configuration found. Recommended to use:
- Default IntelliJ IDEA Java formatter, or
- Google Java Style Guide, or
- Add a `.editorconfig` or `checkstyle.xml` for team consistency

### Import Organization
Standard Java import ordering is assumed:
1. java.* imports
2. javax.* imports
3. Third-party imports
4. Project imports
