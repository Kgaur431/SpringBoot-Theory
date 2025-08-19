# Build Tool : Maven -

## what is Maven?
   Maven is a build automation and project management tool for Java which help us in our project like :

   * Downloads all the libraries our project needs.

   * Organizes our code and resources in a standard structure

   * Builds our code into .jar or .war files.

   * Runs tests.

   * Deploys your project.

## Why Do We Need Maven?
Here we are defined what things are changed in project  after Getting Maven , which are :

**Before Maven:**

 * We have to download every library manually (like mysql-connector.jar, spring-core.jar) and store them in a lib folder.

 * We have  to remember which versions worked together.

 * We manually configured the build process (compiling, packaging, testing).

**With Maven:**

 * Just tell Maven which libraries we need (in a file called pom.xml)

 * Maven automatically downloads them (and their dependencies) from the internet.

 * Keeps version management consistent across all developers in our team.

## Maven’s Standard Project Structure :
Maven follow a fix project structure so it make easy to understand the project for all team members
that Structure is mentioned in the below :

![Maven project structure.png](chapter%202/Maven%20project%20structure.png)

* **learningSpringboot**

  * This is the project’s root directory.

  * Contains the **pom.xml** file — Maven’s configuration file that defines dependencies, plugins, and project metadata.

* **src** Folder
  * **main** folder → holds the actual application code.
  * **test** folder → holds the test code. and in the **ApplicationTest.java** unit testing is perform . 

## "pom.xml" file in Maven :
 ### what is pom.xml file ?
A pom.xml file is the Project Object Model file used in Maven, which is a build automation and dependency management tool for Java projects.
it tells to Maven :

* What your project is (name, version, description)

* What dependencies (libraries/frameworks) it needs

* How to build and run it

