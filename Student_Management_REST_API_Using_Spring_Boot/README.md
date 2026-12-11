# Student Management REST API (Spring Boot)

**Author:** Alif Ahmed Joy (ID: IT24015), Department of ICT, MBSTU
**Assignment:** RESTful Application - Student Management REST API Using Spring Boot

A simple RESTful web application that manages student information with CRUD operations.
Data is stored in memory (a `HashMap`), so no database setup is needed.

## Technologies
- Java 17
- Spring Boot 3.3.5 (Spring Web, Bean Validation)
- Maven
- Postman (API testing)

## How to run
Requirements: JDK 17 or newer, Maven (or IntelliJ IDEA).

**Option 1: IntelliJ IDEA**
1. Open the project folder (`File -> Open`, select the folder with `pom.xml`).
2. Wait for Maven to download dependencies.
3. Open `StudentApiApplication.java` and click the green Run button.

**Option 2: Terminal**
```bash
mvn spring-boot:run
```

The server starts at `http://localhost:8080`. Look for `Tomcat started on port(s): 8080` in the console.
Student data is kept in memory, so it is lost when the app stops.

## API endpoints
| Method | Endpoint | Description | Success | Errors |
|---|---|---|---|---|
| POST | `/api/students` | Add a student | 201 Created | 400, 409 |
| GET | `/api/students` | Get all students | 200 OK | - |
| GET | `/api/students/{id}` | Get student by ID | 200 OK | 404 |
| PUT | `/api/students/{id}` | Update student | 200 OK | 400, 404 |
| DELETE | `/api/students/{id}` | Delete student | 200 OK | 404 |

Error codes: `400` invalid input, `404` student not found, `409` duplicate id.

### Sample request (POST / PUT)
```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

### Sample responses
```json
{ "id": 101, "name": "Rahim Ahmed", "email": "rahim@gmail.com", "department": "CSE", "semester": "5th" }
```
Delete: `{ "message": "Student deleted with id: 101" }`

Not found (404): `{ "status": 404, "error": "Not Found", "message": "Student not found with id: 999" }`

## Testing with Postman
1. Start the application.
2. Import `postman/Student-API.postman_collection.json` (the `baseUrl` variable is `http://localhost:8080`).
3. Run the requests in order: Add, Get All, Get by ID, Update, Delete.

Or use curl (Git Bash / Linux / macOS):
```bash
curl -X POST http://localhost:8080/api/students -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Ahmed","email":"rahim@gmail.com","department":"CSE","semester":"5th"}'
curl http://localhost:8080/api/students
curl http://localhost:8080/api/students/101
curl -X PUT http://localhost:8080/api/students/101 -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Uddin Ahmed","email":"rahim.uddin@gmail.com","department":"CSE","semester":"6th"}'
curl -X DELETE http://localhost:8080/api/students/101
```

## Postman screenshots
All five operations are in the `screenshots/` folder:

| Operation | File |
|---|---|
| POST (add student) | `screenshots/01-post.png` |
| GET (all students) | `screenshots/02-get-all.png` |
| GET (by ID) | `screenshots/03-get-by-id.png` |
| PUT (update) | `screenshots/04-put.png` |
| DELETE | `screenshots/05-delete.png` |

![POST](screenshots/01-post.png)
![GET all](screenshots/02-get-all.png)
![GET by id](screenshots/03-get-by-id.png)
![PUT](screenshots/04-put.png)
![DELETE](screenshots/05-delete.png)

## Project structure
```
student-api
|-- pom.xml
|-- README.md
|-- postman/Student-API.postman_collection.json
|-- screenshots/                      (5 Postman screenshots)
`-- src/main
    |-- java/com/example/studentapi
    |   |-- StudentApiApplication.java    entry point
    |   |-- controller/StudentController.java
    |   |-- service/StudentService.java   HashMap storage + logic
    |   |-- model/Student.java            model + validation
    |   `-- exception/                    404, 409, 400 handling
    `-- resources/application.properties
```

## Bonus features implemented
- Proper HTTP status codes (200, 201, 400, 404, 409)
- Input validation with Bean Validation (`@NotBlank`, `@Email`, `@Positive`)
- `ResponseEntity` used for all responses
