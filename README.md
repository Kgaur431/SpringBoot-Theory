# <center><u>Bean Scope</u> :</center>

### Bean Scope :
Bean scope defines the  lifecycle and visibility of a bean within the container. It tells Spring how many instances of a particular bean should be created and how long they should be available. Choosing the right scope allows for efficient resource management, better performance, and optimized memory usage.

### <u>There are the following scope of Bean </u>:

![bean scope types.png](Images/bean%20scope%20types.png)

### 1. <u> Singleton Scope</u>: 
**Definition:**
* The singleton scope is the default scope in Spring. When a bean is defined with @Scope("singleton") (or without specifying any scope), only one instance of that bean is created in the Spring container. This instance is shared across the entire application.
* Eagerly initialized by IOC(means at the time of application startup,object get created).

**Use Case:**
* Singleton beans are suitable for stateless objects, shared resources, and scenarios where only one instance is needed throughout the application. Examples include database connection pools, service classes, and DAO classes.

**Example:**

![singleton scope.png](Images/singleton%20scope.png)
* Because of @Service (which makes it a Spring bean) and the default scope = singleton,

* Spring creates only one object (instance) of SingletonService when the application starts.

* That one object is stored inside the Spring ApplicationContext (Spring’s container).

* So even if 100 controllers or classes need SingletonService, Spring will not create 100 objects. It will create just one.

### 2. <u> Prototype Scope</u>: 
**Definition:**
* The prototype scope creates a new instance of the bean every time it’s requested from the Spring container. To define a bean as prototype, use @Scope("prototype").
* Its lazily initialized , means object is created when its required.

**Example:**

![prototype scope .png](Images/prototype%20scope%20.png)

This means:

* Unlike singleton scope, here Spring does not reuse the bean.

* Every time you hit /prototype → Spring creates a fresh PrototypeBean object with "Initial State".

* We then update that bean’s state with the current timestamp → so every request shows a different value.

* The state is not shared between requests, because each request got a brand-new bean object.

### 3. <u> Request Scope</u>:
**Definition:**
* The request scope is specific to web applications. A new instance of a bean is created for each HTTP request, and it’s discarded once the request is complete. To use request scope, annotate with @Scope("request").

![http request .png](Images/http%20request%20.png)

* **Use Case:**
* Request scope is ideal for request-specific data, such as session tokens, or components that need to carry temporary data within a single HTTP request.

**Example:**

![request scope.png](Images/request%20scope.png)

* In this example, each request to /request-scope generates a new RequestScopedBean, ensuring isolation of data across HTTP requests.



### 4. <u>Session Scope</u>:
**Definition:**
* The session scope creates a new bean instance for each user session in a web application. The bean is available for the duration of the session. To define a bean with session scope, use @Scope("session").
* Its Lazily initialized.

**Use case:**
Session scope is ideal for session-specific data, like user information, preferences, or any data that needs to stay during the session.

**Example:**
![session scope.png](Images/session%20scope.png)

* @Scope("session") → Each user session gets its own SessionScopedBean.

* SessionScopedBean stores data like userName that belongs only to that session.

* When a session starts, the bean is created with default value "Default User".

* When /session-scope API is called, it updates the userName for that session only and returns it.

* Each user/session has a separate bean instance, so data is not shared between users.
 
---

# <Center><u> Dynamic Initialization of @Bean using @Value annotation </u>:</Center>

As we know unsatisfy dependency problem that if there have more object for dependency injection then here spring confused which should be take first or not .
We can see this problem in below example:

![Screenshot 2025-08-19 203315.png](Images/Screenshot%202025-08-19%20203315.png)
![Screenshot 2025-08-19 203352.png](Images/Screenshot%202025-08-19%20203352.png)

To resolve this problem we use @Qualifier , by using this we can tell to spring which object inject.
![Screenshot 2025-08-20 100205.png](Images/Screenshot%202025-08-20%20100205.png)

Here we define the object which inject, but it is designed hardcoded so here OnlineOrder will be injected not OfflineOrder object
So here we have to way to solve this problem which are :

**Solution 1 :**
![Screenshot 2025-08-20 100907.png](Images/Screenshot%202025-08-20%20100907.png)
![Screenshot 2025-08-20 100800.png](Images/Screenshot%202025-08-20%20100800.png)

Here the both online and offline order in same sequence and both have @Qualifiers , and both are singleton so will construct.
Now in user class spring will create user object and here we defined two object for the object injection so the spring will inject corresponding object .

After dependency injection to create the order that which object should be created for this we map wit the help of @PostMapping via the suitable condition.

