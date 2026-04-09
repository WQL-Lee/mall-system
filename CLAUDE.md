# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The mall project is a comprehensive e-commerce system built with Spring Boot, featuring both frontend (mall-portal) and backend (mall-admin) systems. It's designed as a modular monolith with clear separation of concerns.

## Project Structure

```
mall/
├── mall-common/          # Shared utilities, constants, and common code
├── mall-mbg/            # MyBatis Generator generated database operation code
├── mall-security/       # Spring Security configuration and security utilities
├── mall-admin/          # Backend management system APIs (port 8080)
├── mall-portal/         # Frontend e-commerce system APIs (port 8085)
├── mall-search/         # Elasticsearch-based product search system (port 8081)
└── mall-demo/           # Test/demo code for framework validation
```

## Technology Stack

### Backend
- **Framework**: Spring Boot 2.7.5
- **Java Version**: JDK 8
- **Security**: Spring Security + JWT
- **Database**: MySQL 5.7 + MyBatis
- **Caching**: Redis 7
- **Search**: Elasticsearch 7.17.3
- **Message Queue**: RabbitMQ 3.10.5
- **NoSQL**: MongoDB 5.0
- **File Storage**: MinIO + Aliyun OSS
- **Logging**: Logstash + Kibana
- **API Docs**: Swagger-UI
- **Build Tool**: Maven with Docker plugin

### Frontend (referenced)
- Vue.js + Element UI (admin)
- Vue.js + uni-app (mobile)

## Build and Development Commands

### Maven Commands
```bash
# Build entire project (skip tests for faster builds)
mvn clean package -DskipTests

# Build specific module
mvn clean package -DskipTests -pl mall-admin

# Build with tests
mvn clean package

# Run MyBatis Generator for database code generation
cd mall-mbg && mvn mybatis-generator:generate

# Build Docker images for all modules
mvn clean package docker:build

# Build specific module Docker image
mvn clean package docker:build -pl mall-admin
```

### Docker Commands
```bash
# Start infrastructure services (MySQL, Redis, etc.)
cd document/docker && docker-compose -f docker-compose-env.yml up -d

# Start application services
cd document/docker && docker-compose -f docker-compose-app.yml up -d

# Start both infrastructure and applications
cd document/docker && docker-compose -f docker-compose-env.yml -f docker-compose-app.yml up -d

# View running containers
docker ps

# Check logs for specific service
docker logs mall-admin
docker logs mysql
```

### Running Applications Locally
```bash
# Run mall-admin (backend management system)
cd mall-admin && mvn spring-boot:run
# Access: http://localhost:8080

# Run mall-portal (frontend e-commerce system)
cd mall-portal && mvn spring-boot:run
# Access: http://localhost:8085

# Run mall-search (product search service)
cd mall-search && mvn spring-boot:run
# Access: http://localhost:8081
```

## Testing Commands

```bash
# Run all tests
mvn test

# Run tests for specific module
mvn test -pl mall-admin

# Run single test class
mvn test -Dtest=UserControllerTest

# Run single test method
mvn test -Dtest=UserControllerTest#testLogin

# Skip tests during build (recommended for development)
mvn clean package -DskipTests
```

## Configuration Management

### Environment Profiles
- **dev**: Development environment (default active)
- **prod**: Production environment

### Key Configuration Files
- `application.yml`: Base configuration
- `application-dev.yml`: Development-specific settings
- `application-prod.yml`: Production-specific settings
- `generator.properties`: MyBatis Generator configuration

### Database Configuration
Located in `application-dev.yml`/`application-prod.yml`:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mall?useUnicode=true&characterEncoding=utf-8
    username: root
    password: root
```

## Docker Deployment Architecture

### Infrastructure Services (docker-compose-env.yml)
- **MySQL 5.7**: Database server (port 3306)
- **Redis 7**: Caching and session storage (port 6379)
- **Nginx 1.22**: Web server and reverse proxy (port 80)
- **RabbitMQ 3.9.11**: Message queue (ports 5672, 15672)
- **Elasticsearch 7.17.3**: Search engine (ports 9200, 9300)
- **Logstash 7.17.3**: Log aggregation (port 4560-4563)
- **Kibana 7.17.3**: Log visualization (port 5601)
- **MongoDB 4**: NoSQL database (port 27017)
- **MinIO**: Object storage (ports 9090, 9001)

### Application Services (docker-compose-app.yml)
- **mall-admin**: Backend management system (port 8080)
- **mall-search**: Product search service (port 8081)
- **mall-portal**: Frontend e-commerce system (port 8085)

## Module Dependencies

```
mall-admin depends on:
  - mall-mbg (database operations)
  - mall-security (authentication/authorization)
  - mall-common (shared utilities)

mall-portal depends on:
  - mall-mbg (database operations)
  - mall-security (authentication/authorization)
  - mall-common (shared utilities)

mall-search depends on:
  - mall-mbg (database operations)
  - mall-common (shared utilities)
```

## API Documentation

Swagger UI is available for each service when running:
- mall-admin: http://localhost:8080/swagger-ui/
- mall-portal: http://localhost:8085/swagger-ui/
- mall-search: http://localhost:8081/swagger-ui/

## Key Code Patterns

### Controller Layer
Located in `controller/` packages, annotated with `@RestController`
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public CommonResult<User> getUser(@PathVariable Long id) {
        return CommonResult.success(userService.getUserById(id));
    }
}
```

### Service Layer
Located in `service/` packages, annotated with `@Service`
```java
@Service
public class UserServiceImpl implements UserService {
    @Autowired
    private UserMapper userMapper;

    @Override
    public User getUserById(Long id) {
        return userMapper.selectByPrimaryKey(id);
    }
}
```

### Data Access Layer
Generated by MyBatis Generator in `mall-mbg` module
- Mapper interfaces in `mapper/` packages
- XML mapping files in `resources/mapper/`

### Security Configuration
- JWT-based authentication
- Spring Security configuration in `mall-security` module
- Whitelist URLs configured in `application.yml`

## Database Schema

The project uses MySQL with multiple schemas:
- **mall_ums**: User management system
- **mall_oms**: Order management system
- **mall_pms**: Product management system
- **mall_sms**: Sales/marketing system
- **mall_cms**: Content management system

## Common Development Tasks

### Adding a New API Endpoint
1. Create/update controller in appropriate module
2. Add service method if needed
3. Update Swagger documentation
4. Add security configuration if required

### Database Changes
1. Update database schema (SQL scripts)
2. Regenerate MyBatis code: `cd mall-mbg && mvn mybatis-generator:generate`
3. Update related service/controller code

### Adding New Dependencies
1. Add to parent `pom.xml` dependency management
2. Add to specific module `pom.xml`
3. Run `mvn clean compile` to verify

## Troubleshooting

### Common Issues
- **Port conflicts**: Check if required ports (8080, 8085, 8081) are available
- **Database connection**: Verify MySQL is running and credentials are correct
- **Redis connection**: Ensure Redis container/service is accessible
- **Docker build issues**: Check Docker daemon is running and accessible

### Debug Mode
```bash
# Run with debug logging
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005"

# Remote debug
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 -jar target/mall-admin-1.0-SNAPSHOT.jar
```

## Performance Considerations

- Use Redis caching for frequently accessed data
- Implement pagination for large datasets
- Use Elasticsearch for complex product searches
- Configure connection pooling with Druid
- Enable compression for API responses

## Security Best Practices

- Always validate user input
- Use parameterized queries to prevent SQL injection
- Implement proper authentication and authorization
- Use HTTPS in production
- Regular security dependency updates
- Follow principle of least privilege for database users
