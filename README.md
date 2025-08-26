# <center><u>@Transactional Annotation</u>:</center> 

## <u>Critical Section</u>:
A critical section is a p
art of a program (a block of code) where shared resources (like variables, files, database records) are accessed or modified.

![critical section.png](Images/critical%20section.png)

Here we have a shared resource a car and in this car have id : 1001 and currently status is available .

There we have a code segment where we're accessing this shared resource and trying to update it that why it is a critical section.

When multiple request try to access this critical section, Data inconsistency can happen.

Let's see here four people are trying to book a car parallel so four request come here in critical section in parallel all will read car with 1001 and if status is available then they all have "Update it to Booked" and all have "your car is booked" so this critical section not handle it properly so here data inconsistency will happen..


So the solution of it to usage of **Transaction**
* It helps to achieve ACID property.
  * ### <u>A (Atomicity)</u>:
    Ensure all operations within a transaction are completed successfully.If any operation fails,the entire transaction will get rollback.
  * ### <u>C (Consistency)</u>:
   Ensure that DB state before and after the transaction should be consistent only.
  * ### <u>I (Isolation)</u>:
   Ensure that, even if multiple transaction are running in parallel , they do not interfere with each other.
  * ### <u>D (Durability)</u>:
   Ensure that committed transaction will never lose despite system failure or crash.
 
This a general transaction:
  ````java
BEGIN_TRANSACTION:
      Debit from A 
      Credit to B 
      if all success:
           COMMIT;
      else 
          ROLLBACK; 
END_TRANSACTION;
  ````

 In the above  example our business logic is only credit and debit and other commit and rollback are actual transaction part.
 
Assume we have 1000 method and all are communicating with Database so if we want that methods follow ACID property so we have written this type code segment in each method manually.

In spring in place of this code segment we can use **@Transaction** annotation.

And for that:
1. we need to add below dependency in pom.xml(based on DB we are using , suppose we are using relational DB)
   Spring boot Data JPA (Java Persistence API):helps to interact with relational database .

   ```java
       <dependency>
           <groupId>org.springframework.boot</groupId>
           <artifactId>spring-boot-stater-data-jpa</artifactId> 
       </dependency>
   ```
Database driver dependency is also required.