**Solution 2 :**
Here we will use @Value for dynamic allocation of bean.
![Screenshot 2025-08-20 103623.png](Images/Screenshot%202025-08-20%20103623.png)
![Screenshot 2025-08-20 102334.png](Images/Screenshot%202025-08-20%20102334.png)
![Screenshot 2025-08-20 103833.png](Images/Screenshot%202025-08-20%20103833.png)
![Screenshot 2025-08-20 103320.png](Images/Screenshot%202025-08-20%20103320.png)

In this example both OnlineOrder and OfflineOrder have no any @Component so we wil provide all the information via manual Configuration using Configuration file.
In configuration for dynamic bean creation we use @Value annotation and pass the placeholder "@{isOnlineOrder"} this value is verify from application.properties file value is true or false , According this value the condition will be checked and  spring will create dynamic object. 

Here first the application will start and the User class is singleton scope so object create when application startup , then after inject the dependency according configuration details and condition .

--- 

# <center><u>@ConditionOnProperty Annotation</u> :</center>
This annotation in Spring Boot that says “ Create (or don’t create) a bean based on a property value in application.properties file.

![Screenshot 2025-08-20 113521.png](Images/Screenshot%202025-08-20%20113521.png)
In this example:
* Spring starts the app.

* It sees @Component → creates MySQLConnection, NoSQLConnection, and DBConnection.

* DBConnection asks for both beans → Spring injects them.

* Constructor messages print →

* "initialization of MySQLConnection Bean"

* "initialization of NoSQLConnection Bean"

* Then DBConnection.init() runs → prints whether beans are injected or null (they won’t be null because Spring creates them).

In this above example both beans (MySQLConnection and NoSQLConnection) are always created, even if we don’t need them both and want to create one.
so to resolve this problem we will use @ConditionOnProperty Annotation.

![Screenshot 2025-08-20 112732.png](Images/Screenshot%202025-08-20%20112732.png)
![Screenshot 2025-08-20 112705.png](Images/Screenshot%202025-08-20%20112705.png)
![Screenshot 2025-08-20 112750.png](Images/Screenshot%202025-08-20%20112750.png)

* Here the spring will see the @Component and find the classes DBConnection,MySQLConnection,NoSQLConnection and first spring go to MySQLConnection 
* And here find the @ConditionalOnProperty annotation and here are four arguments from which "prefix" and "value" create a key and verify this key is exist in Application.properties with the "having value"is same or not .
* In MySQLConnection class the key is "sql.connection.enable=true" and it matches so the spring will create object of this class and run the constructor and prints "Initialization of MySQLConnection Bean".
* Then after the spring will check corresponding key of noSQLConnection that is not matches so spring not create this class object.
* Spring go to DBConnection and create the object of this class and then after inject the given dependencies so here MySQLConnection object is created so it inject this dependency but not NoSQLConnection class object and here Autowired(Required=false) so the value of NoSQLConnection object will be "Null".

* After this the init() method in  @PostConstruct annotation will run and will print that :

  **DB Connection Bean Created with dependencies below:**

  **is MySQLConnection object Null: true**
 
  **is NoSQLConnection object Null: false**

**<u>Advantage of @ConditionOnProperty Annotation</u>:**
* Feature Toggle (On/Off switch) means we can easily enable/disable features just by changing application.properties (no code changes needed).
* Avoids Unnecessary Beans means Beans are only created when needed so it  saves memory and improves startup time.

**<u>Disadvantage of @ConditionOnProperty Annotation</u>:**
* Property Misconfiguration Risk mean if someone forgets to set the property correctly in application.properties, the bean won’t load and the app may fail or behave incorrectly.
* Code complexity when overused.
* Multiple bean creation with same Configuration,brings confusion.

---

# <center><u>@Profile Annotation</u> :</center>

### What Are Spring Profiles?
Spring Profiles allow us to define separate configurations for different environments. We can specify which profile is active at runtime, and Spring will load the appropriate beans and configurations based on that active profile. For instance, we can have a set of beans configured for the development environment and another set for production, and Spring will automatically select the correct one.

### Why Use Profiles?
**Profiles are particularly useful for:**

* Environment-Specific Configurations: We may have different data sources, caches, or logging configurations depending on whether we are in development, testing, or production.
* Conditional Bean Loading: Profiles allow us to conditionally load beans depending on the active environment.
* Cleaner Code: Profiles help separate environment-specific logic, making our code cleaner and easier to maintain.

### How to Use Spring Profiles
**Defining Profiles with @Profile Annotation:**

* We can use the @Profile annotation on Spring components (e.g., @Service, @Controller, @Configuration) to specify that those beans should only be created when a specific profile is active.

