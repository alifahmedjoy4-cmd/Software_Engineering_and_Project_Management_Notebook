<div align="center">

#  Spring Boot Cognitive Skills Assessment

### Find the bug. Explain it. Fix it.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![REST](https://img.shields.io/badge/REST-API-0A66C2?style=for-the-badge)
![Score](https://img.shields.io/badge/Total-5_Points-success?style=for-the-badge)

### 🔗 GitHub Repo
**https://github.com/alifahmedjoy4-cmd/Software_Engineering_and_Project_Management_Notebook/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT;**

</div>

---

##  Supervised By

**Dr. Ziaur Rahman**<br>
Professor<br>
Department of ICT, MBSTU

## 👤 Submitted By

**Alif Ahmed Joy**<br>
Student ID: IT24015<br>
Department of ICT, MBSTU<br>
3rd Year, 1st Semester (Session 2023-24)

---

##  Assignment Instructions

**Topics:** Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

Each question contains code with one or more errors. Identify ALL errors and explain how to fix them.

**Total:** 10 questions x 0.5 points = 5 points

Submit the `readme.md` file and add the GitHub repo URL on top of the readme.

---

##  Q1. Framework Basics (Main Class)

###  Question

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

> **TASK:** Find the errors. Why will this app fail to start as a Spring Boot application?

### Answer

####  Errors
1. The class is missing `@SpringBootApplication` (which combines `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`).
2. `SpringApplication` is not imported (`org.springframework.boot.SpringApplication`), so it does not even compile.
3. `args` is not passed to `run(...)`, so command-line arguments are ignored.

**Why it fails:** Without `@SpringBootApplication` there is no auto-configuration and no component scanning. Spring does not know the class is a configuration source, so no embedded web server (Tomcat) is configured. The context fails with a message like *"Unable to start ServletWebServerApplicationContext due to missing ServletWebServerFactory bean"*.

####  Fix
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

##  Q2. Annotation: Stereotypes

###  Question

```java
@Repository
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

> **TASK:** Identify the annotation misuse and why OrderRepository cannot be injected. How to fix?

###  Answer

####  Errors
1. `OrderService` is annotated with `@Repository`, but it is a service-layer class. It should be `@Service`. `@Repository` is for the data-access layer (it also enables persistence exception translation).
2. `OrderRepository` has **no stereotype annotation** (`@Repository`/`@Component`), so component scanning never registers it as a bean.

**Why it cannot be injected:** Only beans in the Spring container can be autowired. `OrderRepository` is a plain class, so Spring finds no bean of that type and throws `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException` at startup.

####  Fix
```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

##  Q3. Dependency Injection

###  Question

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```

> **TASK:** What runtime error occurs, and why? Give TWO ways to fix it (hint: constructor injection, lifecycle callback).

###  Answer

**Runtime error:** `NullPointerException` inside the constructor.

**Why:** With field injection, Spring first creates the object by calling the constructor and only afterwards injects `@Autowired` fields. When the constructor calls `gateway.init()`, `gateway` is still `null`.

**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();      // gateway is already injected here
    }
}
```

**Fix 2: Lifecycle callback (`@PostConstruct`)**
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct                // runs after dependency injection is complete
    public void init() {
        gateway.init();
    }
}
```

---

##  Q4. Dependency Injection: Ambiguity

###  Question

```java
public interface Notifier { void send(String msg); }

@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}

@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) { /* sms */ }
}

@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

> **TASK:** What exception is thrown at startup? Explain the cause and provide TWO fixes.

###  Answer

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`), with a message like *"expected single matching bean but found 2: emailNotifier, smsNotifier"*.

**Cause:** `AlertService` asks for a `Notifier`, but two beans (`EmailNotifier` and `SmsNotifier`) implement that interface. Spring cannot decide which one to inject.

**Fix 1: `@Primary`** on the default implementation
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`** at the injection point
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

(Other options: name the parameter `emailNotifier` to match the bean name, or inject `List<Notifier>` to use all of them.)

---

##  Q5. IoC: Bean Configuration