* What plugins to use for extra features (like Spring Boot running directly from Maven.


 ![merged_screenshots.png](chapter%202/merged_screenshots.png)

### Lets breaks the above code :
![project_tag_xml.png](chapter%202/project_tag_xml.png)

* It specifies the XML schema , also make sure that our XML adheres to correct structure and version defined by maven.

![parent.png](chapter%202/parent.png)
 
* This means our project inherits properties, dependency management, and plugin configurations from another Maven project.
Here, the parent is Spring Boot’s starter parent. 
* If this <parent> filed is not specified,maven by default inherits the configuration from "super.pom"

![project_info.png](chapter%202/projectinfo.png)
* Unique identifier of our project.

![properties.png](chapter%202/properties.png)

* Define key-value pair for configuration.Can be referenced throughout the pom file.

![repositories.png](chapter%202/repositories.png)

* This is from where Maven look for project dependencies and download the artifacts(jars).

![dependencies.png](chapter%202/dependencies.png)

*This is where we declare the dependencies that our project relies on.

![build.png](chapter%202/build.png)

* In Maven, a build is the process of taking our source code and turning it into something usable — like a JAR, WAR, or executable application.

## Maven Project Build lifecycle & phases :
 The Maven Build life cycle is the sequence of steps and phases which follow by the Maven to Build and manage our project .
 These are the following phases of Maven project build lifecycle which are the following :
 
![maven_project_build_lifecycle.png](chapter%202/maven_project_build_lifecycle.png)

* If we want to run a specific goal of a particular phase , then all the goals of previous phases and also current phase goals .
* for example if we want to run " package" phase then here first have to executes all previous phases.
*  Here each package have multiple goals(tasks).
* The "build" element  helps to add a new task inside one of these phases. 

The phases are following :


### 1. Validate (Project Structure)
* **Purpose:** Checks that the project is correctly set up.

* **What happens:** 

  *  Ensures pom.xml is valid
  * Checks that directories like src/main/java exist
  * Makes sure required dependencies are present
**If fails**: The build stops immediately.

We will use the command "mvn validate"  for validate phase.


### 2. Compile (Source Code)
* **Purpose:** Converts .java files into .class bytecode files.

* **What happens:**
  * Source code from src/main/java is compiled
  * Output is stored in target/classes

* **If fails:** Build stops; errors in code must be fixed first.
* We use " mvn compile" command for compile phase.

### 3. Test – Unit Test
* Purpose:
Check that our individual pieces of code (units) behave correctly.

* What Maven Does Here:

  * Looks for test files in src/test/java.

  * Compiles test classes into target/test-classes.

  * Runs them using JUnit or TestNG (by default, Surefire plugin).

  * If any test fails, the build stops unless you explicitly tell Maven to skip tests.
* We use " mvn test" command for test phase.

### 4. Package – Build Deliverable (JAR/WAR)
* Purpose:
Bundle your compiled code + resources into a single deliverable file.

* What Maven Does Here:

  * If our project is jar packaging type: Creates projectname-version.jar.

  * If our project is war packaging type: Creates projectname-version.war (for web apps).

  * Copies resources (.properties, .xml, etc.) from src/main/resources into the JAR/WAR.

  * Stores the packaged file inside target/.
* We use "mvn package" command for package phase.

### 5. Verify – Integrity of Package
* Purpose:
Double-check that the packaged application meets quality standards before it’s distributed.

* What Maven Does Here:

  * Runs integration tests (tests that check how different modules work together).
  * Validates packaging structure (e.g., required files are present).
  * Optionally performs static analysis or security checks (via plugins).
* We use "mvn verify" command for verify phase .  

### 6. Install – Put in Local Repository
* Purpose:
Make our packaged application available for other projects on your machine.

* What Maven Does Here:

  * Copies your JAR/WAR into your local Maven repository:
    ~/.m2/repository/groupId/artifactId/version/

  * Updates the local index so other Maven projects can reference it as a dependency.
* We use "mvn install" command for install phase.

### 7. Deploy – Upload to Remote Repository
* Purpose:
Share your built artifact with other developers or production systems.

* What Maven Does Here:

  * Uses repository credentials to connect to a remote repository (Nexus, Artifactory, Maven Central).

  * Uploads the JAR/WAR and its POM file.

  * Makes it available for anyone with repository access to download.
* We use "mvn deploy" command for deploy phase.


# Spring Boot Annotations :

## @SpringBootApplication :
1. What is @SpringBootApplication?
  * It’s an annotation in Spring Boot. we put it on the main class of our Spring Boot project.
  * It tells Spring Boot:"This is the starting point of our application"

2. Why do we need it?
* Before Spring Boot, we have to write a lot of configuration manually:

   * Enable Spring Boot autoconfiguration .
   * Scan for components
   * Define configuration classes

* Instead of writing three separate annotations:
   * @Configuration
   * @EnableAutoConfiguration
   * @ComponentScan
* Spring Boot created @SpringBootApplication as a shortcut that combines them.  

3. What it actually does:

   * If we write :

    ```java
     @SpringBootApplication
     public class MyApplication 
     {
        public static void main(String[] args) 
       {
          SpringApplication.run(MyApplication.class, args);
         }  
     }
   ```

   * It internally means :

      *   @Configuration  : Marks this as a configuration class (like a blueprint)

      * @EnableAutoConfiguration : Lets Spring Boot automatically configure things based on dependencies in pom.xml

      * @ComponentScan : Tells Spring to search this package & sub-packages for components (Controllers, Services, etc.)

## @controller :

1. What is @Controller?
   * @Controller is an annotation in Spring MVC.

   * It marks a class as a Spring MVC Controller — meaning it can handle HTTP requests and return responses (like HTML pages, JSON, etc.).
2. Why do we use it?
    * Before Spring, handling a web request meant:
         * Writing a servlet manually
         * Mapping URLs manually in web.xml
         * Writing boilerplate code for request and response

    * @Controller lets we skip all that and Instead, we just:

         * Write a Java class
         * Add @Controller
         * Create methods with URL mappings (@RequestMapping, @GetMapping, @PostMapping) 
         * and rest is done by spring.

3. How it works: 
   * When Spring starts:
     * It looks for classes with @Controller (because of @ComponentScan from @SpringBootApplication).
     * It creates beans for those controllers.
     *  It listens for HTTP requests and routes them to the right method in the controller.

## @RestController :
 
1. What is @RestController?

   **@RestController** is an annotation in Spring Boot.

   * It is used on classes that handle **REST API requests**.
   * It tells Spring Boot:
   "This class will handle HTTP requests and return data (like JSON) instead of HTML views."



2. Why do we need it?

Before `@RestController`, we have to use:

```java
@Controller
@ResponseBody
public class MyController { }
```
With @RestController we can simply write:
```
@RestController
public class MyController { ... }
```
Advantages:

* Eliminates the need to write @ResponseBody on each method.

* Makes code cleaner and easier to maintain.

3. How it works
Example:

   ``` java 
   @RestController
   @RequestMapping("/api/users")
   public class UserController {

    @GetMapping("/{id}")
    public UserDTO getUser(@PathVariable Long id) {
        // returns user data in JSON
    }

    @PostMapping
    public UserDTO createUser(@RequestBody UserDTO user) {
        // saves and returns new user data
       }
     }
   ```
*Internally:
  * @Controller → Marks the class as a Spring MVC controller.
  * @ResponseBody → All methods return data directly (JSON/XML) instead of rendering a view.

4.  Extra Points
    * Works with HTTP methods: GET, POST, PUT, DELETE.
    * Often used with @RequestMapping, @GetMapping, @PostMapping for URL mapping.
    * Automatically converts Java objects to JSON using Jackson (built-in library).


## @RequestMapping
1. What is @RequestMapping?

   * @RequestMapping is a Spring MVC annotation that maps HTTP requests (URLs) to specific controller classes or methods.

   * It can define a base URL at the class level and specific paths at the method level.

   * Supports GET, POST, PUT, DELETE, etc.

2. Why do we use it?

     * Before Spring, we have to write servlets and manually map URLs in web.xml.

     * With @RequestMapping, you just write a method, add the mapping, and Spring routes the request automatically.

     * It also allows specifying request method, parameters, headers, and content type.

3. How it works:

     * At startup, Spring scans controllers and registers their @RequestMapping paths in a mapping table.

     * When a request comes in, Spring checks the URL and HTTP method, then calls the matching method.

4. Example:
``` java
@RestController
@RequestMapping("/api") // Class level
public class UserController {

    @RequestMapping(value = "/users", method = RequestMethod.GET)
    public String getUsers() {
        return "List of users";
    }
}
```
Request: GET /api/users → Response: "List of users"

## @GetMapping
 1. What is @GetMapping?
    * Shortcut for @RequestMapping(method = RequestMethod.GET).

    * Handles HTTP GET requests for reading or fetching data.

2. Why do we use it?

   * Cleaner than @RequestMapping and clearly shows a read operation.

3. How it works:

   *  When a GET request matches the specified path, Spring calls the annotated method.

4. Example:
``` java 
@GetMapping("/users")
public String getUsers() {
return "List of users";
} 
```
Example description:

* When the browser or API client sends GET /users, this method returns "List of users" as the response.

## @PostMapping
1. What is @PostMapping?

    * Shortcut for @RequestMapping(method = RequestMethod.POST).

    * Handles HTTP POST requests, usually for creating new resources.

2. Why do we use it?

    * Clearly indicates the method is for adding data.

    * More readable than @RequestMapping.

3. How it works:

   * When a POST request matches the path, Spring runs the method.

4. Example:
``` java
@PostMapping("/users")
public String addUser(@RequestBody String user) {
return "User added: " + user;
}
```
Example description:

* If a client sends POST /users with "John" in the body, the response will be "User added: John".

## @PutMapping

1. What is @PutMapping?

   * Shortcut for @RequestMapping(method = RequestMethod.PUT).

   * Handles HTTP PUT requests for updating resources.

2. Why do we use it?

   * Shows that the method’s purpose is updating data.

   * Shorter and cleaner than @RequestMapping.

3. How it works:

   * When a PUT request hits the path, Spring calls the method.

4. Example:

``` java
@PutMapping("/users/{id}")
public String updateUser(@PathVariable int id, @RequestBody String user) {
return "User " + id + " updated to: " + user;
}
```
Example description:

 * If a client sends PUT /users/5 with "Mike" in the body, the response will be "User 5 updated to: Mike".

## @DeleteMapping

1. What is @DeleteMapping?

   * Shortcut for @RequestMapping(method = RequestMethod.DELETE).

   * Handles HTTP DELETE requests for removing resources.

2. Why do we use it?

   * Makes code clear about delete operations.

   * Avoids verbose mapping syntax.

3. How it works:

   * When a DELETE request matches the path, Spring runs the method.

4. Example:
``` java
@DeleteMapping("/users/{id}")
public String deleteUser(@PathVariable int id) {
return "User " + id + " deleted";
}
```
Example description:

* If a client sends DELETE /users/3, the method will respond with "User 3 deleted".


## @ResponseBody

1. What is @ResponseBody?

  @ResponseBody tells Spring:
     * “Don’t open an HTML page — just send this data back to the browser or client.”
     * The data could be text, JSON, or XML.

2. Why do we use it?

   * Normally, Spring thinks our method returns a view name (like a webpage).

   * If we want to return data instead of a webpage, we use @ResponseBody.

   * It’s very useful when building APIs.

3. How it works:

   * Spring takes the data our method returns.

   * It automatically converts it into JSON, XML, or text (using converters).

   * It sends that directly to the browser or API client.

   * If we use @RestController, you don’t need @ResponseBody — it’s built-in.

Example:
``` java 
@Controller
public class MyController {
    @GetMapping("/hello")
    @ResponseBody
    public String sayHello() {
        return "Hello World!";
    }
  } 
  ```
Example description:

When someone visits http://localhost:8080/hello, they will see just “Hello World!” in the browser — no HTML page is loaded.


## @ResponseEntity
1. What is @ResponseEntity?

   * @ResponseEntity is a special class in Spring that lets we send the whole HTTP response —
       not just the data, but also the status code and headers.

Example: We can send "User not found" with status 404.

    * Why do we use it?

Sometimes we don’t just want to send data — we also need to say:

If the request was successful (200 OK)

If something was not found (404 Not Found)

Or if there was an error (500 Internal Server Error)

With @ResponseEntity, we have full control over what is sent back.

How it works:

You create a ResponseEntity object with:

Body → the data to send

Status code → tells the client if the request was OK or failed

Headers → extra info (optional)

Spring sends this exactly as we define.

Example:

```java
@RestController
public class UserController {

    @GetMapping("/user/{id}")
    public ResponseEntity<String> getUser(@PathVariable int id) {
        if (id == 1) {
            return ResponseEntity.ok("User found: John");
        } else {
            return ResponseEntity.status(404).body("User not found");
        }
    }
}
```

Example description:

* If you go to /user/1, you get "User found: John" with 200 OK.

* If you go to /user/5, you get "User not found" with 404 Not Found.


## @RequestParam
1. What is @RequestParam?

   *  @RequestParam is used to get query parameters from the URL and pass them into our method.

   * Example: In ?name=John&age=25,

   * name and age are query parameters.

2. Why do we use it?

   * Without it, we would have to manually read parameters from HttpServletRequest.

   * @RequestParam automatically extracts the value from the URL and gives it to the method.

3. How it works:

   * We write @RequestParam("parameterName") in the method’s arguments.

   * When someone calls that URL with the parameter, Spring gives its value to your variable.
   
   * we can also set it as optional or give a default value.

4. Example:

```java
@RestController
public class HelloController {

    @GetMapping("/greet")
    public String greet(@RequestParam String name, 
                        @RequestParam(defaultValue = "18") int age) {
        return "Hello " + name + ", age: " + age;
    }
}
```
Example description:

 * If you visit /greet?name=John&age=25 → "Hello John, age: 25"

 * If you visit /greet?name=Mike → "Hello Mike, age: 18" (default age is used)

## @RequestBody
1. What is @RequestBody?

   * @RequestBody is used to read the data sent in the body of an HTTP request (usually JSON or XML) and convert it into a Java object.

   * Spring automatically does the conversion for us.

2. Why do we use it?

   * Without it, we’d have to manually read the request body and parse the JSON/XML ourselves.

   * With @RequestBody, Spring takes care of reading and converting the data.

3. How it works:

   * We add @RequestBody to a method parameter.

   * When a request comes in, Spring:

   * Reads the request body.

   * Converts it to the type we specified (using HttpMessageConverter).

    * Passes it to our method.

Example:
``` java 
@RestController
public class UserController {

    @PostMapping("/user")
    public String addUser(@RequestBody User user) {
        return "User added: " + user.getName();
    }
}

class User {
private String name;
private int age;
// getters & setters
}

```
Example description:

   * If the client sends:
``` java 
{
"name": "John",
"age": 25
}

```

* to POST /user, the User object in the method will automatically have name = "John" and age = 25.

* The response will be "User added: John".

## @PathVariable

1. What is @PathVariable?

   * @PathVariable is used to get values from the URL path and pass them into our method.

Example: In /user/5, the number 5 can be captured as a method parameter.

2. Why do we use it?

   * Without it, we’d have to manually split the URL to get values.

   * @PathVariable automatically extracts the part of the URL we want and gives it to our variable.

3. How it works:

   * We write @PathVariable("variableName") in the method’s arguments.

   * The {variableName} in our @GetMapping or other mapping must match the parameter name.

4. Example:

``` java 
@RestController
public class UserController {

    @GetMapping("/user/{id}")
    public String getUser(@PathVariable int id) {
        return "User ID: " + id;
    }
}
```
Example description:

 * If we visit /user/10 → "User ID: 10"

 * If we visit /user/25 → "User ID: 25"


#  Beans in Spring Boot : 

## what is bean?
* A Bean is an java object that is managed by the Spring container.
* Spring creates it, sets it up (dependencies, configuration), and makes it available in the application.
* Instead of you creating objects manually using new, Spring creates them for you and injects them where needed.

## How to create a Bean?
 Here we have two ways two create Bean , so we can create bean :

   A. By using **@component** Annotation .

   B. By using **@Bean** Annotation .

### 1. Using **@component** Annotation :
* **@Components** is a Spring Boot annotation.
* it follows **"Convention over Configuration "** which means instead of you writing long setup code, Spring will automatically create and manage the object(bean) for us based on rules.
* When we put @Component on a class :
   * spring boot will automatically detect it.
   * It will create an object (bean) of that class.
   * It will keep that object ready for you to use anywhere in the application.
* Other annotations like @Controller, @Service, @Repository are special types of @Component .  

![BeanWith@Component.png](chapter%202/BeanWith%40Component.png)

* In the above example We put @Component at the **User** class so when our spring application start then the spring use @ComponentScan which scan the @Component and its class.
* So the spring will find @Component in User class so it will Create call the default constructor of User class and create the bean of User class .
* This bean is stored in Spring’s IoC container . and in this way the spring use autoconfigure do not need to write manually.

what will happen with this :

![@Component with parameters in constructor.png](chapter%202/%40Component%20with%20parameters%20in%20constructor.png)

 * Here we write @Component so spring wil find this and to create object the spring boot  autoconfigured and try to call default constructor and here not present default constructor so spring  will not able to  pass username and password and create beans(object).
 * So when we will try to our application then it will be failed to run so in this we have to tell when  create user object then pass the username and password so here the @Bean annotation can help.


### 2. Using **@Bean** Annotation :
 * If we are using @Bean to create bean of a class then we have to add external configuration and tell configuration details and use @Configuration which tell to spring that in this class have certain bean method for that you have to create bean also .

![@Bean for bean creation.png](chapter%202/%40Bean%20for%20bean%20creation.png)

Here we use @Bean and also a **createUserBean()** method which of **user** type , Here this is tells that create the bean of user class with default username and default email .


* If we add 2 times the @Bean annotation and methods then spring will create two beans of it.

![two @Bean and method.png](chapter%202/two%20%40Bean%20and%20method.png)
In this case the spring will create one by one two beans with their details and both beans are store and managed by spring container(IOC).

### we have some other questions :
* **How Spring boot finds these Beans?**
* **At what time, these beans get created?**
---
* **A. How Spring boot finds these Beans ?**

  Here we have wo ways:
1. using @ComponentScan annotations , it will scan the specified package and sub-package for classes annotated with @Component,@Service etc.

   ![@ComponentScan.png](chapter%202/%40ComponentScan.png)
  
* Here we use @ComponentScan annotation with a base package where the spring will search the classes to create beans where it finds the @Controller,@Bean,@Component.

* Even if we do not use then it will work because the @SpringBootApplication will run it automatically because it has @ComponentScan annotation.

2. Through Explicit defining of bean via @Bean annotation in @Configuration class.
 
![@Bean with @Configuration class.png](chapter%202/%40Bean%20with%20%40Configuration%20class.png)

---
* **A. How Spring boot finds these Beans ?**
    Here two times are available on which the bean is created which are :
    * Eagerness :
       * Some Beans get created, when we start the application.
       * For example: Beans with Singleton Scope are Eagerly initialized.
    * Lazy :
       * Some Beans get created Lazily, means when they actually needed.
       * For example: Beans with scope like prototype etc. are Lazily initialized or.
       * Or Beans with @Lazy annotation.
      
        ![Lazy Bean creation.png](chapter%202/Lazy%20Bean%20creation.png)

## Life cycle of Bean :
![Lifecycle of bean.png](chapter%202/Lifecycle%20of%20bean.png)

### Step1: 
* During Application Startup , spring boot invokes IOC container (ApplicationContext provides the implementation of IOC container).
* IOC Container, make use of configuration and @ComponentScan to look out for the classes for which beans need to be created.

![invoking IOC container.png](chapter%202/invoking%20IOC%20container.png)
Here the WebApplicationContext is initialization of IOC.

### Step2: Construct Bean :
![construct the bean.png](chapter%202/construct%20the%20bean.png)
  
 As we can see that we create a class User and use @Component, and here we are not define any scope so the Bean will initialize on Eager time means after initialization of IOC Container.

![User named Bean initialisation.png](chapter%202/User%20named%20Bean%20initialisation.png)


### Step3: Inject Dependency into constructed Bean :
* Inject the dependency into the constructed Bean @Autowired ,first look for a bean of the requied type.
* If bean found , spring will inject it . Different ways of injection:
   * Constructor injection.
   * Setter injection.
   * Field injection.
* If bean is not found , spring will create Own and then inject it .

* ![dependency inject of bean.png](chapter%202/dependency%20inject%20of%20bean.png)

### Step4: @PostConstruct  :
If your bean has a method with @PostConstruct, Spring runs it right after all dependencies are injected.

![@PostConstruct.png](chapter%202/%40PostConstruct.png)

### Step5: Use the Bean in our application :
Means, we are using the bean ( or object) to invoke some methods to perform some business logic.

### Step6: Perform any task before Bean is getting destroyed :
 
![Screenshot 2025-08-14 180355.png](chapter%202/Screenshot%202025-08-14%20180355.png)
![Screenshot 2025-08-14 180456.png](chapter%202/Screenshot%202025-08-14%20180456.png)

### Step7: Bean is going to be destroyed.



---

---

# Dependency Injection in Spring Boot : 

![Screenshot 2025-08-15 153544.png](chapter%202/Screenshot%202025-08-15%20153544.png)
## Issues with above class structure :
###  1. Both User and Order class are tightly coupled.
* Suppose , order object creation logic get changes (lets say in future object becomes an interface, and it has many class), then User class has to be change too.
![merged_image of two.png](chapter%202/merged_imageof%20two.png)

### 2. It breaks **Dependency Inversion** rule of SOLID principle.
High-level modules (big-picture logic) should not depend on low-level modules (detailed implementation).
Both should depend on abstractions (interfaces or abstract classes).

* Why this breaks DIP

   * User is the high-level module — it represents some business logic (a user in your system).

   * Order is a low-level module — a specific implementation of something a user might have.

   * By doing new Order(), the User class is directly depending on a concrete implementation (Order), not on an abstraction (like IOrder interface).
  
![Screenshot 2025-08-15 165206.png](chapter%202/Screenshot%202025-08-15%20165206.png)

* **In left side image beaks the Dependency Inversion Principle**
  * What’s happening:

     * The User class creates an OnlineOrder object directly using new OnlineOrder().

     * This means the User class depends on a concrete implementation (OnlineOrder) instead of an abstraction (Order interface).

  * Problem:

     * If you need to switch to OfflineOrder, you must change this class's code.

     * Makes testing harder — you can’t easily inject a mock Order.

     * Tight coupling between User and OnlineOrder.

* **In right side image follows the Dependency Inversion Principle**
  * What’s happening:
     * The User class does not create the Order object itself.

     * Instead, it receives an object that implements the Order interface via constructor injection.

  * This means:

     * The User class depends on the abstraction (Order) instead of the concrete OnlineOrder or OfflineOrder.

     * You can easily pass any implementation (e.g., OnlineOrder, OfflineOrder, MockOrder).

     * Improves flexibility, testability, and follows DIP.
    

### In Spring boot this problem can be solved by Dependency injection :

## What is Dependency Injection ?
 
* Using Dependency Injection , we can make our class independent of its dependencies.
* It helps to remove the dependency on concrete implementation and inject the dependencies from external sources.

![Screenshot 2025-08-15 170814.png](chapter%202/Screenshot%202025-08-15%20170814.png)

Autowired , first look for a bean of the required type.
* if bean found, spring will inject it .
* if not found then first spring will create then after inject it .

### Different way of injection and which one is better ?
* **1. Field injection.**
* **2. Setter injection.**
* **3. Constructor injection.**

#### 1. <u>Filed injection </u>:
* Dependency is set into the fields of the class directly.
* spring uses reflection , it  iterates over the fields and resolved the dependency.
![Screenshot 2025-08-15 173903.png](chapter%202/Screenshot%202025-08-15%20173903.png)

* Advantages:
   Very simple and easy to use.
* Disadvantages:
  * Can not be used with immutable(unchangeable) fields.
   ![Screenshot 2025-08-15 175227.png](chapter%202/Screenshot%202025-08-15%20175227.png)
    But the spring use reflection, and then it ignores the final and any immutability and inject the injection.
  
  * chances of Null Pointer Exception :
  ![Screenshot 2025-08-15 181342.png](chapter%202/Screenshot%202025-08-15%20181342.png)

    Spring injects the order after the object is constructed.

    * If we:

      * Instantiate User manually (e.g., new User()).

      * Or run code before Spring finishes injection,

      * Or forget to start the Spring context in a test,
      then order will still be null, and calling any method on it will cause NPE.
    
  * During unit testing , setting MOCk dependency to this field becomes difficult.
    No Easy Mock Assignment – Private field + no constructor = must use reflection.


#### 2. <u>Setter injection </u>:
Setter Injection is a dependency injection method in Spring where:

* Spring creates the object of your class.

* Then it calls a setter method to inject the required dependency.

* We mark the setter method with @Autowired so Spring knows it should provide the dependency there.

![Screenshot 2025-08-15 183619.png](chapter%202/Screenshot%202025-08-15%20183619.png)

Here, setOrder() is the setter method that Spring uses to pass an Order object into User.

**Advantage :**
* Dependency can be changed any time after the object creation(as object can not be marked as final).
* Easy to testing , as wew can pass mock object in the dependency easily.

**Advantage :**
* Field can not be marked as final(we can not make it immutable).
![Screenshot 2025-08-15 193301.png](chapter%202/Screenshot%202025-08-15%20193301.png)

* Difficult to read and maintain , as per standard ,object should be initialized during object creation , so this might create code readability issue.

#### 3. <u>Constructor injection </u>:
* Dependency get resolved at the time of initialization of the object itself.
* it is recommended to use .

![Screenshot 2025-08-15 194045.png](chapter%202/Screenshot%202025-08-15%20194045.png)

When only 1 constructor is present then using @Autowired on constructor is not mandatory(from spring version 4.3)

![Screenshot 2025-08-15 202042.png](chapter%202/Screenshot%202025-08-15%20202042.png)
![Screenshot 2025-08-15 202146.png](chapter%202/Screenshot%202025-08-15%20202146.png)

When more than 1 constructor is present, then using @Autowired on constructor in mandatory.

![Screenshot 2025-08-15 211427.png](chapter%202/Screenshot%202025-08-15%20211427.png)
![Screenshot 2025-08-15 211726.png](chapter%202/Screenshot%202025-08-15%20211726.png)

<u>**Why constructor injection is recommended  means advantage of constructor injection</u> :**
 1. All mandatory dependencies are created at the time of initialization itself. Make 100% sure that our object is fully initialized with mandatory dependencies.
   * avoid NPE during runtime.
   * Unnecessary null  checks can be avoided too.
    
2. We can create immutable object using constructor injection.

![Screenshot 2025-08-15 215158.png](chapter%202/Screenshot%202025-08-15%20215158.png)

3. Fail Fast : If there is any missing dependency , it will fail during compilation itself rather than during run time.

4.  Unit testing is easy.

#### **<u>Disadvantage of constructor injection</u> :**
* **Too Many Constructor Arguments (Constructor Overload):**

  If a class has many dependencies, the constructor signature can become very long and difficult to manage.
---
### <u> Common issues when dealing with Dependency Injection</u> :
### 1. **Circular Dependency :**
![Screenshot 2025-08-19 134255.png](chapter%202/Screenshot%202025-08-19%20134255.png)
* Order class depends on Invoice,and Invoice class depends on Order.

* Spring tries to create Order, but it needs Invoice, then Spring tries to create Invoice, but it needs Order. And it goes in circles (Order → Invoice → Order → Invoice …) until it finally gives up.


![Screenshot 2025-08-19 134323.png](chapter%202/Screenshot%202025-08-19%20134323.png)
That’s why you see the error :
 “The dependencies of some beans in the application context form a cycle.”
 * <u>**solution </u>:**

1. **<u> we can redesign the code and remove this cycle dependency </u>:**

   Instead of Order and Invoice talking directly, we add a third class: OrderInvoiceService.

   * This class works like a manager/mediator.

   * Order does only its work.

   * Invoice does only its work.

   * The new class (OrderInvoiceService) calls both in the correct order.

   * Circular dependency is gone.
   
 this class will be :
```java
 @Component
public class OrderInvoiceService {
    private final Order order;
    private final Invoice invoice;

    @Autowired
    public OrderInvoiceService(Order order, Invoice invoice) {
        this.order = order;
        this.invoice = invoice;
    }

    public void handleOrderAndInvoice() {
        order.processOrder();      //  call Order’s method
        invoice.generateInvoice(); //  call Invoice’s method
    }
}
```
* This class gets both Order and Invoice from Spring.
* Runs them in the right sequence.


2. **<u> Using @Lazy on @Autowired Annotation </u>:**

Normally, when you use @Autowired, Spring creates the dependency immediately when the application starts,so here we use 
 @Lazy on @Autowired Annotation in any one class , it will say to spring that “Don’t create this dependency immediately. Create it later, only when it is really needed. "

![Screenshot 2025-08-19 183827.png](chapter%202/Screenshot%202025-08-19%20183827.png)

Here:
* First spring will create the bean of Invoice class and here first print the "Invoice initialized" then after the spring will use reflection and go to @Autowired to inject dependencies, but it first goes to @Lazy and create a proxy(fake object which work as order object).
* Then after switch to order class and create order object and print "order initialized" and the after inject the  invoice dependency.

Same as we can also use @Lazy on Setter injection : 

![Screenshot 2025-08-19 200115.png](chapter%202/Screenshot%202025-08-19%20200115.png)

3**<u> Using @PostConstruct </u>:**

![Screenshot 2025-08-19 201930.png](chapter%202/Screenshot%202025-08-19%20201930.png)
![Screenshot 2025-08-19 202920.png](chapter%202/Screenshot%202025-08-19%20202920.png)

Here:
* Spring creates the Invoice object first then constructor runs and prints "Invoice initialized".At this point, the order field inside Invoice is  null.
* Spring creates the Order object then constructor runs and prints "Order initialized".Spring also injects the Invoice dependency into Order (@Autowired invoice).
* After the Order object is fully created and dependencies are injected, Spring calls the method annotated with @PostConstruct .
* Then after initialize() method runs and in this method "invoice.setOrder(this);"
passes  the current Order object (this) to the Invoice bean.
* Now Invoice finally has a reference to Order.


### 2. ** Unsatisfied Dependency :**
![Screenshot 2025-08-19 203315.png](chapter%202/Screenshot%202025-08-19%20203315.png)
![Screenshot 2025-08-19 203352.png](chapter%202/Screenshot%202025-08-19%20203352.png)
![Screenshot 2025-08-19 203416.png](chapter%202/Screenshot%202025-08-19%20203416.png)

* Here as we can see that here User class have Order Dependency and the Order is a interface and it is implemented by OnlineOrder and OfflineOrder classes. 
So spring have no idea which one class should be injected first as Order Dependency.

* That is why here the exception "UnsatisfiedDependencyException" occurs while starting the application.

Here We have two solutions to fix this issue:
1. **@Primary annotation :** With the help of this annotation we give the first priority to the class to be injected as dependency.

![Screenshot 2025-08-19 204637.png](chapter%202/Screenshot%202025-08-19%20204637.png)

In OnlineOrder class we use @Primary so first will inject this class then after OfflineOrder class will inject.

2. **@Qualifiers annotation:**
@Qualifier is used  to resolve confusion when multiple beans of the same type exist,It tells Spring: “Inject this exact bean, not the others.”

![Screenshot 2025-08-19 205712.png](chapter%202/Screenshot%202025-08-19%20205712.png)
 
Here first OfflineOrder class object inject first then after OnlineOrder class object



---

