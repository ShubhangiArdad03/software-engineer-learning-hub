# SPRING BOOT

### 1) What is Spring Boot?

**1. Spring Boot** is built on the top of the Spring Framework.

1. It makes it easier and faster to create production ready java applications with minimal or zero configuration.
2. It eliminates much of the boilerplate configuration.

### 2) What are the key features of Spring Boot?

#### 1. Auto Configuration

Spring Boot automatically configures the application based on the dependencies present.

**Example:**

If you add Spring Web dependency, Spring Boot automatically configures:

- Embedded Tomcat
- DispatcherServlet
- Jackson JSON support

#### 2. Starter Dependencies

Instead of adding multiple dependencies individually we need to add single starter dependency that includes everything which is needed for a web application.

**Common starters:**

- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-security`
- `spring-boot-starter-test`

#### 3. Embedded Server

It supports embedded servers Apache Tomcat (default), Jetty, Undertow.

No need to install external servers.

#### 4. Production-Ready Features

It provide support for profile and actuator features.

Spring Boot Actuator provides monitoring and management endpoints.

**Spring Profiles** allows you to provide **different configurations for different environments** such as Development (dev), Testing (test), Staging (staging), Production (prod).

#### 5. Externalized Configuration

We can store application settings in `application.properties` or `application.yml` files.

Instead of hardcoding them in the source code.

### 3) Difference between Spring and Spring Boot

### 4) What are Spring Profiles?

1. Spring Profiles provides a way to differentiate application configurations or beans for different environments such as Development (dev), Testing (test), Staging (staging) and Production (prod).
2. Instead of changing the code manually for each environment, Spring loads the configuration for the **active profile** using `spring.profiles.active` property.

### 5) What is @Profile Annotation?

`@Profile` is used to load a bean or a configuration only for a specific environment.

It helps you to manage different settings for different environments such as Development (dev), Testing (test), Staging (staging) and Production (prod).

A bean annotated with `@Profile("dev")` is created only when the dev profile is active.

### 6) What is Actuator?

1. **Actuator** helps you to **monitor and manage your application in production**.
2. It provides ready-made production ready HTTP endpoints to check application health, metrics, configuration, environment details, and more.

### 7) Why use Spring Boot Actuator?

- To Monitor application health using health HTTP endpoint. It checks Database connectivity, Disk space, Redis, Other configured services.
- To View application metrics (CPU, memory, requests, JVM stats).
- To display application Environment properties.
- To Perform audits and logging levels at runtime.
- To Integrate with monitoring tools like **Prometheus**, **Grafana**, and **Elastic Stack**.

## Common Actuator Endpoints

After adding the dependency for actuator and starting the application:

| Endpoint | Description |
| --- | --- |
| `/actuator` | To display all available actuator endpoints |
| `/actuator/health` | To Monitor application health. It checks Database connectivity, Disk space, Redis, Other configured services. |
| `/actuator/info` | To Show Custom application info and metadata |
| `/actuator/metrics` | To View application metrics (CPU, memory usage, requests, JVM stats) |
| `/actuator/env` | To display application Environment properties |
| `/actuator/beans` | To display all Spring beans loaded in the IoC container. |
| `/actuator/mappings` | To display all URL mappings/endpoints available in the application. |
| To View all REST APIs | |
| `/actuator/loggers` | To View and modify logging levels at runtime. |
| `/actuator/threaddump` | To show JVM thread dump |
| `/actuator/heapdump` | To show JVM heap dump |

### 8) What are stereotype Annotations?

1. They are used to mark a class as a Spring-managed bean and to define its role in the application architecture.
2. Spring automatically detects these classes during component scanning and registers them in the IoC container.

### Common Stereotype Annotations

- `@Component` → Generic Spring bean
- `@Service` → Service/business layer bean
- `@Repository` → Data access layer bean
- `@Controller` → Spring MVC controller
- `@RestController` → REST API controller

#### 1. `@Component`

`@Component` is a generic Spring bean annotation.

It used to mark a class as a Spring bean when it does not belong to a specific layer such as service, repository, or controller.

#### 2. `@Service`

`@Service` is used to mark a class as a service layer bean.

It contains business logic.

#### 3. `@Repository`

`@Repository` is used to mark a class or interface as a data access layer bean.

It is responsible for database operations.

It also provides exception translation.

#### 4. `@Controller`

`@Controller` is a Spring MVC annotation.

It used to mark a class as a **web controller**.

It handles incoming HTTP requests and processes them by calling a service layer and returns a **view in the form of HTML/JSP/Thymeleaf page.**

#### 5. `@RestController`

It is a combination of `@Controller` and `@ResponseBody`.

It is used to create **RESTful web services APIs**.

It handles incoming HTTP requests and processes them by calling a service layer and returns data directly in the form of JSON instead of returning a view HTML/JSP page.