### Question

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {
    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```

> **TASK:** Explain what violates the IoC principle here, and how to correct it. Why might this create multiple instances / bypass the container?

###  Answer

**What violates IoC:** `ReportService` creates the configuration itself with `new AppConfig().dataSource()`. Under Inversion of Control the *container* creates, wires and manages objects, and the class should only declare what it needs.

**Why it bypasses the container / creates multiple instances**
- `new AppConfig()` is a plain object, not the CGLIB-proxied `@Configuration` bean. The proxy is what guarantees singleton scope for `@Bean` methods.
- Every call creates a **new** `HikariDataSource`, meaning a new connection pool each time, which wastes resources and can exhaust database connections.
- The container does not manage this instance, so lifecycle callbacks (`close()`/destroy), property binding and post-processing are skipped, and the pool is never shut down.

**Fix:** let Spring inject the singleton bean.
```java
@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

---

##  Q6. JPA: Entity Mapping

###  Question

```java
@Entity
public class Student {

    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```

> **TASK:** Find AT LEAST THREE errors (syntax and JPA-related). How to fix?

###  Answer

####  Errors
1. Missing semicolon after `private String email`, a **syntax error**.
2. No `@Id` on the `id` field. Every JPA entity must have a primary key, otherwise Hibernate throws *"No identifier specified for entity"*.
3. No `@GeneratedValue`, so the id strategy is undefined (the id would have to be set manually).
4. Missing imports (`jakarta.persistence.*`; `javax.persistence.*` on older Spring Boot 2).
5. No getters/setters, so the data cannot be accessed from outside (needed for JSON serialisation and normal use).

####  Fix
```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name")
    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

##  Q7. JPA: Repository

###  Question

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {

    List<Student> findByNameAndAge(String name);
}
```

> **TASK:** Identify the errors (consider: class vs. interface, generics, derived query method parameters). Rewrite correctly.

###  Answer

####  Errors
1. `StudentRepository` is declared as a **class** and uses `extends`. Spring Data repositories must be **interfaces**, and a class cannot extend an interface.
2. `JpaRepository<Student>` is missing the second generic type, the ID type: `JpaRepository<Student, Long>`.
3. `@Repository` is unnecessary on a Spring Data interface (Spring Data creates the implementation and registers it automatically).
4. `findByNameAndAge(String name)` takes one parameter, but a derived query on `Name` **and** `Age` needs two. The method parameters must match the properties in order. `Student` also needs an `age` field.

####  Fix
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

##  Q8. JDBC

###  Question

```java
public List<String> getNames(String city) throws SQLException {
    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'");

    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    return names;
}
```

> **TASK:** Identify TWO major problems (security and resource management). Rewrite using safe practices (or Spring's JdbcTemplate).

###  Answer

**Problem 1: Security (SQL injection).** The query is built by string concatenation. An input like `' OR '1'='1` returns all users, and worse input can modify or drop data. The fix is a `PreparedStatement` with a `?` parameter.

**Problem 2: Resource management.** `Connection`, `Statement` and `ResultSet` are never closed, which leaks connections. The fix is try-with-resources, which closes them automatically even when exceptions occur.

**Fix A: Plain JDBC (safe)**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix B: Spring `JdbcTemplate`**
```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```
`JdbcTemplate` uses parameter binding and opens/closes all resources itself.

---

##  Q9. REST API: Controller

###  Question

```java
@Controller
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```

> **TASK:** Find the errors. Why will GET /api/users/5 and POST /api/users (JSON body) not behave as expected?

###  Answer

#### Errors
1. `@Controller` is used instead of `@RestController` (or `@ResponseBody`). With `@Controller`, the returned `User` is treated as a **view name**, not written as JSON, which causes a view-resolution error or a 404/500.
2. `getUser(Long id)` has no `@PathVariable`. The `{id}` in the URL is not bound, so `id` is looked up as a plain request parameter and ends up `null`. `GET /api/users/5` therefore calls `findById(null)`.
3. `create(User user)` has no `@RequestBody`. Without it, Spring binds the object from form/query parameters (`@ModelAttribute`), not from the JSON body, so the user's fields come out empty/`null`.
4. (Improvement) Field injection should be replaced with constructor injection. `POST` should return `201 Created`.

####  Fix
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

##  Q10. REST API: HTTP Semantics and Error Handling

###  Question

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }

    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```

> **TASK:** Identify THREE design/code problems (hint: Optional handling, HTTP method/URI convention, response status codes). Rewrite properly.

### 💡 Answer

####  Problems
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist, which produces a **500 Internal Server Error**. It should return **404 Not Found**.
2. **HTTP method / URI convention:** `@PostMapping("/delete/{id}")` puts a verb in the URI and uses POST for deletion. It should be `DELETE /api/products/{id}`.
3. **Response status codes:** `delete` returns the plain string `"deleted"` with `200 OK`, even if the id does not exist. It should return **204 No Content** on success (and 404 if not found).
4. (Improvement) Use constructor injection instead of field injection.

####  Fix
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)                       // 200 OK
                   .orElse(ResponseEntity.notFound().build());    // 404 Not Found
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();             // 404 Not Found
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();                // 204 No Content
    }
}
```

Alternative for `get`: `repo.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));`

---

<div align="center">

###  Thank you for reviewing

Made with  by **Alif Ahmed Joy** · IT24015 · MBSTU

</div>
