Spring Boot Skills Assessment
Identify and then resolve an issue.

[Java] https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white
[Spring Boot] https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white
[JPA] https://img.shields.io/badge/JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white
[REST] https://img.shields.io/badge/REST-API-0A66C2?style=for-the-badge
[Score] https://img.shields.io/badge/Total-5_Points-success?style=for-the-badge

GitHub Repository
https://github.com/alifahmedjoy4-cmd/Software_Engineering_and_Project_Management_Notebook/tree/main/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT
Supervised By:
Dr. Ziaur Rahman
Professor
Department of ICT, MBSTU
Submitted By:

Alif Ahmed Joy
Student ID: IT24015
Department of ICT, MBSTU
3 rd year 1 st semester (2023-24)
Assignment Brief
Topic areas: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API
For each question, identify and explain the issues in the provided code. There may be more than one.
10 x 0.5 = 5 points total
Ensure that you submit a ‘readme.md’ and include the URL of your GitHub repository at the top.
Q1. Framework Fundamentals
Question
```java
package com.example.demo;
public class DemoApplication {
public static void main(String[] args) {
SpringApplication.run(DemoApplication.class);
}
}
```
Investigate the issues. Why will this not run as a Spring Boot application?
Answer
Issues
The class does not have an annotation of @SpringBootApplication. This encompasses THREE annotations - @SpringBootConfiguration, @EnableAutoConfiguration and @ComponentScan.
SpringApplication is not imported (org.springframework.boot.SpringApplication) and so even fails to compile.
The ‘args’ argument is not passed to the run(...) method and so command line arguments are ignored.
Why it does not work
Without @SpringBootApplication there is no auto-configuration and component scanning. Consequently, Spring does not recognise this class as a configuration source and so does not configure an embedded web server e.g. Tomcat. There is then an error such as "Unable to start ServletWebServerApplicationContext due to missing ServletWebServerFactory bean".
Solution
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
Q2. Annotation stereotypes
Question
```java
@Repository
public class OrderService {
@Autowired
private OrderRepository orderRepository;
public List findAll() {
return orderRepository.findAll();
}
}
public class OrderRepository {
public List findAll() { return new ArrayList<>(); }
}
```
Investigate the incorrect annotation. Why can’t OrderRepository be injected? How can this be resolved?
Answer
Issues
Whilst being a service class, OrderService includes a stereotype annotation of @Repository. It should have @Service. @Repository is used on the data access layer (and allows for translation of JPA exceptions).
Furthermore, OrderRepository does not have a stereotype annotation (either @Repository or @Component) and so will never be recognised as a bean via component scanning.
Why injection does not work
Only beans within the Spring container can be autowired. As OrderRepository is simply a class, Spring does not locate a bean of that type and hence at start-up throws an exception of either UnsatisfiedDependencyException or NoSuchBeanDefinitionException.
Solution
```java
@Service
public class OrderService {
private final OrderRepository orderRepository;
public OrderService(OrderRepository orderRepository) {   // constructor injection
this.orderRepository = orderRepository;
}
public List findAll() {
return orderRepository.findAll();
}
}
@Repository
public class OrderRepository {
public List findAll() { return new ArrayList<>(); }
}
```
Q3. Dependency Injection
Question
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
What runtime error occurs and why? Please provide 2 solutions (hints: constructor injection and lifecycle callbacks).
Answer
NullPointerException
Because field injection works by first instantiating an object (via its constructor) and then injecting the @Autowired fields. When the constructor invokes gateway.init(), gateway is still null.
Solution 1 – Constructor injection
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
Solution 2 – Lifecycle callback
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
Q4. Dependency Injection ambiguity
Question
```java
public interface Notifier { void send(String msg); }
@Component
public class EmailNotifier implements Notifier {
public void send(String msg) { /* email / }
}
@Component
public class SmsNotifier implements Notifier {
public void send(String msg) { / sms / }
}
@Service
public class AlertService {
private final Notifier notifier;
public AlertService(Notifier notifier) {
this.notifier = notifier;
}
}
```
What exception is raised? Investigate why and provide 2 solutions.
Answer
Exception
NoUniqueBeanDefinitionException (encapsulated in an UnsatisfiedDependencyException). The error message may resemble “expected single matching bean but found 2: emailNotifier, smsNotifier”.
Reason
AlertService seeks a Notifier. There are 2 implementing beans (EmailNotifier and SmsNotifier) and so Spring cannot determine which to inject.
Solution 1 – Annotate default implementation with @Primary
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```
Solution 2 – Add @Qualifier to injection site
```java
@Service
public class AlertService {
private final Notifier notifier;
public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
this.notifier = notifier;
}
}
```
[Alternatively, the injection parameter can be called ‘emailNotifier’ to correspond with the bean name. Or, all notifiers can be injected via a List.]
Q5. IoC – configuring beans
Question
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
Investigate why this breaches the IoC principle. How can this be resolved? Why may this lead to more than one instance being instantiated and/or avoid use of the IoC container?
Answer
Violation of IoC
ReportService manually instantiates a configuration via new AppConfig().dataSource(). Within an IoC environment, the container is responsible for instantiating, wiring and managing objects. Classes should simply state their requirements.
Why it avoids the IoC container and may instantiate multiple instances
Instantiation is performed using a standard object (not a CGLIB proxied @Configuration bean). It is the proxy that ensures that @Bean methods are singleton.
Every invocation leads to a new HikariDataSource being instantiated. This results in a new connection pool being created each time, which is both inefficient and may cause database connection exhaustion.
As this is not managed by the IoC container, lifecycle callbacks (such as close()/destroy), property injection and post-processing are not carried out. Furthermore, the connection pool is never closed.
Solution
Allow Spring to inject the singleton bean.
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
Q6. JPA – entities
Question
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
Investigate at LEAST 3 issues (both syntactic and JPA related). How can they be resolved?
Answer
Issues
There is no semicolon following the line private String email. This is a syntax issue.
There is no @Id annotation for the id field. All JPA entities require a primary key. Otherwise, Hibernate issues an error of “No identifier specified for entity”.
There is also no @GeneratedValue annotation and so the id type is not defined. Manually assigning values would therefore be required.
Imports are absent (`jakarta.persistence.` and `javax.persistence.` for Spring Boot 2 and earlier versions).
Finally, there are no getter and setter methods. External access to data is therefore not possible (although this is required for JSON serialisation, as well as general usage).
Solution
```java
import jakarta.persistence.;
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
Q7. JPA – repository
Question
```java
@Repository
public class StudentRepository extends JpaRepository {
List findByNameAndAge(String name);
}
```
Investigate issues with this code. Consider aspects including class/interface, generic types and query derivation parameters. Provide a corrected version.
Answer
Issues
StudentRepository is a class and attempts to extend another class. Spring Data repositories however must be interfaces. Classes cannot extend interfaces.
There is no second generic type in JpaRepository for the ID type. It should be JpaRepository.
The @Repository annotation is redundant for a Spring Data interface as Spring Data automatically generates and registers an implementation.
Lastly, the findByNameAndAge(String name) method has just one parameter but a derived query for Name and Age requires 2. Parameter order must correspond with property order. Student also needs an age field.
Solution
```java
public interface StudentRepository extends JpaRepository {
List findByNameAndAge(String name, int age);
}
```
Q8. JDBC
Question
```java
public List getNames(String city) throws SQLException {
Connection conn = DriverManager.getConnection(url, user, pass);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(
"SELECT name FROM users WHERE city = '" + city + "'");
List names = new ArrayList<>();
while (rs.next()) {
names.add(rs.getString("name"));
}
return names;
}
```
Investigate 2 significant issues (security and resource handling). Provide a corrected version using good practice (or Spring’s JdbcTemplate).
Answer
Issue 1 – Security
String concatenation is used to construct the query. Malicious inputs (such as ‘ OR '1'='1) can return all users. More nefarious entries can alter or delete data. A PreparedStatement and ? placeholder should be used to address this.
Issue 2 – Resource handling
Connections, statements and result sets are never closed. Resources so leak. Try-with-resources can be used so that these are automatically closed, even in the presence of exceptions.
Solution A – Secure JDBC
```java
public List getNames(String city) throws SQLException {
String sql = "SELECT name FROM users WHERE city = ?";
List names = new ArrayList<>();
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
Solution B – Spring’s JdbcTemplate
```java
@Repository
public class UserDao {
private final JdbcTemplate jdbcTemplate;
public UserDao(JdbcTemplate jdbcTemplate) {
this.jdbcTemplate = jdbcTemplate;
}
public List getNames(String city) {
return jdbcTemplate.queryForList(
"SELECT name FROM users WHERE city = ?", String.class, city);
}
}
```
JdbcTemplate handles parameter binding and also automatically opens and closes resources.
Q9. REST API – controller
Question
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
Investigate issues. Why will GET /api/users/5 and POST /api/users (with JSON body) not function as anticipated?
Answer
Issues
@Controller has been applied rather than @RestController (or @ResponseBody). Consequently, the User object returned is interpreted as a view name and not as JSON. This will either result in an error relating to view resolution or a 404/500 error.
There is no @PathVariable annotation for getUser(Long id). The {id} path variable is not mapped. Instead, the id request parameter is sought and this is null. Thus, GET /api/users/5 invokes findById(null).
There is no @RequestBody annotation for create(User user). Without this, Spring maps the object from form and/or query string parameters (using @ModelAttribute) rather than from the JSON body. User properties are therefore empty/ null.
Finally, field injection should be changed to constructor injection. And, the POST method should return a 201 Created status.
Solution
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
Q10. REST API – HTTP semantics and Error Handling
Question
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
Investigate 3 issues with this design and/or code (hint: consider optional handling, HTTP method/URL norms and status codes). Provide a correct solution.
Answer
Issues
Optional handling
repo.findById(id).get() raises a NoSuchElementException if the product does not exist. This results in a 500 Internal Server Error. Instead, a 404 Not Found status should be issued.
HTTP method / URL norms
@PostMapping("/delete/{id}") embeds a verb within the URL. Moreover, POST is being used for deletion. It should instead be DELETE /api/products/{id}.
Status codes
Despite the product possibly not existing, delete returns a plain text string (“deleted”) accompanied by a 200 OK status. On successful deletion, 204 No Content should be returned. Again, a 404 status is appropriate if the product is not located.
Finally, constructor injection should be used in preference to field injection.
Solution
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
private final ProductRepository repo;
public ProductController(ProductRepository repo) {
this.repo = repo;
}
@GetMapping("/{id}")
public ResponseEntity get(@PathVariable Long id) {
return repo.findById(id)
.map(ResponseEntity::ok)                       // 200 OK
.orElse(ResponseEntity.notFound().build());    // 404 Not Found
}
@DeleteMapping("/{id}")
public ResponseEntity delete(@PathVariable Long id) {
if (!repo.existsById(id)) {
return ResponseEntity.notFound().build();             // 404 Not Found
}
repo.deleteById(id);
return ResponseEntity.noContent().build();                // 204 No Content
}
}
```
An alternative get solution is repo.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
Thank you for your assessment
Alif Ahmed Joy
IT24015
MBSTU