2. Activate  ,Transaction Management by using "@EnableTransactionManagement" in main class.(spring boot generally Auto configure it , so we don't need to specially add it)

![activate transaction in spring boot.png](Images/activate%20transaction%20in%20spring%20boot.png)

 The @Transaction can be applied two level which are as follows :
 1. **At class level :** 
    * When we apply at class level then it automatically applied to all public methods but not at the private method.
   ![class level transaction.png](Images/class%20level%20transaction.png)
     
 2. **At method level :*
   * When we applied to at method level then it will applied to particular method only.
   ![method level transaction.png](Images/method%20level%20transaction.png)
  
**Transaction Management in Spring boot uses AOP.**
   1. Uses pointcut expression to search for method,which has @Transactional annotation like: 
      ***@within**(org.springframework.transaction.annotation.Transactional)*

   2. Once Point cut expression matches, run an "Around" type Advice. 
      Advice is:
      *invokeWithinTransaction* method present in *TransactionalInterceptor* class.
   ![Screenshot 2025-08-22 170920.png](Images/Screenshot%202025-08-22%20170920.png)
   ![Screenshot 2025-08-22 171052.png](Images/Screenshot%202025-08-22%20171052.png)
   ![Screenshot 2025-08-22 171150.png](Images/Screenshot%202025-08-22%20171150.png)
   
   At here we will start application then spring will run and create the object of @Aspect annotated class then after checks the pointcut expression "***@within**(org.springframework.transaction.annotation.Transactional)*" is matched in any class if yes then the Advice "invokeWithTransaction" method will e called before/after the main userController class's updateUser() method . 
   Here the transaction will start if the transaction is ok then it will run and commit otherwise if any exception is occurring then is will be rollback .
   

### <u>Hierarchy of Transaction Managers</u>

![transaction manager hierarch.png](Images/transaction%20manager%20hierarch.png)

1. **TransactionManager (interface) :**

* What is it?

    * It’s the root interface in Spring's transaction management architecture.

    * It only defines the most generic behavior for managing transactions.

* Why is it important?

    * It allows Spring to support multiple transaction strategies (like JDBC, JPA, Hibernate, JTA) using a common contract.

2. **PlatformTransactionManager (interface) :**

* What is it?

     * A sub-interface of TransactionManager.

     * This is the most commonly used interface for transaction management in Spring.

* Key Methods (Very Important):

     * getTransaction(TransactionDefinition definition)
       → Creates a new transaction or returns an existing one based on the definition.

     * commit(TransactionStatus status)
       → Permanently saves changes to the database.

     * rollback(TransactionStatus status)
       → Cancels the transaction and reverts all changes.

* Purpose:

     * Provides programmatic transaction control and is also used internally by Spring’s @Transactional annotation.


3. **AbstractPlatformTransactionManager (Abstract Class) :**

* Why do we need it?

   * It saves developers from implementing common logic every time.

* What does it do?

   * Provides default implementations for the three core methods:

     * getTransaction()

     * commit()

     * rollback()

* Benefit:

   * Any custom transaction manager can extend this abstract class and just override the specific parts needed (like actual DB commit logic).

4. **Concrete Classes :**

* **<u>DataSourceTransactionManager</u> :**

   * Purpose:

     * Handles local transactions on a single relational database using a javax.sql.DataSource.

   * How it works:

     * It manages transactions at the JDBC Connection level.

     * When you call commit() or rollback(), it delegates these calls to the underlying JDBC Connection.

   * Common Usage:

     * When working with plain JDBC, JdbcTemplate, or any framework using a single database.

   * Key Benefit:

     * Simple and lightweight – best for standalone apps or single-database scenarios.

   * Example Scenario:

     * A Spring Boot application using JdbcTemplate for queries and updates.
     
* **<u>JdbcTransactionManager</u> :**

   * Purpose:

     * A specialized subclass of DataSourceTransactionManager for JDBC.

   * How it works:

     * It is optimized to work directly with JDBC API for performance.

   * When to use:

     * If your application uses only JDBC and you want a lighter implementation.

   * Note:
      * Adds improvements like proper handling of JDBC-specific behaviors.


* **<u>HibernateTransactionManager</u> :**
   * Purpose:

      * Integrates with Hibernate ORM framework.

   * How it works:

      * Uses Hibernate’s Session and Transaction objects internally.

      * Ensures database changes are consistent with Hibernate’s session cache.

   * Key Benefit:

      * Handles flush and clear of Hibernate sessions during transaction commit.

   * When to use:

      * In apps using Hibernate for ORM without JPA.

   * Example Scenario:

      * An older Spring application where Hibernate SessionFactory is used instead of JPA EntityManager.


* **<u>JpaTransactionManager</u> :**

   * Purpose:

      * Supports transactions when using Java Persistence API (JPA).

   * How it works:

      * Works with EntityManager provided by JPA.

      * Integrates with PersistenceContext and ensures entity state synchronization during commit.

   * Features:

     * Automatically joins JTA transactions if available.

   * Example Scenario:

      * Modern Spring Boot app using Spring Data JPA with Hibernate as the default JPA provider.

   * Key Difference from HibernateTransactionManager:

      * JPA is a standard API (Hibernate is an implementation).

      * If using @PersistenceContext, go for JpaTransactionManager.


* **<u>JTA TransactionManager</u> :**

   * Purpose:

       * Manages distributed transactions across multiple resources (e.g., multiple DBs, DB + JMS).

   * How it works:

       * Delegates to Java Transaction API (JTA) provider.

       * Coordinates multiple transactional resources using XA protocol.

   * When to use:

       * In enterprise apps requiring two-phase commit.

   * Example Scenario:

       * A microservice calling two databases in a single transaction.

#### How Spring Uses This Hierarchy

* When you add @Transactional on a method, Spring automatically picks the right PlatformTransactionManager bean based on your configuration.

* The chosen transaction manager then handles begin, commit, rollback automatically.

 
## Transaction management :
There are two types of  transaction management
1. Declarative Transaction Management
2. Programmatic Transaction Management


1. **Declarative Transaction Management :**
   Here we manage the transaction through Annotation.

![Screenshot 2025-08-23 000231.png](Images/Screenshot%202025-08-23%20000231.png)

Here , based on DataSource Spring boot will choose appropriate Transaction manager.

And if we want to choose the particular transaction manager and tell it to spring then we can define it in Appconfig class with @Configuration annotation , to define that transaction manager we will create the Bean of PlatformTransactionManager and can create object of  any transaction manager here we are creating the object of DataSourceTransactionManager.
![Screenshot 2025-08-23 001913.png](Images/Screenshot%202025-08-23%20001913.png)


![Screenshot 2025-08-23 002152.png](Images/Screenshot%202025-08-23%20002152.png)
 

2. **Programmatic Transaction Management :**
 * Here transaction management through code means we have to code manually to manage the transaction.
 * flexible but difficult to maintain.

![Screenshot 2025-08-23 012443.png](Images/Screenshot%202025-08-23%20012443.png)

 * Here as we can see that here we code for each operation like Update DB and API call.

Two way to implement the programmatic transaction management :

**<u>Approach 1.</u> :**
![Screenshot 2025-08-23 014039.png](Images/Screenshot%202025-08-23%20014039.png)


1. The class is marked with @Configuration, which tells Spring this class contains configuration details.

2. The first method is dataSource(), and it is marked with @Bean.

   * This means Spring will create and manage this object.

3. Inside dataSource():

   * A new DriverManagerDataSource object is created.

   * The driver class name is set to "org.h2.Driver" → this specifies that H2 database will be used.

   * The database URL is set to "jdbc:h2:mem:testdb" → this creates an in-memory database called testdb.

   * The username is set as "sa" and the password as an empty string → these are the default login details for H2.

   * Finally, the configured dataSource object is returned so Spring can use it.

4. The second method is userTransactionManager(), which is also marked with @Bean.

   * This method accepts the DataSource object created earlier.

   * It creates a new DataSourceTransactionManager using that DataSource.

   * DataSourceTransactionManager is responsible for managing database transactions (committing or rolling back changes).

5. In summary, this class creates two beans:

   * A DataSource (database connection).

   * A PlatformTransactionManager (object that handles transactions).
   


![Screenshot 2025-08-23 014057.png](Images/Screenshot%202025-08-23%20014057.png)

1. The class is marked with @Component, which tells Spring to automatically create and manage an object of this class.

2. Inside the class, a variable of type PlatformTransactionManager named userTransactionManager is declared.

3. This variable is initialized through the constructor.

   * The constructor receives the transaction manager created in AppConfig.

   * That transaction manager is stored in the userTransactionManager variable for use in methods.

4. The main method in this class is updateUserProgrammatic().

5. Inside this method, a new transaction is started using userTransactionManager.getTransaction(null).

   * This returns a TransactionStatus object, which represents the current transaction.

6. A try block is used to simulate database operations.

   * The code prints "Insert Query run1" and "Update Query run1".

   * In a real program, these lines would be replaced by actual SQL operations.

7. If the operations run successfully, userTransactionManager.commit(status) is called.

   * This saves all the changes made during the transaction into the database.

8. If an error occurs, the catch block is executed.

   * Inside the catch, userTransactionManager.rollback(status) is called.

   * This cancels the transaction and undoes all changes.

9. In summary, this program shows programmatic transaction management:

   * We manually start a transaction.

   * Perform operations.

   * Then explicitly decide to commit (save) or rollback (undo).




**<u>Approach 2.</u>  Usage of TransactionTemplate:**

**What is TransactionTemplate?**
* TransactionTemplate is a Spring utility that makes transaction management easier.

* Normally, we would have to:

   * Start a transaction manually.

   * Try our operations in a try-catch block.

   * Commit if success, rollback if error.

* With TransactionTemplate, We just write our operations, and Spring handles commit/rollback for us.

![Screenshot 2025-08-23 021813.png](Images/Screenshot%202025-08-23%20021813.png)

1. The class is marked with @Configuration.

   * This tells Spring that this class contains configuration details.

2. The first method is dataSource(), marked with @Bean.

   * Spring will create and manage this object.

   * Inside it:

       * A new DriverManagerDataSource is created.

       * The driver is set to "org.h2.Driver" (we are using H2 database).

       * The URL is "jdbc:h2:mem:testdb" (this makes an in-memory database called testdb).

       * Username is "sa" and password is "" (default values for H2).

  * Finally, the configured dataSource is returned.

3. The second method is userTransactionManager(), also marked with @Bean.

    * It takes the DataSource created above.

    * It returns a new DataSourceTransactionManager (this object handles commits and rollbacks of database transactions).

4. The third method is transactionTemplate(), marked with @Bean.

    * It takes the PlatformTransactionManager created in step 3.

    * It creates and returns a TransactionTemplate.

    * The TransactionTemplate is a helper class that simplifies transaction handling. Instead of writing manual try-catch for commit and rollback, you just write your database logic, and TransactionTemplate handles commit/rollback automatically.

5. So, this class provides three beans:

    * DataSource (database connection).

    * PlatformTransactionManager (manages transactions).

    * TransactionTemplate (a convenient tool to work with transactions easily).


![Screenshot 2025-08-23 021842.png](Images/Screenshot%202025-08-23%20021842.png)

1. The class is marked with @Component.

    * This tells Spring to automatically create and manage an object of this class.

2. Inside the class, there is a variable of type TransactionTemplate.

    * This will be used to run database operations in a transaction.

3. The constructor UserProgrammaticApproach2(TransactionTemplate transactionTemplate) receives the TransactionTemplate created in AppConfig.

    * Spring automatically passes it, and we store it in our variable.

4. The method updateUserProgrammatic() is the main part.

    * Inside it, we create a TransactionCallback task (this is just a block of code that runs inside a transaction).

    * In the task, we print "Insert Query ran" and "Update Query ran" (in real applications, these would be SQL operations).

    * After defining the task, we call transactionTemplate.execute(dbOperationsTask).

    * This means the TransactionTemplate will start a transaction, run the task, and then automatically decide whether to commit or rollback depending on success or failure.
   

### propagation in spring boot :
* When we work with transactions in Spring (like saving data in database), sometimes one method calls another method.

* Now the question comes:
  * Should the second method (B) use the same transaction as the first one (A)?
  * Or should it start its own new transaction?

* This rule of how transactions behave when one method calls another is called Propagation.

There are the following types of propagation :

1. REQUIRED(default propagation):
    
```java
 
 @Transaction(propagation=Propagation.REQUIRED)

    if(parent txn present)
           Use it;
    else
           Create new transaction;

   ```

2. REQUIRED_NEW :

```java
 
 @Transaction(propagation=Propagation.REQUIRED_NEW)

    if(parent txn present)
        Suspend the parent txn;
        Create a new Txn and Once finished:
        Resume the parent txn; 
    else
           Create new transaction and execute the method;

   ```

3. SUPPORT :
  
````java
@Transaction(propagation=Propagation.SUPPORT)
    if(parent txn present)
        Use it;
    else
        Execute the method without any transaction;
````

4. NOT_SUPPORT :

````java
@Transaction(propagation=Propagation.NOT_SUPPORT)
    if(parent txn present)
        Suspend the parent txn;
        Execute the method without any transaction
        Resume the parent txn; ;
    else
        Execute the method without any transaction;
````

5. MANDATORY :
````java
@Transaction(propagation=Propagation.MANDATORY)
    if(parent txn present)
        Use it;
    else
        Throw exception;
````

6. NEVER :

```java
@Transaction(propagation=Propagation.NEVER)
    if(parent txn present)
        Throw exception;
    else
        Execute the method without any transaction;
````


### Isolation Level in spring boot:

**<u>Isolation Level </u>:**
It tells, how the changes made by one transaction are visible to  other transaction running in parallel.

![Screenshot 2025-08-23 092445.png](Images/Screenshot%202025-08-23%20092445.png)
Here we define the Isolation level if not define the isolation level then spring take the default isolation level.
Default isolation level depends upon the DB which we are using.
Like most relational databases uses READ_COMMITED as default isolation,but again it depends upon to DB. 

![Screenshot 2025-08-23 094408.png](Images/Screenshot%202025-08-23%20094408.png)


There are some problems which resolve by Isolation and the problems are :
**1. Dirty Read Problem :**
   Transaction A reads the un-committed data of other transaction and if other transaction get ROLLED BACK , the un-committed data which read by Transaction A s known as Dirty Read.
  
   ![Screenshot 2025-08-23 104819.png](Images/Screenshot%202025-08-23%20104819.png)
   
   * T1 → Both transactions start

      * Transaction A begins.

      * Transaction B also begins.

      * In the database, row id:123 has status = free.

   * T2 → Transaction B makes a change

      * Transaction B updates the row id:123 and changes the status from free → booked.

      * But this update is not committed yet, meaning it’s only temporary and could still be canceled.

      * Database now says: status booked (not yet committed).

   * T3 → Transaction A reads the row

      * Transaction A reads row id:123.

      * It sees status = booked, because Transaction B’s uncommitted changes are visible.

      * This is risky, because A is reading temporary/unconfirmed data.

   * T4 → Transaction B rolls back

      * Transaction B decides to cancel its changes (rollback).

      * Database reverts the row id:123 back to status = free.

   * Problem: Dirty Read

      * Now, the issue is → Transaction A saw data that never really existed.

      * A thought the row was "booked".

      * But later, B rolled back, and the row was actually "free".

      * So A worked with wrong information.

      * This is called a Dirty Read.
     
2. **Non-Repeatable Read Problem :**
If suppose Transaction A reads the same row several times and there is a chance that it get different,then its known as Non-Repeatable Problem.

   ![Screenshot 2025-08-23 111346.png](Images/Screenshot%202025-08-23%20111346.png)
* T1 → Transaction A starts.

* T2 → Transaction A reads row ID:1 → status = Free.

* T3 → Some other transaction changes the same row to Booked and commits.

* T4 → Transaction A reads the same row again → now status = Booked (value changed).

* T5 → Transaction A commits.

*  Problem: The same row gave different results in the same transaction → first "Free", then "Booked".


3. **Phantom Read Problem :**
 If suppose Transaction A, executes same query several times but there is a chance that rows returned are different, then it is known as Phantom Read Problem.
 ![Screenshot 2025-08-23 115722.png](Images/Screenshot%202025-08-23%20115722.png)

T1: Transaction A starts. The database has 2 rows → ID:1 (Free), ID:3 (Booked)

T2: Transaction A reads all rows where ID > 0 and ID < 5.
* It finds 2 rows: ID:1 and ID:3.

T3: While Transaction A is still running, another transaction inserts a new row with ID:2 (Free) and commits it.
*  Now the database has 3 rows: ID:1, ID:2, ID:3.

T4: Transaction A again runs the same query (ID > 0 and ID < 5).
* This time, it finds 3 rows: ID:1, ID:2, ID:3.

T5: Transaction A commits.

What happened here ?

 Transaction A saw different results for the same query inside the same transaction.
First it saw 2 rows, then suddenly it saw 3 rows because another transaction added a new row in between.

This is called the Phantom Problem (Phantom Read) because a "new phantom row" appeared unexpectedly.


**DB Locking types :**
Locking make sure that , no another transaction update the locked rows.
There are two types of Lock are available :
1. Shared Lock (S Lock)
    * Shared Lock also known as READ LOCK.

    * Used for reading data.

    * Many people (transactions) can read the same data at the same time.

    * But no one can write while reading is happening.

2. Exclusive Lock (X Lock)
    * Exclusive Lock also known as WRITE LOCK. 
   
    * Used for writing (insert/update/delete).

    * Only one person (transaction) can hold it.

    * No one else can read or write until the writer finishes.
   
![Screenshot 2025-08-23 134433.png](Images/Screenshot%202025-08-23%20134433.png)

* If one transaction has a shared lock, other transactions can also take a shared lock (many readers allowed).

* But no one can take an exclusive lock (because writing is blocked while readers exist).

* If one transaction has an exclusive lock, no one else can take any lock (only one writer allowed, no readers allowed).



### <u>**lets see Isolation Levels and problems</u> :**
![Screenshot 2025-08-23 140207.png](Images/Screenshot%202025-08-23%20140207.png)

1. READ_UNCOMMITTED

   * ❌ Worst safety.

   * Dirty Read possible (we can see uncommitted data).

   * Non-Repeatable Read possible (same row changes).

   * Phantom Read possible (new rows appear).

2. READ_COMMITTED

   * ✅ No dirty read (we only see committed data).

   * ❌ Still non-repeatable read possible.

   * ❌ Phantom read possible.

3. REPEATABLE_READ 

   * ✅ No dirty read.

   * ✅ No non-repeatable read (rows stay same in our transaction).

   * ❌ Phantom read still possible (new rows may appear).

4. SERIALIZABLE

   * ✅ No dirty read.

   * ✅ No non-repeatable read.

   * ✅ No phantom read.



### <u>**lets see Isolation Levels and Locking </u> :**

![Screenshot 2025-08-23 141128.png](Images/Screenshot%202025-08-23%20141128.png)

---

---

# <center><u>Spring Boot @Async Annotation</u> :<center>

## <u>ThreadPool and ThreadPoolExecutor</u> :

### What is ThreadPool ?
* It is a collection of threads(worker threads), which are available to perform the submitted tasks.
* Once task completed, worker thread get back to ThreadPool and wait for new task to assigned.
* Means threads can be reused.

![Screenshot 2025-08-23 154756.png](Images/Screenshot%202025-08-23%20154756.png)

1. Application Submitting New Tasks

   * On the left, the application is continuously generating or submitting tasks (like Task1, Task2, ..., Task n).

   * These tasks could be anything — sending emails, downloading files, processing data, etc.

2. Queue (Middle Section)

   * All submitted tasks are first placed in a queue.

   * This queue holds tasks temporarily until a thread is available to run them.

   * It's like a waiting line for tasks.


3. Thread Pool (Right Side)

   * The circle labeled "Thread Pool" contains several worker threads: Thread1, Thread2, ..., Thread n.

   * Each thread picks one task at a time from the queue and executes it.

   * After finishing a task, the thread goes back to pick the next one from the queue.


### What is ThreadPoolExecutor ?
ThreadPoolExecutor is a class in Java (from the java.util.concurrent package) that implements the ExecutorService interface.
It provides a way to manage a pool of worker threads efficiently. Instead of creating a new thread for every task (which is expensive in terms of resources), it reuses existing threads from the pool to execute tasks.

**Key Features of ThreadPoolExecutor**

* Thread Pool: A fixed number of threads are created and reused.

* Task Queue: New tasks are stored in a queue when all threads are busy.

* Parameters:

    * corePoolSize: Minimum number of threads always kept alive.

    * maximumPoolSize: Maximum number of threads allowed.

    * workQueue: Queue to hold waiting tasks.

    * keepAliveTime: Time to keep extra threads alive if idle.
  
![Screenshot 2025-08-23 210048-imageonline.co-merged.png](Images/Screenshot%202025-08-23%20210048-imageonline.co-merged.png)

1. Application Submitting New Tasks

   * The application generates multiple tasks (Task1, Task2, ..., Task n).

   * These tasks are not directly given to threads. Instead, they first go into a queue.

2. Queue (Work Queue)

   * The diagram shows a queue with tasks in reverse order (Task n → Task3 → Task2 → Task1).

   * This is where pending tasks wait until a thread becomes available.

3. Thread Pool

   * The pool contains a fixed number of worker threads (Thread1, Thread2, ..., Thread n).

   * These threads keep running and pick tasks from the queue one by one.

4. Configuration (on the right side)

   * Min Pool Size = 2 → At least 2 threads are always alive.

   * Max Pool Size = 4 → At most 4 threads can exist in the pool.

   * Queue Size = 3 → The queue can hold 3 tasks before rejecting new tasks or adding new threads (up to max size).

5. Execution Flow

* When a task arrives:

   * If a free thread is available → The task is immediately assigned to it.

   * If all threads are busy → The task goes to the queue.

   * If the queue is full → New thread is created (up to maxPoolSize).

   * If maxPoolSize reached → Task is rejected (RejectedExecutionHandler handles it).

6. Task-to-Thread Mapping (Right Side Notes)

* Example shown:

   * Task1 → Thread1

   * Task2 → Thread2

   * Task3 waits

   * Task4 waits

   * When Thread1 finishes, Task3 → Thread1

   * Then Task4 → Thread1

   * Task6 waits, etc.


**ThreadPoolExecutor Rules :**

1. If the number of running threads is less than corePoolSize

   * Create a new thread even if there are idle threads.

   * Reason: Core threads are always kept alive.

2. If the number of running threads is equal to or greater than corePoolSize

   * Add the task to the workQueue instead of creating a new thread.

   * Reason: We try to reuse threads rather than create new ones.

3. If the workQueue is full AND the number of running threads is less than maximumPoolSize

   * Create a new non-core thread to handle the task.

   * These are temporary threads that may be terminated later.

4. If the workQueue is full AND the number of running threads is equal to maximumPoolSize

   * Reject the task.

   * Handled by RejectedExecutionHandler (by default: AbortPolicy throws RejectedExecutionException).

5. Keep-Alive Rule

   * Extra threads (beyond corePoolSize) will be terminated if they remain idle for more than keepAliveTime.

6. Core Threads Can Be Kept Alive (Optional)

   * If allowCoreThreadTimeOut(true) is set, even core threads can terminate after keepAliveTime of idleness.

7. Thread Reuse

   * Threads are reused for new tasks when they finish current tasks, reducing overhead.



In Java, thread pool is created using **ThreadPoolExecutor** object and here we pass the minPoolSize , maxPoolSize,QueueSize as parameters.

![Screenshot 2025-08-23 212329.png](Images/Screenshot%202025-08-23%20212329.png)



## <u>How Async Annotation works</u> :
* Used to mark method that should run asynchronously.
* Runs in a new thread,without blocking the main thread.  

* Example :
   ![Screenshot 2025-08-24 010906.png](Images/Screenshot%202025-08-24%20010906.png)
   ![Screenshot 2025-08-24 010856.png](Images/Screenshot%202025-08-24%20010856.png)
  ![Screenshot 2025-08-24 011159.png](Images/Screenshot%202025-08-24%20011159.png)

* Here first we will put @EnableAsync in springbootApplication main class.the purpose of this annotation is once spring boot will see that this annotation is present it will create a bean for Async classes which required for the Async task.
* Then after here we create get user api and a simple getUserMethod() and when we invoke the api then this method will run and print the current thread which is main thread. And here we are invoking a method which is in userService class and calling asyncMethodTest() .
* Here we have UserService class which manage by spring and here have asyncMethodTest() method which have @Async annotation means i am telling spring that this method should processed by new thread instead of the main thread which is running and when a new thread creates it will be different from main thread.

![Screenshot 2025-08-24 013226.png](Images/Screenshot%202025-08-24%20013226.png)

In output as we can see that when we invoke api then each time we have two different threads.


### How does this "Async" annotation , creates a new thread ?
 Many places we will find , which says that spring boot uses by default "simpleAsyncTaskExecutor", which creates new thread every time , But this is not fully correct answer. 
 
**So we are seeing What is the default Executor spring boot uses ?**

If we see below Spring boot framework code ,it first looks for the *defaultExecutor*, if no *defaultExecutor* found , only then SimpleAsyncTaskExecutor is used.
![Screenshot 2025-08-24 014553.png](Images/Screenshot%202025-08-24%20014553.png)

This coded is saying that if here  able to find some defaultExecutor then first spring also try to say that can i use any defaultExecutor if defaultExecutor is null then it can use SimpleAsyncTaskExecutor() .

Here we have some use cases :
 
**UseCase 1. :**
![Screenshot 2025-08-24 015605.png](Images/Screenshot%202025-08-24%20015605.png)

* Here we're creating a simple spring boot application and just put @EnableAsync for letting to spring boot that crate a bean for Async classes where we use @Async operation.
* Here in AppConfig we don't provide any kind of functionality of our custom ThreadPoolExecutor.
* And in UserService class we define asyncMethodTest() will print the current tread name .

During Application startup , spring boot sees that , no **ThreadPoolTaskExecutor** bean present , so create its default "ThreadPoolTaskExecutor" with below configuration.
![Screenshot 2025-08-24 020919.png](Images/Screenshot%202025-08-24%20020919.png)

**ThreadPoolTaskExecutor** is nothing but a spring boot object , which is just a wrapper around java **ThreadPoolExecutor**

The above Configuration have some disadvantages :
![Screenshot 2025-08-24 021450.png](Images/Screenshot%202025-08-24%20021450.png)


**UseCase 2. :** Creating our own custom , ThreadPoolTaskExecutor.
![Screenshot 2025-08-24 021818.png](Images/Screenshot%202025-08-24%20021818.png)
![Screenshot 2025-08-24 021833.png](Images/Screenshot%202025-08-24%20021833.png)
![Screenshot 2025-08-24 021845.png](Images/Screenshot%202025-08-24%20021845.png)

* First we create SpringBootApplication class with @Async annotation which says to spring boot to create the bean of all required Async classes.
* In AppConfig we are providing our own ThreadPoolTaskExecutor and providing the minPoolSize=2,maxPoolSize=4,queueSize=3 and thread name prefix "MyThread-"

During Application startup spring boot sees that, **ThreadPoolTaskExecutor** bean present, so it make it default ony.
And even when we use @Async without any name ,our"myThreadPoolExecutor" will get picked only.

![Screenshot 2025-08-24 023332.png](Images/Screenshot%202025-08-24%20023332.png)


## Conditions for @Async Annotation to work properly ?
**1. Different Class :**

If @Aync annotation is applied to the method within the same class from which it is being called , then proxy mechanism is skipped because internal method calls are **NOT INTERCEPTED**.

**2. Public method :**
 
Method annotated with @Async must be public. And again,AOP interception works only on Public methods.

![Screenshot 2025-08-24 130045-imageonline.co-merged.png](Images/Screenshot%202025-08-24%20130045-imageonline.co-merged.png)
![Screenshot 2025-08-24 131307.png](Images/Screenshot%202025-08-24%20131307.png)
Here we have a class user controller, and we have a getUserMethod() method when this method get invoked it calls the asyncMethodTest() method will get in new thread that is our expectation because we have used @Async annotation, but it will not work as on our expected way because the above both conditions are not fulfilled. 
In output, we can also see that both method have same thread.

Here internally the AOP works and as we know that AOP take three steps that first is  Intercept when intercept is done then is call the  proxy and proxy internally calls our method, so to make this interception works we need to follow two conditions that interception never work on private methods and second is interception works when class one to class ,different class invoked.   

## How @Async and Transaction Management works together ?
There are three use cases :  

**UseCase 1 :** Transaction Context do not transfer from caller thread to new thread which got created the Async.
![Screenshot 2025-08-24 133742.png](Images/Screenshot%202025-08-24%20133742.png)

* We have a class UserController in this class we are calling userService.updateUser() so it is calling updateUser() method and here we put @Transactional annotation which means here transaction will create and here we are updating user status , use first name and update user and here we call one more method updateUserBalance() of UserUtility class and at the above this method we put @Async .
* Here the problem is that whenever we create new thread. it does not carry forward the Transaction context( transactional context keep the information like what is the propagation level ,threadPool information etc.) to the new thread.
* The new thread will not run in Transaction .

**UseCase 2 :** Use with Precaution , as new thread will be created and have transaction management too but context is not same as parent thread . So Propagation will not work as expected
![Screenshot 2025-08-24 141507.png](Images/Screenshot%202025-08-24%20141507.png)

**Why Use with Precaution**

* When you combine @Transactional + @Async, they do not share the same context:

  * @Transactional uses thread-local transaction context.

  * @Async runs in a different thread, so it cannot use the original transaction.

* Result:

   * The new thread starts without the parent's transaction.

   * Any DB updates inside updateUser() happen in a new transaction (or no transaction if not properly configured).

   * Transaction propagation rules (like REQUIRES_NEW, MANDATORY) won't work as expected because propagation relies on the same thread.

**UseCase 3 :**
![Screenshot 2025-08-24 144522.png](Images/Screenshot%202025-08-24%20144522.png)

**what is happening in above code:**

1. Controller Layer

   * UserController exposes /api/updateuser endpoint.

   * Calls userService.updateUser().

2. Service Layer

   * UserService.updateUser() is annotated with @Async.

   * This means the service method executes in a separate thread (background processing).

   * Inside, it calls userUtility.updateUser().

3. Utility Layer

   * UserUtility.updateUser() is annotated with @Transactional.

   * This ensures database updates (status, name, etc.) happen in a single transaction, even though called asynchronously.

   * So, the transaction is created in the async thread, not in the main request thread.


**Why This is a Good Approach?**
* Separation of Concerns

   * Async logic (@Async) is in UserService.

   * Transaction logic (@Transactional) is in UserUtility.

   * This avoids conflicts caused by mixing @Async and @Transactional on the same method.

* Proper Transaction Handling

   * Each async thread creates its own transaction for DB updates.

   * No expectation of sharing the parent's transaction (which is impossible across threads).

* Improved Performance

   * The API response returns immediately because updateUser() runs asynchronously.

   * Heavy DB updates happen in the background without blocking the main request.

* Reliable

   * If async fails, it only affects its own transaction, not the main thread.




## @Async method return  type :

Both Future and Completable Future can be the return type of Async method .
### 1. Future :
* **What is Future in Java?**

   * Future<T> is an interface that represents the result of an asynchronous computation.

   * It acts like a promise:

      * The task runs in the background.

      * When it's done, we can get the result using get().

   * Methods in the Future:

      * get() → Wait (block) until result is ready.

      * isDone() → Check if the task is finished.

      * cancel() → Cancel the task.


* **How does it work with @Async?**

   * When we annotate a method with @Async in Spring:

      * Spring runs this method in a separate thread using a thread pool.

      * The caller immediately gets a Future object, not the actual result.

      * The result will be set in that Future when the task completes.
     
![Screenshot 2025-08-25 014220.png](Images/Screenshot%202025-08-25%20014220.png)

**1. Controller Layer (UserController)**
```java
Future<String> result = userService.performTaskAsync();
```
  * Calls the async method performTaskAsync() from UserService.

  * Spring does NOT block here.

  * It immediately returns a Future<String> object (like a placeholder).

```java
output = result.get();
```
   * get() is called → This blocks the thread until the async task finishes.

   * Only after the async method completes, the result ("async task result") is returned.

**2. Service Layer (UserService)**
````java
@Async
   public Future<String> performTaskAsync() {
   return new AsyncResult<>("async task result");
   }
````
* @Async tells Spring:

  * Run this method in a separate thread.

  * The method returns AsyncResult<>("async task result"):

  * AsyncResult is Spring's implementation of Future.

  * It wraps the return value and signals that this is the async result.
  
There are so many methods like get :
![Screenshot 2025-08-25 020324.png](Images/Screenshot%202025-08-25%20020324.png)

### Completable Future:

* What is CompletableFuture?

  * CompletableFuture extends Future and adds:

  * Non-blocking callbacks (e.g., thenApply, thenAccept).

  * Ability to combine multiple async tasks.

  * Ability to manually complete a future.

  * Best choice for modern async programming.



* How @Async works

  * @Async tells Spring:

  * Run this method on a separate thread using a TaskExecutor (default is SimpleAsyncTaskExecutor).

  * The method returns immediately with a Future or CompletableFuture.

  * When the task finishes, Spring sets the result inside the Future.

![Screenshot 2025-08-25 020528.png](Images/Screenshot%202025-08-25%20020528.png)

1. **Controller:**
````java
CompletableFuture<String> result = userService.performTaskAsync();

````


   * Calls the service method.

   * The controller gets a CompletableFuture, not the actual value.

   * The async task is executing in the background.

```java
output = result.get();
```


   * get() waits for the async result.

   * This blocks the controller thread, so the response is delayed until task finishes.

   * If you want true non-blocking, you should avoid calling get() here.

3.**Service:**
```java
@Async
public CompletableFuture<String> performTaskAsync() {
return CompletableFuture.completedFuture("async task result");
}
```


   * Marked with @Async, so Spring runs it on another thread.

  * Returns a CompletableFuture already completed with "async task result".

  * In real scenarios:

    * You would do long-running logic.

    * Complete the CompletableFuture when done.



**<u>Why CompletableFuture is better than Future</u>**

* Future:

   * Only blocking access (get()).

   * No chaining.

* CompletableFuture:

   * Non-blocking (thenApply, thenAccept).

   * Supports combining multiple async tasks (allOf, anyOf).

   * Recommended for @Async.


### Exception Handling in Async method:

1. **Method which has return type:**

![Screenshot 2025-08-25 114716.png](Images/Screenshot%202025-08-25%20114716.png)

2. **Method which has no return type:**

 ![Screenshot 2025-08-25 114939.png](Images/Screenshot%202025-08-25%20114939.png)

* we have two methods to handle this:

  1. Within Async method itself.
  
     ![Screenshot 2025-08-25 115252.png](Images/Screenshot%202025-08-25%20115252.png)

  2. Implement Custom AsyncExceptionHandler.
      
     * 
     ![Screenshot 2025-08-25 115714.png](Images/Screenshot%202025-08-25%20115714.png)
     ![Screenshot 2025-08-25 115641.png](Images/Screenshot%202025-08-25%20115641.png)
     ![Screenshot 2025-08-25 115750.png](Images/Screenshot%202025-08-25%20115750.png)
  
  Here we Async method have no return type, and we have to handle exception so the spring implements AsyncUncaughtExceptionHandler interface in SimpleAsyncUncaughtExceptionHandler class and handle the exception.

* If we want  to handle self we will work in same way we will implement the interface in the class and override the method and write according to us .
  ![Screenshot 2025-08-25 121120.png](Images/Screenshot%202025-08-25%20121120.png)
  ![Screenshot 2025-08-25 121153.png](Images/Screenshot%202025-08-25%20121153.png)
  ![Screenshot 2025-08-25 121209.png](Images/Screenshot%202025-08-25%20121209.png)



# <center><u>Custom Interceptor in Spring Boot :</u></center>

**Interceptor :**
It's a mediator , which get invoked before and after our actual code .


## <u>1. Custom Interceptor for Request before even reaching to a specific controller class</u>
![Screenshot 2025-08-25 135030.png](Images/Screenshot%202025-08-25%20135030.png)
 
When the request actually comes first is goes to servlet container where our application get deployed  then after in Dispatcher servlet which is responsible when request come then it choose the particular controller and invoke the custom interceptor .
 
![Screenshot 2025-08-25 140209.png](Images/Screenshot%202025-08-25%20140209.png)
![Screenshot 2025-08-25 140316.png](Images/Screenshot%202025-08-25%20140316.png)

* Here we have  one UserController class where we have getUser() method .
* And another side we have MyCustomInterceptor class which implements the HandlerInterceptor interface and implements and  override the default preHandle(),postHandle(),afterHandle() methods .
* The preHandler() like before even UserController's method invoke it will execute , once the getUser() invoked then after  the postHandler() method execute and the after method will always execute either exception occur in getUser() method or not , it acts like finally means always execute.
* we have to register this MyCustomInterceptor that which api it has to invoke we will do this with the help of configuration.

![Screenshot 2025-08-25 141847.png](Images/Screenshot%202025-08-25%20141847.png)
 Here we have to implement the WebMvcConfigure interface in AppConfig class inside that we have to override addInterceptor() method and inside this method we have do registry and inside  this we add our custom Interceptor . we have already done the bean of MyCustomInterceptor class so here the Autowired can inject it.
 after adding Interceptor we pass the path and api path pattern .

![Screenshot 2025-08-25 143125.png](Images/Screenshot%202025-08-25%20143125.png)

## <u>2. Custom Interceptor for Request after reaching to a specific controller class</u>
we will break it into two steps:

**Step 1. <u>Creation of custom annotation</u>**
We can create custom annotation using keyword "@interface" java annotation and use can use like @Override ,@Get_mapping etc.this in an example:

![Screenshot 2025-08-25 143528.png](Images/Screenshot%202025-08-25%20143528.png)

Two important meta annotation properties are: , and here meta means which apply over annotation.

 @Target:
 this meta annotation ,tells where we can apply the particular annotation on a method or class or constructor etc.
 ![Screenshot 2025-08-25 144304.png](Images/Screenshot%202025-08-25%20144304.png)
 
 @Retention:
 this meta annotation tell, "how the particular annotation will be stored in java "
 ![Screenshot 2025-08-25 144701.png](Images/Screenshot%202025-08-25%20144701.png)
 
  ![Screenshot 2025-08-25 144829.png](Images/Screenshot%202025-08-25%20144829.png)
  ![Screenshot 2025-08-25 144916.png](Images/Screenshot%202025-08-25%20144916.png)
  ![Screenshot 2025-08-25 145319.png](Images/Screenshot%202025-08-25%20145319.png)
  ![Screenshot 2025-08-25 145107.png](Images/Screenshot%202025-08-25%20145107.png)
  ![Screenshot 2025-08-25 145158.png](Images/Screenshot%202025-08-25%20145158.png)
  
** How to create Custom annotation with methods(more like a fields):**
 * No parameters, no body
 * Return type is restricted to:
    * primitive type(int,boolean,double etc.)
    * String
    * Enum
    * Class<?>
    * Annotation
    * Array of above types.
   
![Screenshot 2025-08-25 150027.png](Images/Screenshot%202025-08-25%20150027.png)
 as we can see that in our custom annotation have key() method which have String return type which is allowed and key() have no body just have a default value "defaultKeyName".
 when our interceptor catch it up it have some extra information about annotation.

this a one more example where we use more fields:
![Screenshot 2025-08-25 150540.png](Images/Screenshot%202025-08-25%20150540.png)



**Step 2. <u>Creation of custom Interceptor</u>**

![Screenshot 2025-08-25 150923.png](Images/Screenshot%202025-08-25%20150923.png)
Here we have UserController class and in this have api path for getUser() method and in this invoking User class and it has getUser() annotated with @MyCustomAnnotation and this custom annotation is already created and only one name string and default value is empty so we provide the name "user".

Now we want to write our interceptor:
![Screenshot 2025-08-25 151758.png](Images/Screenshot%202025-08-25%20151758.png)
Here we have MyCustomInterceptor class with @Component and @Aspect , @Component is saying that bean is created by spring and @Aspect means that this class will be considered as Interceptor.
Here we have method invoke() with the pointcut and with the help of this point it looks for the annotation which we provide and this is a path where we write our annotation .
this point cut is saying that run this method(advice) before/after when you see this annotation.

and with the help of join point we get the information about method getUser().


## <u>Filters vs Interceptor</u> 
**Filter:**
It intercepts the http request and response,before they reach to the servlet.

**Interceptor:**
It is specific to spring framework and intercept HTTP request and response,before they reach to the controller and after servlet.

![Screenshot 2025-08-25 153616.png](Images/Screenshot%202025-08-25%20153616.png)
![Screenshot 2025-08-25 153755.png](Images/Screenshot%202025-08-25%20153755.png)

1. Request → Tomcat (Servlet Container):

   * Client sends an HTTP request.

   * Tomcat receives it and starts the processing.

2. Filters Chain:

   * Filters (Filter1, Filter2, …) run before reaching the servlets.

   * They handle tasks like logging, authentication, compression, etc.

3. DispatcherServlet:

   * The central servlet in Spring MVC.

   * Responsible for dispatching the request to the right controller.

4. Other Servlets (optional):

   * If not handled by DispatcherServlet, request can go to another servlet.

5. Interceptors:

Work inside Spring MVC, before and after controller execution.

   * Used for things like request pre-processing, adding common data, etc.

6. Controller:

   * Handles the business logic and returns a response.

7. Response Path:

   * The response goes back through Interceptors → DispatcherServlet → Filters → Tomcat → Client.


**What is servlet:**

Servlet is nothig but a java class,which accepts the incoming request ,process it and return the response.

**We can create multiple servlet like:**

servlet 1: can be configured to handle REST APIs.
servlet 2: can be configured to handle SOAP APIs etc.

Similarly like this "DispatcherServlet" is kind od servlet provide by spring and default it is configured to handle all APIs " /* ".

**Filter:**
Is used when we want to intercept HTTP Request and Response and add logic agnostic of the underlying servlets.
We can have many filters and have ordering between them too.

**Interceptors:**
Is used when we want to intercept HTTP request and response and add logic specific to a particular servlet.
We can have many Interceptors and have ordering between them too.

### Multiple Interceptor and its ordering :

If "preHandle" return false, next interceptor and controller will not get invoked itself.
![Screenshot 2025-08-25 155918.png](Images/Screenshot%202025-08-25%20155918.png)
![Screenshot 2025-08-25 160051.png](Images/Screenshot%202025-08-25%20160051.png)



# <center><u>HATEOAS RestFul API</u></center>
### <center>HATEOAS</center>
**The full form of HATEOAS is Hypermedia As The Engine Of Application State.**

It tells the Client , what the next action we can perform after particular step.

For example :
![Screenshot 2025-08-25 161305.png](Images/Screenshot%202025-08-25%20161305.png)

* Add User → POST /adduser (user is unverified)

* Can Get (GET /getuser) or Delete (DELETE /removeuser) user

* Can verify:

   * Start SMS Verify → POST /sms-verify-start

   * Finish SMS Verify → POST /sms-verify-finish

   * Start Email Verify → POST /email-verify-start

   * Finish Email Verify → POST /email-verify-finish
  


API Response, after "*Unverified User Added*"POST: /adduser API
1. without HATEOAS link the response look like this:
            
  ![Screenshot 2025-08-25 162422.png](Images/Screenshot%202025-08-25%20162422.png)

2. With HATEOAS link the response look like :
![Screenshot 2025-08-25 162641.png](Images/Screenshot%202025-08-25%20162641.png)
in HATEOAS link is tells what next we can .


**Before understanding HOW to do this, let's understand WHEN to use and WHY to use HATEOAS link?**

2 Major Purpose of using HATEOAS link is to achieve

* "LOOSE COUPLING"

* "API DISCOVERY"

To achieve above, server provides the next set of APIs (actions) in the Response itself, which client can take.
So that client has less business logic around APIs (which API to invoke, when to invoke, how to invoke etc…).

But , Adding all next set of actions can make our API Response Bloat up and has several disadvantage:
* increase complexity at server side .
* Latency impact.
* increase response size.

if we add all links like this then our response look like this:
![Screenshot 2025-08-25 163603.png](Images/Screenshot%202025-08-25%20163603.png)


So,Proper analysis need to be done,what actually will help us to achieve Loose Coupling.

![Screenshot 2025-08-25 161305.png](Images/Screenshot%202025-08-25%20161305.png)

we see, the tight coupling during VERIFY process.
Client need some information,before it can decide which Verify API to invoke.

For example:
  we are not using HATEOAS and after this response of  POST:/adduser look like this:
![Screenshot 2025-08-25 164723.png](Images/Screenshot%202025-08-25%20164723.png)

Client need to put business logic ,that:
````java
if (VerifyStatus == "UNVERIFIED")
{
    if (verifyType == "SMS")
    {
        if (verifyState == "NOTE_YET_STARTED")
        {
            // Start SMS verification
            Call POST: /sms-verify-start;
        }
        else if (verifyState == "STARTED")
        {
            // Finish SMS verification
            Call POST: /sms-verify-finish;
        }
    }
    else if (verifyType == "EMAIL")
    {
        if (verifyState == "NOTE_YET_STARTED")
        {
            // Start Email verification
            Call POST: /email-verify-start;
        }
        else if (verifyState == "STARTED")
        {
            // Finish Email verification
            Call POST: /email-verify-finish;
        }
    }
}
````


this dependency (Tight coupling ) can be removed by HATEOAS link.

![Screenshot 2025-08-25 165502.png](Images/Screenshot%202025-08-25%20165502.png)

* here we are not providing all the link , we are providing the next link only.
* And here status is checked by server itself.

Now we have achieved loose couping and client code looks like this:

```java
if(verifyStatus=="UNVERIFIED")
        {
            //invoke the verify URL ,given in HATEOAS link.
        }
```

we have to add this dependency in pom.xml :
````java
<dependency>
<groupID>org.springframework.boot</groupID>
<artifactId>spring-boot-starter-hateoas</artifactId>
<version>2.6.4</version>
</dependency>
````


![Screenshot 2025-08-25 170605.png](Images/Screenshot%202025-08-25%20170605.png)

when use will get addUser() this api will call then will have response like userId,name,VerifyStatus.

![Screenshot 2025-08-25 170902.png](Images/Screenshot%202025-08-25%20170902.png)


# <center><u>Exception Handling in Spring Boot</u></center>
Before we understand Exception Handling in depth, we need to fist understand the types of response codes.

** Response Generally contain 3 parts: **
* Status Code: HTTP return code like 200 OK ,500 INTERNAL_ERROR etc.
* Header:Additional information(Optional)
* Body:Data need to be sent in response.  

we can use "ResponseEntity<T>" to create response and in this 'T' represent the type of the 'Body'.
![Screenshot 2025-08-25 172716.png](Images/Screenshot%202025-08-25%20172716.png)

This code we  shared is a Spring Boot REST API endpoint that:

* Returns a response body (a simple string here).

* Also sends custom headers with the response.

 * Step-by-step explanation:
````java
@GetMapping(path = "/get-user");
````


* This maps an HTTP GET request to /get-user URL.

* Whenever someone calls http://localhost:8080/get-user, this method will run.

```java
public ResponseEntity<String> getUser()
```

* ResponseEntity is a special Spring object that allows you to send back status codes, headers, and body in the response.

* <String> means the response body type is a string.

* getUser() is the method name.

```java
HttpHeaders headers = new HttpHeaders();
headers.add("My-Header1", "SomeValue1");
headers.add("My-Header2", "SomeValue2");
```
* Here we are creating HTTP headers.

* Adding two custom headers:

    * My-Header1: SomeValue1

    * My-Header2: SomeValue2

```java
return ResponseEntity.status(HttpStatus.OK)
.headers(headers)
.body("My Response body Object can go here");
```
* Builds the final HTTP response.

* HttpStatus.OK → sends status code 200 (Success).

* .headers(headers) → attaches the custom headers.

* .body("My Response body Object can go here") → the actual response message.

**What happens if you call this API?**

* If we hit:

   * GET http://localhost:8080/get-user


we’ll get a response like:
* Response Headers:
   * My-Header1: SomeValue1
   * My-Header2: SomeValue2

 * Response Body:
My Response body Object can go here

   
   
body should be last, actually it is kind of Builder design pattern, so 'status','header' all are returning Builder object and 'body' method call returns the ResponseEntity object.
![Screenshot 2025-08-25 183504.png](Images/Screenshot%202025-08-25%20183504.png)

So, what to do , when we don't want to add any body in the response:
then we should use 'build()' method because the build() retrun the ResponseEntity and it will do .body(null). 

![Screenshot 2025-08-25 184127.png](Images/Screenshot%202025-08-25%20184127.png)

If we are not putting status then by default ,200 OK is the Status code set:
![Screenshot 2025-08-25 184546.png](Images/Screenshot%202025-08-25%20184546.png)
![Screenshot 2025-08-25 184917.png](Images/Screenshot%202025-08-25%20184917.png)
 here we create getUser() of User type we are try to return "responseObj" so here the spring wrap the user into ResponseEntity<User>.

**@ResponseBody:**
When we return plain string or POJO directly from the class , then @responseBody annotation required.

Why: 
It tells to consider value as Response Body and not the View.
But in below example we did not use @ResponseBody.

![Screenshot 2025-08-25 185448.png](Images/Screenshot%202025-08-25%20185448.png)

Because @RestController, automatically puts @ResponseBody to all the methods.

But if we use @Controller instead , the below code will throw exception because , Return value is treated as "View" and spring boot will try to look for the file with the given name "xyz" which do not exist.
![Screenshot 2025-08-25 185835.png](Images/Screenshot%202025-08-25%20185835.png)


### Response Codes :
![Screenshot 2025-08-25 190139.png](Images/Screenshot%202025-08-25%20190139.png)

**1xx**(Information):Interim response to continue request progress or its status before processing the final request.
![Screenshot 2025-08-25 192312.png](Images/Screenshot%202025-08-25%20192312.png)

**2xx**(Success): Request received from Client is processed sucessfully.
![Screenshot 2025-08-25 190453.png](Images/Screenshot%202025-08-25%20190453.png)

**3xx**(Redirection): client must take additional action to complete the request.
![Screenshot 2025-08-25 190752.png](Images/Screenshot%202025-08-25%20190752.png)
![Screenshot 2025-08-25 190924.png](Images/Screenshot%202025-08-25%20190924.png)

**4xx**(Validation Error):Client need to pass correct request to server.
![Screenshot 2025-08
-25 191358.png](Images/Screenshot%202025-08-25%20191358.png)
![Screenshot 2025-08-25 191645.png](Images/Screenshot%202025-08-25%20191645.png)

**5xx**(Server Error):Request got failed at server,even though client passed the valid request.Means something  wrong at server.
![Screenshot 2025-08-25 191952.png](Images/Screenshot%202025-08-25%20191952.png)



## Classes involved in handling an Exception :
This is the hierarchy of classes :
![Screenshot 2025-08-25 192834.png](Images/Screenshot%202025-08-25%20192834.png)

Let's understand the sequence , when any exception occurs:

![Screenshot 2025-08-25 194137-imageonline.co-merged.png](Images/Screenshot%202025-08-25%20194137-imageonline.co-merged.png)

1. DispatcherServlet → sends requests to controllers.

2. If an exception happens, it goes to HandlerExceptionResolverComposite (a chain of resolvers).

3. Flow goes left to right:

   * ExceptionHandlerExceptionResolver → Handles exceptions using @ExceptionHandler.

   * If not handled → ResponseStatusExceptionResolver → Uses @ResponseStatus.

   * If still not handled → DefaultHandlerExceptionResolver → Handles common Spring exceptions.

4. If none handle it → goes to DefaultErrorAttributes.

5. Finally returns a default error response to the client.


Let's  understand this flow with the below example:
![Screenshot 2025-08-25 201000.png](Images/Screenshot%202025-08-25%20201000.png)
![Screenshot 2025-08-25 201144.png](Images/Screenshot%202025-08-25%20201144.png)

* Step 1: Request hits the Controller

   * We call:
      ```java
      GET http://localhost:8080/api/get-user
      ```
   * Code inside getUser() throws:
     ````java
      throw new NullPointerException("throwing null pointer exception for testing");

     ````

* Step 2: DispatcherServlet checks for Exceptions

   * Spring’s DispatcherServlet catches the exception.

   * Now, instead of crashing, it sends the error to the HandlerExceptionResolverComposite (a chain of exception resolvers).

* Step 3: Flow of Exception Resolvers

  * ExceptionHandlerExceptionResolver

      * Checks if there is a custom handler (like @ExceptionHandler(NullPointerException.class) in a @ControllerAdvice).

      * ❌ In your case → No handler exists → Passes to next resolver.

  * ResponseStatusExceptionResolver

      * Checks if the exception has a @ResponseStatus annotation.

      * Example:

          `````java
               @ResponseStatus(HttpStatus.NOT_FOUND)
                class ResourceNotFoundException extends RuntimeException {}
          `````
      * ❌ NullPointerException has no such annotation → Passes to next resolver.

  * DefaultHandlerExceptionResolver

      * Handles common Spring MVC exceptions (e.g., HttpRequestMethodNotSupportedException, HttpMediaTypeNotSupportedException).

      * ❌ NullPointerException is not one of them → Passes further.

* Step 4: Default Error Handling

    * Since no resolver handled it, Spring Boot falls back to DefaultErrorAttributes.

    * This generates the default JSON error response:

        ```java
       {
         "timestamp": "2024-10-22T16:36:34.796+00:00",
         "status": 500,
         "error": "Internal Server Error",
        "path": "/api/get-user"
        }
      ```

* Exception Class Hierarchy (Java side)

  * NullPointerException belongs to the unchecked exceptions (RuntimeException) category.

  * Hierarchy looks like this:
     ![Screenshot 2025-08-25 202019.png](Images/Screenshot%202025-08-25%20202019.png)



  * Spring Boot exception resolvers mainly work with Exception → RuntimeException → your custom/business exceptions.