* Example: Suppose we have two different data sources — one for development and one for production.
  * **Development Data Source:**
  
    ![Screenshot 2025-08-20 133929.png](Images/Screenshot%202025-08-20%20133929.png)
  
  * **Production Data Source:**
  
    ![Screenshot 2025-08-20 133946.png](Images/Screenshot%202025-08-20%20133946.png)

  In this example, Spring will load either the development or production data source configuration based on the active profile.

### Activating Profiles 
We can activate a profile Via application.properties file, and we can activate a profile in our configuration file by setting the "**spring.profiles.active**" property.

![Screenshot 2025-08-20 134852.png](Images/Screenshot%202025-08-20%20134852.png)

### Profile-Specific Configuration Files
* In addition to using the @Profile annotation, Spring Boot supports profile-specific configuration files, which are automatically loaded based on the active profile. We can have different configuration files for different environments.

* **Example of Profile-Specific Configuration Files:**
   * application-dev.properties 
   * application-prod.properties 
   * application-test.properties

* Spring will load these files based on the active profile. If the dev profile is active, application-dev.properties will be loaded in addition to the main application.properties file.
   
   Example:  
 
   ![Screenshot 2025-08-20 141006.png](Images/Screenshot%202025-08-20%20141006.png)
   ![Screenshot 2025-08-20 141018.png](Images/Screenshot%202025-08-20%20141018.png)
  Spring Boot automatically merges the profile-specific configurations with the main configuration, allowing for a clean and environment-specific setup.

### Multi-Profile Support
Spring also supports multi-profile activation, which means you can activate multiple profiles simultaneously by separating them with commas.

Example:

![Screenshot 2025-08-20 141341.png](Images/Screenshot%202025-08-20%20141341.png)
In this case, Spring will activate both the dev and debug profiles, allowing you to load configurations and beans from both profiles at the same time.

### Default Profile
If no profile is explicitly activated, Spring will use the default profile. You can define configurations that apply to all environments unless a specific profile overrides them. Beans and configurations without a @Profile annotation will be loaded in all profiles.



---


# <center><u> Spring Boot AOP(Aspect Oriented Programming)</u>:</center>

* In simple term,it helps to intercept the method invocation.And we can perform some task before and after the method.
* AOP allow us to focus on business logic by handling boilerplate and repetitive code like logging,transaction management etc.
* So , Aspect is a class which handle the repetitive or boilerplate code.
* Help in achieving reusability , maintainability of the code.
* We use it during Logging,transaction management,security etc.

**Before start AOP we need to add this dependency in pom.xml :**

![Screenshot 2025-08-20 162620.png](Images/Screenshot%202025-08-20%20162620.png)


There is a example in which we use AOP:

![Screenshot 2025-08-20 163005.png](Images/Screenshot%202025-08-20%20163005.png)

* Here as we know that our business logic is to hit the api and fetchEmployee() method but before run this method we want to perform a another task .
* So here we create a LoggingAspect clas with @Aspect annotation, and here we have written  "beforeMethod()" method.
* Now i fetch this api and before the invocation of fetchEmployee() method the beforeMethod() will invoke and print "inside beforeMethod Aspect" at log after that it will return "item fetched" at the browser.

So as we can see that before the api fetch  another method interacts.

Here let we understand the Aspect class.

![Screenshot 2025-08-20 170644.png](Images/Screenshot%202025-08-20%20170644.png)

## <u>Pointcut</u> :
 It is an Expression,which tells where an ADVICE should be applied.

### Types of Pointcut:
### 1. Execution : 
matches a particular method in a particular class.
 ````java
   @Before("execution(public String com.conceptandcoding.learningspringboot.Employee.fetchEmployee())")
 ````
       
  * (*)wildcard:matches any single item

    * Matches any return type. 
     ![Screenshot 2025-08-20 175425.png](Images/Screenshot%202025-08-20%20175425.png)

    * Matches any method with single parameter String.
     ![Screenshot 2025-08-20 175651.png](Images/Screenshot%202025-08-20%20175651.png)
    
    * Matches fetchEmployee method that take any single parameter.
     ![Screenshot 2025-08-20 175857.png](Images/Screenshot%202025-08-20%20175857.png)

  * (**..**)wildcard:matches 0 and more item.
    * Matches fetchEmployee method that take any 0 and more parameters.
    
    * ![Screenshot 2025-08-20 180340.png](Images/Screenshot%202025-08-20%20180340.png)
    
    * Matches fetchEmployee method in 'com.conceptandcoding' package and subpackage classes.
     ![Screenshot 2025-08-20 180739.png](Images/Screenshot%202025-08-20%20180739.png)

    * Matches any method in 'com.conceptandcoding' package and subpackage classes.
     ![Screenshot 2025-08-20 180953.png](Images/Screenshot%202025-08-20%20180953.png)

     ![Screenshot 2025-08-20 182019.png](Images/Screenshot%202025-08-20%20182019.png)


