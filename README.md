#  Introduction to Spring Boot 

##  What is Spring Boot?
Spring Boot is a part of the **Spring Framework** (a Java framework).  
It makes development **easier** and **faster** by providing built-in features and removing the need for complex setup.



### Key Features

- **Embedded Server** → No need to install Tomcat separately.
- **Fast Development** → Less setup, more coding.
- **Auto Configuration** → Default setup for common tasks.
- **Starter Dependencies** → Easy dependency management.

- **Minimal Configuration** → Few properties files instead of large XMLs.
- **Easy Testing** → Spring Boot Test framework included.  

**note:- Spring Boot is indirectly based on Servlets.**


## What is Servlet?
 A Servlet is simply a Java program that lives on a server.
Its job is to listen for requests from the browser (like when you type a URL or click a button) and send back a response (like a web page, JSON, or text).

### What is the relation between Spring Boot and Servlet?
Spring Boot works on top of Servlets.
Servlets are the basic Java programs that handle web requests.
The Spring Framework makes working with Servlets easier, and Spring Boot makes it even faster by adding an inbuilt server (**like Tomcat**) that still uses Servlets inside.

### working with servlet.
![servlet_working.png](servlet_working.png)

### How Servlet Work – Step by Step

1. **Client Request**
    - A user’s browser sends a request to the server.  
      Example: `http://example.com/hello`

2. **Servlet Container**
    - The server (like **Tomcat** or **Jetty**) has a **Servlet Container**.
    - This container manages services and their lifecycle.

3. **Servlet Mapping**
    - The container checks which servlet should handle the request.
    - This is defined in:
        - `web.xml` file, or
        - `@WebServlet` annotation in code.

4. **Service Methods**
    - The servlet’s `service()` method is called.
    - Depending on request type:
        - **GET** request → `doGet()`
        - **POST** request → `doPost()`

5. **Generate Response**
    - The servlet processes the request (fetch data, run logic).
    - Sends back a response (HTML, JSON, plain text, etc.) to the browser.

Request → Tomcat → web.xml mapping → Correct Servlet → Response back to user.

#### note:- Servlet has some challenges that are solved by Spring framework (Spring MVC).

### What are the challenges which exist in servlet and solved by Spring Framework (Spring MVC)?
#### *1. Removal of web.xml :*  
**Issue**-This *web.xml* becomes too large when working on large projects we have several numbers of servlets and thousands of requests, so to map and filter them is too hard.

**Solution**-To solve this issue Spring framework (Spring MVC) introduce Annotations Based configuration.

#### *2. Inversion of Control(IoC) :*
**Issue**- IoC and Dependency injection both are same. We have to manually create and manage objects using new.so here the objects and classes are dependent so to change class and object is too hard.

**Solution**-Spring manages object self, and we use Dependency Injection to get objects where needed.

#### *3. Unit testing is much harder :*
**Issue**-As the object creation depends on servlet, mocks are not easy. Which makes a unit testing process harder.

**Solution**-Spring dependency injection facility makes the Unit testing straightforward.

#### *4. Difficult to manage REST APIs :*
**Issue**-Handing different HTTP methods, request parameters, path mapping makes code a little difficult to understand.

**Solution**-Spring MVC provides an organized approach to handle the request, and it is easy to build RESTful APIs.


## Spring MVC 
### What is Spring MVC?
Spring MVC (Model-View-Controller) is a web framework that is part of the Spring Framework.
It is used to build Java web applications by following the MVC design pattern.

Here’s what that means in easy words:

Model → Holds the application data (like objects, database results).

View → The UI part (like JSP, HTML, or Thymeleaf) that displays data to the user.

Controller → Handles user requests, processes them, and decides which View to show.

### Internal structure and working of Spring MVC?
![Spring MVC Working .png](Spring%20MVC%20Working%20.png)
**steps to work Spring MVC:**

**1.** Browser sends request (e.g., /hello).

**2.** Tomcat (servlet container) gets the request and forwards it to DispatcherServlet and our application always deploy here with WAR (Web ARchive).

