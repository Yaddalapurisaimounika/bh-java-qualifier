
# BFHL Java Qualifier – Spring Boot Project

This project is my submission for the **BFHL Java Qualifier**.
The application uses **Spring Boot** to automatically:

* Call the **Generate Webhook API**
* Receive the **webhook URL** and **access token**
* Solve the assigned **SQL question**
* Submit the final SQL query to the **Test Webhook API**
* Run everything automatically on application startup

---

## How to Run

1. Make sure you have **Java 17+** and **Maven** installed.
2. Build the project:

```
mvn clean package
```

3. Run the JAR:

```
java -jar target/bfhl-webhook-solver.jar
```

The app will automatically execute the required API calls and submit your SQL answer.

---

## Configuration

Update your details in:

```
src/main/resources/application.yml
```

Set:

* name = sai mounika yaddalapuri
* regNo = 22bce20165
* email = saimounikayaddalapuri@gmail.com
* webhook URLs (already provided)

---

## SQL Answer

Your final SQL query is stored in:

```
final_query.sql
```

The same query is returned by:

```
SqlSolverService.java
```

---

## Project Structure

```
src/main/
pom.xml
final_query.sql
target/
README.md
```

---

## Notes

* No controller endpoints were created (as required).
* Everything runs automatically during startup.
* A runnable JAR is included in the release section.

---

If you want, I can also make an **even shorter** README (5–6 lines).