### 2. Within : 
matches all method within any class or package.
  * This pointcut will run for each method in the class Employee.
     ```java
    @Before("within(com.conceptandcoding.learningspringboot.Employee)")
     ```
  * This pointcut will run for each method in this package and subpackage.
    ```java
    @Before("within(com.conceptandcoding.learningspringboot..*)")
     ```

### 3. @within :
matches any method in a class which has this annotation.
![Screenshot 2025-08-20 183127.png](Images/Screenshot%202025-08-20%20183127.png)
![Screenshot 2025-08-20 183725.png](Images/Screenshot%202025-08-20%20183725.png)
* We call API → /api/fetchEmployee.
* Controller (Employee) calls a helper method from EmployeeUtil.
* Because EmployeeUtil is a @Service, the Aspect runs before its method.
* Prints "inside beforeMethod aspect".
* Then the helper method runs.
* Prints "employee helper method called".
* Finally, API returns → "item fetched" to the browser.

### 4.@annotation : 
matches any method that is annotated with the given annotation.
![Screenshot 2025-08-20 183906.png](Images/Screenshot%202025-08-20%20183906.png)

### 5. Args :
matches any method with particular arguments(or parameters).
  ```java
  @Before("args(string,int)");
  ```
![Screenshot 2025-08-20 184058.png](Images/Screenshot%202025-08-20%20184058.png)
![Screenshot 2025-08-20 184258.png](Images/Screenshot%202025-08-20%20184258.png)

If instead of primitive type , we need object , then we can give like this
   ```java
     @Before("args(com.conceptandcoding.learningspringboot.Employee)");
   ```

### 6. @args : 
matches any method with particular parameters and that parameters class is annotated with particular annotation.

   ``` java
   @Before("a@rgs(orgs.springframework.stereotype.service)");
   ```
![Screenshot 2025-08-20 190949.png](Images/Screenshot%202025-08-20%20190949.png)

### 7. target :
matches any method on a particular instance of a class.

![Screenshot 2025-08-20 191221.png](Images/Screenshot%202025-08-20%20191221.png)
![Screenshot 2025-08-20 191314.png](Images/Screenshot%202025-08-20%20191314.png)
![Screenshot 2025-08-20 191417.png](Images/Screenshot%202025-08-20%20191417.png)

### combining two pointcuts using :
* && (boolean and)
* || (boolean or)

![Screenshot 2025-08-20 191650.png](Images/Screenshot%202025-08-20%20191650.png)
![Screenshot 2025-08-20 191838.png](Images/Screenshot%202025-08-20%20191838.png)

### 8. Named Pointcut : Instead of repeating the expression everywhere,you give it a name (method) and reuse it.
![Screenshot 2025-08-20 210519.png](Images/Screenshot%202025-08-20%20210519.png)


## <u>Advice</u> :
It is an action, which is taken @Before or @After or @Around the method execution.

### @Before :
Runs before the actual method executes.

![Screenshot 2025-08-20 212803.png](Images/Screenshot%202025-08-20%20212803.png)

### @After :
Runs after the actual method executes.

![Screenshot 2025-08-20 212902.png](Images/Screenshot%202025-08-20%20212902.png)
### @Around:
As the name says, it surrounds the method execution(before and after both).
![Screenshot 2025-08-20 213708.png](Images/Screenshot%202025-08-20%20213708.png)
![Screenshot 2025-08-20 213609.png](Images/Screenshot%202025-08-20%20213609.png)
![Screenshot 2025-08-20 213840.png](Images/Screenshot%202025-08-20%20213840.png)

Join Point : It is generally considered a point , where actual method invocation

### <u>By now , few  questions we all should have</u>:
1. How this interception works ?
2. What if we have 1000s of pointcut , so whenever i invoke a method ,does  matching happens with 1000s of pointcuts ?

### Let's  understand the AOP flow , to get an answer of above doubts:
when Application startup happens :
  * Look for @Aspect annotation classes.
  * Prase the Pointcut Expression
     * Done by *PointerParser.java* class.
  * Stored in a efficient data structure or cache after parsing.
    * Done by *PointerParser.java* class.
  * Look for @Component , @Service, @Controller etc. annotation classes.

  * For each class , it checks if its eligible for interception based on pointer expression.
    * Done by *AbstractAutoProxyCreator.java* class.
  
  * If yes, it creates a proxy using JDK Dynamic proxy .
    This proxy class , has code , which executes advice before the method, then method execution happens and after than advice if any.  




---

---

### 

