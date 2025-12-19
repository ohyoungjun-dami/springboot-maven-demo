# Spring Boot Maven Demo

Minimal Spring Boot (Maven) demo project.

Build and run (PowerShell/Windows):

```powershell
cd springboot-maven-demo
mvn -DskipTests=true clean package
# Run
java -jar target/springboot-maven-demo-0.0.1-SNAPSHOT.jar
# Or run in dev
mvn spring-boot:run
```

VS Code

- Open the workspace: `code springboot-maven-demo/springboot.code-workspace`
- Use Java Extension Pack (Debug / Run) or run the above Maven commands in the terminal.

Endpoint

- GET http://localhost:8080/ -> "Hello, Spring Boot!"

Docker

```powershell
docker build -t springboot-maven-demo .
docker run -p 8080:8080 springboot-maven-demo
```