**3.** DispatcherServlet asks HandlerMapping: “Which controller handles this URL?” and DispatcherServlet also known as first controller.

**4.** HandlerMapping returns the correct Controller info.

**5.** DispatcherServlet asks the IoC container for that Controller bean (IoC creates it and injects dependencies if needed).

**6.** DispatcherServlet calls the Controller method. The Controller may call Services and Repositories to get data.

**7.** The Controller returns a view name + model (for HTML) or data (JSON).

**8.** If it’s a view, ViewResolver finds the template and renders HTML; if it’s an API, a message converter turns the object into JSON.

**9.** DispatcherServlet sends the final response back to Tomcat, and Tomcat returns it to the browser.

## why need Spring Boot over Spring MVC 

### The challenges which exist on MVC and solved by Spring Boot:
**1. Dependency Management:**
       In the Spring MVC dependency the different versions are also defined if the version is completable then it will run otherwise no, and in Spring MVC need to define dependency.
In the following POM.xml file the version and dependency are defined.

![Spring_MVC_POM_file.png](Spring_MVC_POM_file.png)

but in Spring Boot we have no need to define the different version and dependency, as we can see in the following Spring Boot File.

![Spring_Boot file.png](Spring_Boot%20file.png)

**2. Auto Configuration:**
In Spring MVC we need to separately configure each thing as we can see in the following Spring MVC config file.

![MVC Config .png](MVC%20Config%20.png)

but in Spring Boot we dont need to configure because it configures things of its own as we can see in the following spring file.

![Spring boot Application .png](Spring%20boot%20Application%20.png)

**3. Embedded Server:**

In traditional Spring MVC application, we need to build WAR file, which is a packaged file containing your application's classes,JSP pages,configuration files and dependencies.
Then we need to deploy this WAR file to a servlet container like Tomcat.

But in Spring Boot, Servlet container is already embedded. We don't have to do all these things, need to run the application. 


# Spring Boot project setup:
### These are the following steps to use them can set up Spring Boot in your Idea.

**1.** Install all Pre-requisites things:
- Install JDK 17 or 21 (LTS).
- Install the IDEA (Intellij/Eclipse).
- Install Spring Tools.

  
**2.** Use Spring Initializer:

- Go to https://start.spring.io and fill the follow details.
![Spring Boot setup.png](Spring%20Boot%20setup.png)

**3.** After filling the details import the project in IDEA.
 * Open the project folder and open your project in the IDEA.
 * And open project structure and confirm the java version is right.
 ![project structure.png](project%20structure.png)
 * Then after go to "project>MyProject>src>main>java>MyFirstProjectApplication."
 * And open this file after opening runs the code.
 * in output, you will get Spring Boot logo and Spring Boot versin.


## Spring Boot Layered Architecture:
![Spring Boot Layered Architecture.png](Spring%20Boot%20Layered%20Architecture.png)

### About Spring Boot Layered Architecture working and components:
#### In Layered Architecture have three layers which are:
* **controller Layer :**
    * Handles incoming requests from the browser, Postman, or any API client.
    * Decide which service should handle the request.
    * Send the response back to the client.
    * Uses @RestController or @Controller annotations.
  

* **Service Layer :**
    * Contains business logic (rules of your application).
    * Talks to repositories to get data from DB.
    * Does any required data processing before sending to the controller.
    * Annotated with @Service. 

* **Repository Layer :**
    * Directly communicates with the database.
    * Contains methods for CRUD operations.
    * Annotated with @Repository.
    * Usually extends Spring Data JPA interfaces like JpaRepository.

#### In Layered Architecture have the following Packages which are:
* **DTO (Data transfer object) Packages :**
    DTO have to parts :
    * Request DTO: It maps the data which is coming from the client and outside our component, and this responsibility is of controller layer.
    * Response DTO: The repository layer returns the data to the service layer so the responsibility of it goes to 
* **Utility Packages :**
* **Entity Packages :**
* **Configuration Packages :**




