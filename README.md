# 🤖 Spring Boot Robot Workshop

Practice building a REST API with Spring Boot using only the **Spring Web** dependency.

You will create a controller that serves greet messages and a list of robots — no database, no extra dependencies, just pure Spring MVC.



---

## Project Setup

2. Choose: **Maven** · **Java** · latest stable Spring Boot
3. Add a single dependency: **Spring Web**
4. Set group `com.ironhack`,


Your main package will be `com.ironhack.robots`. All classes go inside it.

---

## Project Structure

By the end of the exercises your project should look like this:

```
src/main/java/com/ironhack/robots/
├── RobotsApplication.java          ← generated, do not touch
├── model/
│   └── Robot.java
└── controller/
    └── RobotController.java
```

---

## Part 1 — Greet Endpoints

### Exercise 1 — Create the controller and return a greeting

Create the package `controller` and inside it a class `RobotController`.

Tasks:
1. Annotate the class with `@RestController`
2. Add a `@GetMapping("/greet")` method called `greet()` that returns the String `"Hello from the Robot Workshop!"`
3. Run the application and open `http://localhost:8080/greet` in your browser — you should see the message

```java
@RestController
public class RobotController {

    @GetMapping("/greet")
    public String greet() {
        // return your message
    }
}
```

---

### Exercise 2 — Return greetings in multiple languages

Tasks:
1. Add a `@GetMapping("/greets")` method called `greets()` that returns a `List<String>`
2. Build the list inside the method with at least 5 greetings in different languages, for example:
   - `"Hello"` (English)
   - `"Hola"` (Spanish)
   - `"Bonjour"` (French)
   - `"Ciao"` (Italian)
   - `"Olá"` (Portuguese)
3. Open `http://localhost:8080/greets` — Spring serialises the list as a JSON array automatically

```java
@GetMapping("/greets")
public List<String> greets() {
    List<String> greetings = new ArrayList<>();
    // add your greetings
    return greetings;
}
```

---

## Part 2 — The Robot Model

### Exercise 3 — Create the `Robot` class

Create the package `model` and inside it a class `Robot`.

Tasks:
1. Add three fields: `String name`, `String country`, `int weightKg`
2. Write a constructor that takes all three fields as parameters
3. Add a getter for each field: `getName()`, `getCountry()`, `getWeightKg()`

```java
public class Robot {

    // fields

    public Robot(String name, String country, int weightKg) {
        // assign fields
    }

    // getters
}
```

> **Why only getters?** Spring's JSON serialiser (Jackson) reads the fields through getters to build the JSON response. Without them, your response will be an empty `{}`.

---

## Part 3 — Robot Endpoints

### Exercise 4 — Initialise the robot list in the controller

Back in `RobotController`, add a list of robots using a field and the controller's own constructor — the same pattern you used in plain Java.

Tasks:
1. Add a field `private List<Robot> robots`
2. Add a no-argument constructor to `RobotController`, initialise the list, and add at least 4 robots with different names, countries, and weights (kg)

```java
private List<Robot> robots;

public RobotController() {
    robots = new ArrayList<>();
    robots.add(new Robot("Atlas",  "USA",    89));
    robots.add(new Robot("Pepper", "France", 28));
    robots.add(new Robot("Spot",   "USA",    32));
    robots.add(new Robot("Asimo",  "Japan",  54));
}
```

---

### Exercise 5 — Return a single robot and the full list

Tasks:
1. Add a `@GetMapping("/robot")` method called `getRobot()` that returns a single `Robot` — use `robots.get(0)` to pick the first one
2. Add a `@GetMapping("/robots")` method called `getRobots()` that returns the full `List<Robot>`
3. Test both:
   - `http://localhost:8080/robot` → a single JSON object
   - `http://localhost:8080/robots` → a JSON array

---

### Exercise 6 — Find the heaviest robot

Tasks:
1. Add a `@GetMapping("/robots/heaviest")` method called `getHeaviest()` that returns a `Robot`
2. Loop through the list and find the robot with the highest `weightKg`
3. Return it — Spring will serialise it as a JSON object

Pattern to find the maximum:

```java
Robot heaviest = robots.get(0);
for (Robot r : robots) {
    if (r.getWeightKg() > heaviest.getWeightKg()) {
        heaviest = r;
    }
}
return heaviest;
```

---

### Exercise 7 — Find the lightest robot

Tasks:
1. Add a `@GetMapping("/robots/lightest")` method called `getLightest()` that returns a `Robot`
2. Loop through the list and find the robot with the lowest `weightKg`
3. Return it

---

## All Endpoints at a Glance

| Method | URL | Returns |
|--------|-----|---------|
| GET | `/greet` | A single greeting string |
| GET | `/greets` | List of greetings in different languages |
| GET | `/robot` | A single Robot object |
| GET | `/robots` | All robots |
| GET | `/robots/heaviest` | The robot with the highest weight |
| GET | `/robots/lightest` | The robot with the lowest weight |

---

## Tips

- Run the app with the green play button in IntelliJ, or from the terminal: `./mvnw spring-boot:run`
- You can test endpoints in the browser, with [Postman](https://www.postman.com/), or with `curl`:
  ```bash
  curl http://localhost:8080/robots
  ```
- If you see `{}` in the JSON response, your `Robot` class is missing getters
- If the app fails to start, check that port 8080 is not already in use

---

## Bonus Challenges

If you finish early, try these:

- Add a `@GetMapping("/robots/country/{country}")` endpoint that returns only robots from a given country — use `@PathVariable String country` and a for loop to filter
- Add a `@GetMapping("/robots/count")` endpoint that returns the total number of robots as an `int`
- Add a `boolean isActive` field to `Robot` and create a `/robots/active` endpoint that returns only active robots
- Add a `/robots/average-weight` endpoint that returns the average weight as a `double`
- Add a `toString()` method to `Robot` and log each robot to the console on startup with `System.out.println()`

---

Good luck! 🤖
