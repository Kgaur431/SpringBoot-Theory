# <center> <u> Servlet: </u></center>

As we know that all the web application works between server and client , normal user who get the data and information to any web application then to get information the user use browser and search the related web application address so this user system is client and the system from where the user get the details is called server computer.
To create our normal system to a server system ,we need to install server software(like Apache Tomcat).

### Servlet Project in Eclipse Community Edition**

* Download Apache Tomcat server using the link :https://tomcat.apache.org/download-10.cgi

Then after follow these steps :

* Step 1: Create a Dynamic Web Project

    * Open Eclipse → File → New → Dynamic Web Project.

        * Project name: WelcomeServletProject

        * Target runtime: Select Apache Tomcat

        * Click Finish

    * In the project, we’ll see a folder structure like:
      ![Screenshot 2025-09-04 204423.png](images/Screenshot%202025-09-04%20204423.png)

* Step 3: Create index.html

    * This page will take user input.

      index.html

      ![Screenshot 2025-09-04 204715.png](images/Screenshot%202025-09-04%20204715.png)

    * Explanation
        *
      ````html
         <form action="WelcomeServlet" method="post"> 
      ````
      Sends data to WelcomeServlet.

        * name="username" → The input field value will be accessed in servlet by this name.


* Step 4: Create Servlet Class

  WelcomeServlet.java

    * Right-click src → New → Servlet → Name: WelcomeServlet

      ![Screenshot 2025-09-04 205851.png](images/Screensot%202025-09-04%20205851.png)

    * Explanation:

        * doPost() → Handles POST request from index.html.

        * request.getParameter("username") → Reads user input.

        * PrintWriter → Sends output (HTML) to browser.

        * response.setContentType("text/html") → Makes browser understand it’s HTML output.

* Step 5: Configure web.xml

    * This tells Tomcat which URL maps to which servlet.

      ![Screenshot 2025-09-04 210123.png](images/Screenshot%202025-09-04%20210123.png)

    * Explanation:

        * <servlet> → Defines servlet class.

        * <url-pattern>/WelcomeServlet</url-pattern> → Servlet is called when /WelcomeServlet URL is requested.

* Step 6: Run the Project

    * Right-click project → Run As → Run on Server

    * Select Apache Tomcat → Finish

    * Open in browser:
      ````java
          http://localhost:8080/WelcomeServletProject/index.html
      ````
      Enter a name like Badal, it will show:
      Welcome Badal in Java!



### servlet Mapping:
* What is Servlet Mapping?

* Servlet mapping is the link between a URL pattern and a servlet class. It tells the server:“When a request comes for this URL, use this servlet to handle it.”
  In our below project example:

    1. In web.xml:
        ```xml
        <servlet>
          <servlet-name>LoginServlet</servlet-name>
          <servlet-class>com.example.LoginServlet</servlet-class>
        </servlet>
  
        <servlet-mapping>
          <servlet-name>LoginServlet</servlet-name>
          <url-pattern>/LoginServlet</url-pattern>
        </servlet-mapping>
        ```
  Explanation:

    * <servlet> → Defines the servlet class LoginServlet.

    * <servlet-mapping> → Maps URL /LoginServlet to the LoginServlet class.

    * When the browser sends a request to http://localhost:8080/LoginServletProject/LoginServlet, the server knows which servlet to run.


2. In index.html:
    ```html
     <form action="LoginServlet" method="post">
    ```

    * action="LoginServlet" → This is the URL pattern from servlet mapping.

    * When you click Submit, the request goes to the URL /LoginServlet, and Tomcat executes LoginServlet.java.



* Key Point

* Servlet mapping can be done in two ways:

    * web.xml (deployment descriptor) → What we did in this example.

    * Annotation in servlet class → Modern way using @WebServlet("/LoginServlet").

Example using annotation (no need to modify web.xml):

  ```java
   import jakarta.servlet.annotation.WebServlet;

    @WebServlet("/LoginServlet")
    public class LoginServlet extends HttpServlet {
           // same code as before
      }
   ```

Both methods achieve the same thing: map a URL to a servlet.



**Project to create a from in which we input username , password , submit and show the entered input.**

**Step 1.**  Create index.html

index.html inside WebContent

````html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Login Form</title>
</head>
<body>
    <h2>Login Form</h2>
    <form action="LoginServlet" method="post">
        <label>Username:</label>
        <input type="text" name="username" placeholder="Enter Username" required><br><br>
        <label>Password:</label>
        <input type="password" name="password" placeholder="Enter Password" required><br><br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>
````


* Explanation:

   ```html
     <form action="LoginServlet" method="post"> 
   ``` 
    * Sends form data to LoginServlet.

    * name="username" and name="password" → Input fields accessed in servlet.


**Step 2:** Create Servlet

Right-click src → New → Servlet → Name: LoginServlet

LoginServlet.java

```java
package com.example;

import java.io.IOException;
import java.io.PrintWriter;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

public class LoginServlet extends HttpServlet {
private static final long serialVersionUID = 1L;

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException {
        
        // Get username and password from form
        String username = request.getParameter("username");
        String password = request.getParameter("password");
        
        // Set response type
        response.setContentType("text/html");
        
        // Output response
        PrintWriter out = response.getWriter();
        out.println("<html><body>");
        out.println("<h2>Login Details</h2>");
        out.println("Username: " + username + "<br>");
        out.println("Password: " + password + "<br>");
        out.println("</body></html>");
    }
}
```

* Explanation:

    * doPost() handles POST request from form.

    * request.getParameter("username") → Reads the username.

    * request.getParameter("password") → Reads the password.

    * PrintWriter → Sends HTML response to browser.




**Step 5:** Configure web.xml

WEB-INF/web.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
https://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd"
version="5.0">

    <servlet>
        <servlet-name>LoginServlet</servlet-name>
        <servlet-class>com.example.LoginServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>LoginServlet</servlet-name>
        <url-pattern>/LoginServlet</url-pattern>
    </servlet-mapping>

</web-app>
```


* Explanation:

    * Maps /LoginServlet URL to LoginServlet.java.



**Step 6:** Run the Project

* Right-click project → Run As → Run on Server

* Choose Tomcat → Finish

* Open in browser:

  http://localhost:8080/LoginServletProject/index.html

Enter Username and Password, click Submit, and you’ll see:

Login Details:
Username: [badal]
Password: [mundotiya]

output at console:
Username: Badal
Password: 12345


### Registration Page:

![Screenshot 2025-09-04 220719.png](images/Screenshot%202025-09-04%20220719.png)
![Screenshot 2025-09-04 221658.png](images/Screenshot%202025-09-04%20221658.png)

1. index.html (Frontend Form)
```html

<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>
    <h2>Registration Form</h2>
    <form action="RegisterServlet" method="post">
        <label for="fname">First Name:</label>
        <input type="text" name="fname" required><br><br>

        <label for="lname">Last Name:</label>
        <input type="text" name="lname" required><br><br>

        <label for="email">Email:</label>
        <input type="email" name="email" required><br><br>

        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

2. RegisterServlet.java

```java

import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;

public class RegisterServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    public void doPost(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        // Get form values
        String fname = request.getParameter("fname");
        String lname = request.getParameter("lname");
        String email = request.getParameter("email");

        try {
            // Load JDBC Driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // Connect to database
            Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/yourdb", "root", "password");

            // Insert query
            String query = "INSERT INTO members (firstname, lastname, email) VALUES (?, ?, ?)";
            PreparedStatement ps = con.prepareStatement(query);
            ps.setString(1, fname);
            ps.setString(2, lname);
            ps.setString(3, email);

            int i = ps.executeUpdate();

            if (i > 0) {
                out.println("<h2>Registration Success</h2>");
            } else {
                out.println("<h2>Registration Failed</h2>");
            }

            con.close();
        } catch (Exception e) {
            e.printStackTrace();
            out.println("<h2>Error: " + e.getMessage() + "</h2>");
        }

        out.close();
    }
}
```

3. web.xml (Servlet Mapping)


```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee 
         http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">

    <servlet>
        <servlet-name>RegisterServlet</servlet-name>
        <servlet-class>RegisterServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>RegisterServlet</servlet-name>
        <url-pattern>/RegisterServlet</url-pattern>
    </servlet-mapping>
</web-app>
```




4. Database Setup (MySQL)
```java
CREATE DATABASE yourdb;
USE yourdb;

CREATE TABLE members (
        id INT AUTO_INCREMENT PRIMARY KEY,
        firstname VARCHAR(50),
lastname VARCHAR(50),
email VARCHAR(100) UNIQUE
);
```


Case 1: Registration Success

* You open index.html in the browser.

    * Enter details like:

      First Name: Rahul

      Last Name: Sharma

      Email: rahul@gmail.com

    * Click Submit.

Servlet connects to DB, inserts the record successfully.

* Output on browser:

**Registration Success**


* And in the database table (members) you’ll see a new row added:

```java
 id | firstname | lastname | email
--------------------------------------------
1  | Rahul     | Sharma   | rahul@gmail.com
```


* Case 2: Registration Failed (e.g., duplicate email or DB issue)

    * we try to register again with the same email (which is UNIQUE).

    * The insert query fails.

      Output on browser:
      **Registration Failed**


### write a project which  will:

* Take username & password (password hidden while typing, and not shown in URL).

* Send to FirstServlet.

* FirstServlet forwards the username to SecondServlet.

* SecondServlet shows:

  Hello <username>, Welcome to Home Page.



1. login.html
````html

<!DOCTYPE html>
<html>
<head>
    <title>Login Form</title>
</head>
<body>
    <h2>Login Page</h2>
    <!-- POST hides password in URL -->
    <form action="FirstServlet" method="post">
        <label for="username">Username:</label>
        <input type="text" name="username" required><br><br>

        <label for="password">Password:</label>
        <input type="password" name="password" required><br><br>

        <input type="submit" value="Login">
    </form>
</body>
</html>
````



2. FirstServlet.java
```java
   import java.io.*;
   import javax.servlet.*;
   import javax.servlet.http.*;

public class FirstServlet extends HttpServlet {
private static final long serialVersionUID = 1L;

    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // Get username and password
        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // Here you can add validation if needed
        // Example: check password
        if ("admin".equals(username) && "12345".equals(password)) {
            // Store username in request
            request.setAttribute("username", username);

            // Forward to SecondServlet
            RequestDispatcher rd = request.getRequestDispatcher("SecondServlet");
            rd.forward(request, response);
        } else {
            // If login fails
            response.setContentType("text/html");
            PrintWriter out = response.getWriter();
            out.println("<h2>Login Failed! Invalid Username or Password.</h2>");
            out.close();
        }
    }
}
```

3. SecondServlet.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class SecondServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        // Get username from request
        String username = (String) request.getAttribute("username");

        // Show output
        out.println("<h2>Hello " + username + ", Welcome to Home Page.</h2>");
        out.close();
    }
}
```


4. web.xml (Servlet Configuration)

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee 
         http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
         version="3.1">

    <!-- First Servlet -->
    <servlet>
        <servlet-name>FirstServlet</servlet-name>
        <servlet-class>FirstServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>FirstServlet</servlet-name>
        <url-pattern>/FirstServlet</url-pattern>
    </servlet-mapping>

    <!-- Second Servlet -->
    <servlet>
        <servlet-name>SecondServlet</servlet-name>
        <servlet-class>SecondServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>SecondServlet</servlet-name>
        <url-pattern>/SecondServlet</url-pattern>
    </servlet-mapping>

</web-app>
```




* How It Works (Flow)

    * User opens login.html → enters username & password.

      (Password is hidden and not visible in URL because of POST + type="password")

    * Form → FirstServlet.

    * If username = admin and password = 12345:

        * Request is forwarded to SecondServlet.

        * Output:

          Hello admin, Welcome to Home Page.

    * If login fails:

      Browser shows:
      Login Failed! Invalid Username or Password.



## HttpServletRequest object

**What is HttpServletRequest?**

* HttpServletRequest is an interface in Java Servlet API.

* It represents the client’s request (browser request) sent to the server.

* It is created by the Servlet container (like Tomcat) and passed to your servlet’s service(), doGet(), or doPost() methods.

* Using this object, you can:

    * Read form data (getParameter())

    * Get headers (getHeader())

    * Get cookies/session (getSession())

    * Find request type (getMethod() → GET/POST)

If you submit a form with:
```html
<input type="text" name="x" value="10">
```
Then in Servlet:
```java
String num = request.getParameter("x"); // gives "10"
```


### project:

**project flow:**

1. index.html → User enters x and y

2. Form sends data to Servlet1 using HttpServletRequest

3. Servlet1:
    * Reads x and y from request

    * Calculates sum

    * Stores result in request attribute

    * Forwards request to Servlet2

4. Servlet2:

    * Reads attributes and original inputs

    * Calculates product

* Displays both sum and product


**project implementation :**

1. index.html
```html

<!DOCTYPE html>
<html>
<head>
    <title>Sum and Product</title>
</head>
<body>
    <h2>Enter Numbers</h2>
    <form action="servlet1" method="post">
        x: <input type="number" name="x"><br><br>
        y: <input type="number" name="y"><br><br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>

```


2. Servlet1.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class Servlet1 extends HttpServlet {
    public void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        int x = Integer.parseInt(request.getParameter("x"));
        int y = Integer.parseInt(request.getParameter("y"));

        int sum = x + y;

        // store in request
        request.setAttribute("sum", sum);
        request.setAttribute("x", x);
        request.setAttribute("y", y);

        // forward to Servlet2
        RequestDispatcher rd = request.getRequestDispatcher("servlet2");
        rd.forward(request, response);
    }
}
```


3. Servlet2.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class Servlet2 extends HttpServlet {
    public void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        int x = (int) request.getAttribute("x");
        int y = (int) request.getAttribute("y");
        int sum = (int) request.getAttribute("sum");

        int product = x * y;

        out.println("<h2>Results</h2>");
        out.println("Sum = " + sum + "<br>");
        out.println("Product = " + product);
    }
}
```


4. web.xml (Servlet mapping)
```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">

    <servlet>
        <servlet-name>servlet1</servlet-name>
        <servlet-class>Servlet1</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>servlet1</servlet-name>
        <url-pattern>/servlet1</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>servlet2</servlet-name>
        <servlet-class>Servlet2</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>servlet2</servlet-name>
        <url-pattern>/servlet2</url-pattern>
    </servlet-mapping>

</web-app>
```


Output for input (x=10, y=10)

Sum = 20

Product = 100





### project:
**“Create a Login Application using Servlets where the user has only 3 attempts to enter the correct password."**

* If the password is correct → show WELCOME TO HOME PAGE.

* If the password is incorrect → reduce the attempt count and show how many attempts are left, then reload index.html.

* If all attempts are used → show ATTEMPTS OVER, CONTACT ADMIN.”**


Project Implementation :

1. index.html (Login Form)
````html

<!DOCTYPE html>
<html>
<head>
    <title>Login Page</title>
</head>
<body>
    <h2>Login</h2>
    <form action="servlet1" method="post">
        Password: <input type="password" name="password"><br><br>
        <input type="submit" value="Login">
    </form>
</body>
</html>
````

2. Servlet1.java
```java

import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class Servlet1 extends HttpServlet {
    static int count = 3; // total allowed attempts

    @Override
    protected void service(HttpServletRequest req, HttpServletResponse resp) 
            throws ServletException, IOException {

        String password = req.getParameter("password");
        PrintWriter out = resp.getWriter();
        resp.setContentType("text/html");

        if ("son2023".equals(password)) {
            out.print("<h2>WELCOME TO HOME PAGE</h2>");
        } 
        else if (count > 1) {
            count--;
            out.print("<h3>INVALID PASSWORD, " + count + " ATTEMPTS LEFT</h3>");
            RequestDispatcher rd = req.getRequestDispatcher("index.html");
            rd.include(req, resp);
        } 
        else {
            // forward to Servlet2 when attempts are over
            RequestDispatcher rd = req.getRequestDispatcher("servlet2");
            rd.forward(req, resp);
        }
    }
}
```


3. Servlet2.java (When attempts are over)
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class Servlet2 extends HttpServlet {
    @Override
    protected void service(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();
        out.print("<h2>ATTEMPTS OVER, CONTACT ADMIN</h2>");
    }
}
```


4. web.xml (Servlet Configuration)
```xml

<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">

    <servlet>
        <servlet-name>servlet1</servlet-name>
        <servlet-class>Servlet1</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>servlet1</servlet-name>
        <url-pattern>/servlet1</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>servlet2</servlet-name>
        <servlet-class>Servlet2</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>servlet2</servlet-name>
        <url-pattern>/servlet2</url-pattern>
    </servlet-mapping>

</web-app>

```

**Flow of the Project**

1. User opens index.html → enters password.

2. Servlet1 receives it (via HttpServletRequest).
    * If correct → Show Welcome Page.

    * If wrong but attempts remain → Show Invalid Password and attempts left.

    * If attempts = 0 → Forward to Servlet2.

3. Servlet2 → Displays Attempts Over, Contact Admin.


output:
* Case 1: Correct Password (son2023)

  User enters password = son2023
  Output:

  WELCOME TO HOME PAGE

* Case 2: Wrong Password (Attempts Remaining)

  User enters wrong password (e.g., abc123)

  Suppose 3 attempts allowed (count = 3 initially):

    * First wrong attempt → count = 2

      INVALID PASSWORD, 2 ATTEMPTS LEFT

  (index.html form reloads again for retry)

    * Second wrong attempt → count = 1

      INVALID PASSWORD, 1 ATTEMPT LEFT

* Case 3: Attempts Over

* User enters wrong password third time (count becomes 0)

* Servlet1 forwards request to Servlet2 →

Output:

    ATTEMPTS OVER, CONTACT ADMIN


## Session:

* What is Session?

    * A Session is a way to store user-specific data on the server across multiple requests.

    * When a user logs in (or starts interacting with the web app), the server creates a unique session for them.

    * The session is identified by a Session ID (usually stored in a cookie like JSESSIONID).

    * Unlike static/global variables, session data is different for each user.

* How it Works

    * User sends the first request → Server creates a new session.

    * Server gives back a Session ID to the client (stored in browser cookies).

    * On every next request, the client automatically sends this Session ID to the server.

    * Using the ID, the server fetches that user’s data.

    * Session ends when:

        * User logs out,

        * Session timeout happens (default 30 mins), or

        * Server restarts.


**Example: Login Attempt Counter using Session**

We will fix the earlier project (where static int count was global for all users).
Now, each user will have their own attempt counter stored in HttpSession.


1. index.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Login Page with Session</title>
</head>
<body>
    <h2>Login</h2>
    <form action="login" method="post">
        Password: <input type="password" name="password"><br><br>
        <input type="submit" value="Login">
    </form>
</body>
</html>
```

2. LoginServlet.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoginServlet extends HttpServlet {
    private static final String CORRECT_PASSWORD = "son2023";

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {

        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();

        HttpSession session = req.getSession();  // create/get session

        // Check if user already has an attempt count
        Integer attempts = (Integer) session.getAttribute("attempts");
        if (attempts == null) {
            attempts = 3;  // first time → 3 attempts allowed
        }

        String password = req.getParameter("password");

        if (CORRECT_PASSWORD.equals(password)) {
            out.println("<h2>WELCOME TO HOME PAGE</h2>");
            session.invalidate();  // clear session on success
        }
        else {
            attempts--;
            session.setAttribute("attempts", attempts);

            if (attempts > 0) {
                out.println("<h3>INVALID PASSWORD, " + attempts + " ATTEMPTS LEFT</h3>");
                RequestDispatcher rd = req.getRequestDispatcher("index.html");
                rd.include(req, resp);
            }
            else {
                resp.sendRedirect("lock"); // forward to LockServlet
            }
        }
    }
}

```


3. LockServlet.java
```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LockServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) 
            throws ServletException, IOException {
        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();

        out.println("<h2>ATTEMPTS OVER, CONTACT ADMIN</h2>");
    }
}
```


4. web.xml
```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">

    <servlet>
        <servlet-name>login</servlet-name>
        <servlet-class>LoginServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>login</servlet-name>
        <url-pattern>/login</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>lock</servlet-name>
        <servlet-class>LockServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>lock</servlet-name>
        <url-pattern>/lock</url-pattern>
    </servlet-mapping>

</web-app>
```

***Output Flow**

1. User opens index.html → enters password.

2. If correct:

   WELCOME TO HOME PAGE

3. If wrong:

    * 1st wrong → INVALID PASSWORD, 2 ATTEMPTS LEFT

    * 2nd wrong → INVALID PASSWORD, 1 ATTEMPT LEFT

    * 3rd wrong → Redirects to LockServlet:
      ❌ ATTEMPTS OVER, CONTACT ADMIN

4. Each user has their own session → So if one user fails 3 times, it won’t affect others.


## Cookies:

* What are Cookies?

    * Cookies are small pieces of data that a website stores in your browser (like Chrome, Edge, etc.).

    * They help websites “remember” information about you between different visits or page reloads.

    * Think of a cookie as a small note that the website gives to your browser, and the browser gives it back to the website every time you return.

* Why do we use Cookies?

    * Remember users (stay logged in after login).

    * Session management (shopping carts, login state).

    * Personalization (language, theme, preferences).

    * Tracking (ads, analytics).

Without cookies, websites would forget you every time you go to a new page.



* How Cookies Work in Facebook Login

1. WE enter username & password → Facebook verifies them on the server.

2. Server creates a session → If login is correct, Facebook creates a session ID.

3. Session ID stored in a cookie → This cookie is sent back to your browser.

   Example:
    ```java
        Cookie: session_id=xyz12345;
    ```
4. Browser saves the cookie → Now your browser keeps this session cookie.
5. Next time you open Facebook → Your browser automatically sends the cookie back.
     ```java
        GET /home
        Cookie: session_id=xyz12345;
     ```
   Facebook sees the cookie, finds your session, and knows you are already logged in.

6. Logout → When you log out, Facebook deletes the cookie (or makes it invalid).


Without cookies → You would need to log in again on every page refresh or click.
With cookies → You stay logged in until you log out or the cookie expires.


## JSP/Servlet project that shows how cookies work just like Facebook login.


1. login.jsp (Login Form)
```html
<%@ page language="java" %>
<html>
<head>
    <title>Login Page</title>
</head>
<body>
    <h2>Facebook-like Login (Cookie Demo)</h2>
    <form action="LoginServlet" method="post">
        Username: <input type="text" name="username" required><br><br>
        Password: <input type="password" name="password" required><br><br>
        <input type="submit" value="Login">
    </form>
</body>
</html>
```


2. LoginServlet.java

This servlet will show the login form and handle login.

```java
package com.demo;

import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoginServlet extends HttpServlet {

    // Show login form (GET request)
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h2>Facebook-like Login (Cookie Demo)</h2>");
        out.println("<form action='login' method='post'>");
        out.println("Username: <input type='text' name='username' required><br><br>");
        out.println("Password: <input type='password' name='password' required><br><br>");
        out.println("<input type='submit' value='Login'>");
        out.println("</form>");
        out.println("</body></html>");
    }

    // Handle login (POST request)
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // 👉 In real apps, validate from DB
        if ("admin".equals(username) && "12345".equals(password)) {

            // Create cookie
            Cookie userCookie = new Cookie("username", username);
            userCookie.setMaxAge(30 * 60); // valid for 30 mins
            response.addCookie(userCookie);

            // Redirect to welcome page
            response.sendRedirect("welcome");
        } else {
            response.setContentType("text/html");
            PrintWriter out = response.getWriter();
            out.println("<html><body>");
            out.println("<h3 style='color:red;'>Invalid login! Try again</h3>");
            out.println("<a href='login'>Go Back</a>");
            out.println("</body></html>");
        }
    }
}
```


3. WelcomeServlet.java

Reads the cookie and shows the welcome page.
````java
package com.demo;

import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.*;
import javax.servlet.http.*;

public class WelcomeServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String username = null;

        // Read cookies
        Cookie[] cookies = request.getCookies();
        if (cookies != null) {
            for (Cookie c : cookies) {
                if (c.getName().equals("username")) {
                    username = c.getValue();
                }
            }
        }

        if (username == null) {
            response.sendRedirect("login"); // no cookie -> go to login
        } else {
            out.println("<html><body>");
            out.println("<h2>Welcome " + username + "! </h2>");
            out.println("<p>You are logged in using Cookies (like Facebook remembers you).</p>");
            out.println("<a href='logout'>Logout</a>");
            out.println("</body></html>");
        }
    }
}
````




4. LogoutServlet.java

Deletes the cookie and redirects to login.

```java

package com.demo;

import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.*;
import javax.servlet.http.*;

public class LogoutServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 👉 Get cookies and delete
        Cookie[] cookies = request.getCookies();
        if (cookies != null) {
            for (Cookie c : cookies) {
                if (c.getName().equals("username")) {
                    c.setMaxAge(0); // delete cookie
                    response.addCookie(c);
                }
            }
        }

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h3>You are logged out successfully.</h3>");
        out.println("<a href='login'>Login Again</a>");
        out.println("</body></html>");
    }
}
```

5. web.xml (Servlet Mapping)
```xml

<web-app xmlns="http://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://jakarta.ee/xml/ns/jakartaee
         http://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd"
         version="5.0">

    <servlet>
        <servlet-name>LoginServlet</servlet-name>
        <servlet-class>com.demo.LoginServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>LoginServlet</servlet-name>
        <url-pattern>/login</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>WelcomeServlet</servlet-name>
        <servlet-class>com.demo.WelcomeServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>WelcomeServlet</servlet-name>
        <url-pattern>/welcome</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>LogoutServlet</servlet-name>
        <servlet-class>com.demo.LogoutServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>LogoutServlet</servlet-name>
        <url-pattern>/logout</url-pattern>
    </servlet-mapping>
</web-app>
```

**Flow**

* Go to http://localhost:8080/CookiesLoginDemo/login

* Enter admin / 12345 → Cookie created → Redirects to /welcome

* WelcomeServlet reads cookie → Shows welcome message

* Click Logout → Cookie deleted → Back to login



## Life Cycle of Servlet

![Screenshot 2025-09-05 022512.png](images/Screenshot%202025-09-05%20022512.png)
1. Loading & Instantiation

    * The servlet container (like Tomcat) loads your servlet class into memory.

    * It creates one object of the servlet.

    * This happens only one time → when the servlet is used for the first time (or at server startup).

2. Initialization (init())

    * After creating the servlet object, container calls the init() method.

    * This is used for setup work that you need only once, like:
        * Connecting to a database

        * Loading configuration files

3. Request Handling (service())

* Every time a user sends a request (like typing a URL or submitting a form), the service() method is called.

* It checks the type of request:
    * If it’s GET → calls doGet()

    * If it’s POST → calls doPost()

4. Destruction (destroy())

    * When the server is shutting down (or you undeploy the app), the destroy() method is called.

    * Here we clean up things:
        * Close database connections

        * Free memory or resources

### project:

1. index.html (Entry Page)
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Visitor Counter</title>
</head>
<body style="font-family: Arial; text-align:center; margin-top:50px;">
    <h1>Welcome to Visitor Counter Project 🚀</h1>
    <p>This project shows the <b>Servlet Life Cycle</b> in action.</p>
    <a href="counter">
        <button style="padding:10px 20px; font-size:16px;">Go to Counter</button>
    </a>
</body>
</html>
```


2. VisitorCounterServlet.java
````java
package com.demo;

import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class VisitorCounterServlet extends HttpServlet {

    private int visitorCount; // counter variable

    // Constructor → Called once when servlet object is created
    public VisitorCounterServlet() {
        System.out.println("Servlet object created (Constructor called).");
    }

    // init() → Called once at startup
    public void init() throws ServletException {
        visitorCount = 0; // initialize counter
        System.out.println("Servlet initialized → init() called.");
    }

    // doGet() → Called for every request
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        
        visitorCount++; // increase visitor count

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        out.println("<html><body style='font-family:Arial; text-align:center; margin-top:50px;'>");
        out.println("<h2>Visitor Counter </h2>");
        out.println("<p>You are visitor number: <b>" + visitorCount + "</b></p>");
        out.println("<br><a href='counter'><button>Refresh Page</button></a>");
        out.println("<br><br><a href='index.html'><button>Back to Home</button></a>");
        out.println("</body></html>");

        System.out.println("Request handled → doGet() called. Visitor: " + visitorCount);
    }

    // destroy() → Called once when servlet is destroyed
    public void destroy() {
        System.out.println("Servlet destroyed → destroy() called. Final Visitor Count = " + visitorCount);
    }
}
````


3. web.xml (Servlet Configuration + Welcome File)
```xml

<web-app xmlns="http://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://jakarta.ee/xml/ns/jakartaee
         http://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd"
         version="5.0">

    <!-- Servlet Configuration -->
    <servlet>
        <servlet-name>VisitorCounterServlet</servlet-name>
        <servlet-class>com.demo.VisitorCounterServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>VisitorCounterServlet</servlet-name>
        <url-pattern>/counter</url-pattern>
    </servlet-mapping>

    <!-- Default Welcome Page -->
    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
    </welcome-file-list>
</web-app>
```



# <center><u>JSP(Java/Jakarta Server Page)</u> :</center>

![Screenshot 2025-09-05 031746.png](images/Screenshot%202025-09-05%20031746.png)

* **Left Side → Servlet.java **

    * In a Servlet, we mainly write Java code.

    * If we want to display HTML, we write it inside Java print statements like :
       ```html
           out.println("<h1>Hello</h1>");
       ```

    * So  Servlet = Java code first, HTML inside it.


* **Right Side → JSP**

    * In a JSP, we mainly write HTML.

    * If we want to add Java, we embed it inside special tags like <% %> or <%= %>.

    * So  JSP = HTML code first, Java inside it.

* Servlets : Java-based, difficult to write a lot of HTML.

* JSP  : HTML-based, easier to design web pages, with small amounts of Java.


* Servlet = Java code that generates HTML.

* JSP = HTML page that embeds Java.


### Project: Add Two Numbers (Servlet with addNumbers method)

1. index.html (Form for input)
```html

<!DOCTYPE html>
<html>
<head>
    <title>Add Two Numbers</title>
</head>
<body>
    <h2>Addition Form</h2>
    <form action="add" method="post">
        Enter First Number: <input type="text" name="num1"><br><br>
        Enter Second Number: <input type="text" name="num2"><br><br>
        <input type="submit" value="Add Numbers">
    </form>
</body>
</html>
```
2. AddServlet.java (Servlet with add method)

```java
import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

// Using annotation instead of web.xml
@WebServlet("/add")
public class AddServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    // Separate method to add two numbers
    private int addNumbers(int a, int b) {
        return a + b;
    }

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) 
            throws ServletException, IOException {
        
        // Read numbers from request
        int num1 = Integer.parseInt(request.getParameter("num1"));
        int num2 = Integer.parseInt(request.getParameter("num2"));

        // Call method
        int sum = addNumbers(num1, num2);

        // Send response to browser
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<h2>Result</h2>");
        out.println("<p>The Sum of " + num1 + " and " + num2 + " is: <b>" + sum + "</b></p>");
    }
}

```

4. How to Run

    * Place project in Eclipse/IntelliJ and run on Apache Tomcat.

    * Open browser → http://localhost:8080/AddNumbersServletProject/index.html

    * Enter two numbers → click submit → Servlet runs → shows result.



### JSP Directive Tags

* A directive tag in JSP is like a special instruction for the JSP engine.
* They tell the server how to translate the JSP into a Servlet.
* They always start with:
  ```java
    <%@ ... %>
  ```

There are 3 types:

1. Page Directive

Think of it like settings for our JSP page.

* Example uses:

    * Import Java classes

    * Define error page

    * Set content type

  Examples:
    ```java
      <%@ page import="java.util.Date" %>   <!-- Import Java classes -->
      <%@ page contentType="text/html" %>   <!-- Response type -->
      <%@ page errorPage="error.jsp" %>     <!-- Error handling -->
    ```



2. Include Directive
   Used to reuse header, footer, menus, etc.

   Example:
     ```java
        <%@ include file="header.jsp" %>

     ```

3. Taglib Directive
   Adding new custom tags (like JSTL tags).
   It makes JSP more powerful without writing Java code inside.

   Example:
   ```java
      %@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
      <c:forEach var="x" items="${list}">
      <p>${x}</p>
      </c:forEach>
   ```



### Project: Add Two Numbers (Using JSP)

1. index.html (Form Page)

```html
<!DOCTYPE html>
<html>
<head>
    <title>Add Two Numbers</title>
</head>
<body>
    <h2>Addition Form</h2>
    <form action="add.jsp" method="post">
        Enter First Number: <input type="text" name="num1"><br><br>
        Enter Second Number: <input type="text" name="num2"><br><br>
        <input type="submit" value="Add Numbers">
    </form>
</body>
</html>
```


2. add.jsp (Processing + Display Result)
```html

<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
    <title>Result Page</title>
</head>
<body>
    <h2>Result</h2>

    <%
        // Get parameters
        String n1 = request.getParameter("num1");
        String n2 = request.getParameter("num2");

        int sum = 0;
        boolean valid = true;

        try {
            int num1 = Integer.parseInt(n1);
            int num2 = Integer.parseInt(n2);
            sum = num1 + num2;
        } catch (Exception e) {
            valid = false;
        }
    %>

    <% if(valid) { %>
        <p>The Sum of <b><%= n1 %></b> and <b><%= n2 %></b> is: <b><%= sum %></b></p>
    <% } else { %>
        <p style="color:red;">Invalid input! Please enter valid numbers.</p>
    <% } %>

</body>
</html>
```



### Calculator
1. JSP file
```html
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator JSP</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        input[type=number] { width: 100px; }
        input[type=submit] { padding: 5px 15px; }
        .result { margin-top: 20px; font-weight: bold; }
    </style>
</head>
<body>
    <h2>Simple Calculator in JSP</h2>

    <form method="post">
        Number 1: <input type="number" name="num1" required><br><br>
        Number 2: <input type="number" name="num2" required><br><br>
        <input type="submit" value="Calculate">
    </form>

<%
    // Get input values
    String str1 = request.getParameter("num1");
    String str2 = request.getParameter("num2");

    if (str1 != null && str2 != null) {
        try {
            int a = Integer.parseInt(str1);
            int b = Integer.parseInt(str2);

            int add = a + b;
            int sub = a - b;
            int mul = a * b;
            String div = (b != 0) ? String.valueOf(a / b) : "Cannot divide by zero";
%>
    <div class="result">
        <h3>Results:</h3>
        <p>Addition: <%= add %></p>
        <p>Subtraction: <%= sub %></p>
        <p>Multiplication: <%= mul %></p>
        <p>Division: <%= div %></p>
    </div>
<%
        } catch (NumberFormatException e) {
%>
    <p style="color:red;">Invalid input! Please enter valid numbers.</p>
<%
        }
    }
%>

</body>
</html>

```

2. How to Run

* Right-click project → Run As → Run on Server.

* Choose Tomcat Server.

* Browser opens:

  http://localhost:8080/SimpleCalculator/index.jsp


* Enter two numbers and click Calculate.


3. Output :

Number 1: 10
Number 2: 5

Output on the browser:

Results:

Addition: 15

Subtraction: 5

Multiplication: 50

Division: 2


## Implicit Objects

**What are Implicit Objects in JSP?**

* Definition:
  Implicit objects are special Java objects that the JSP engine automatically provides to us.
  we do not need to declare or initialize them; they are available for use directly in our JSP page.

* Purpose:
  They help us interact with the request, response, session, application, configuration, and output easily.

  The 9 Standard Implicit Objects

| Implicit Object | Type/Class             | Description & Usage Example |
|-----------------|----------------------|----------------------------|
| **request**     | `HttpServletRequest`  | Contains HTTP request info such as form data, headers, and URL parameters. <br>**Example:** `request.getParameter("num1")` |
| **response**    | `HttpServletResponse` | Used to send response to the client, set content type, or redirect. <br>**Example:** `response.setContentType("text/html")` |
| **out**         | `JspWriter`           | Used to send output to the client. <br>**Example:** `<%= out.println("Hello") %>` |
| **session**     | `HttpSession`         | Represents a user session across multiple requests. <br>**Example:** `session.setAttribute("user", "Badal")` |
| **application** | `ServletContext`      | Represents application scope; data shared across all users. <br>**Example:** `application.setAttribute("appName","MyApp")` |
| **config**      | `ServletConfig`       | Provides configuration info for the servlet/JSP. <br>**Example:** `config.getInitParameter("paramName")` |
| **pageContext** | `PageContext`         | Gives access to page attributes and all other implicit objects. <br>**Example:** `pageContext.setAttribute("x", 10)` |
| **page**        | `Object`              | Refers to the current JSP page object itself. Rarely used. |
| **exception**   | `Throwable`           | Used only in JSP error pages to access the exception. <br>**Example:** `<%= exception.getMessage() %>` |

**Notes:**
- Most commonly used objects: `request`, `response`, `out`, `session`, `application`.
- They help **avoid boilerplate code** in JSP page.


### Expression Language

* What is Expression Language (EL)?

  Expression Language (EL) is a feature in JSP (JavaServer Pages) that simplifies how we access data stored in Java objects (like request, session, and application attributes) directly in JSP pages — without writing Java code.

* Purpose of EL:

    * To make JSP pages cleaner and easier to read

    * To remove the need for Java code (<% %>) inside JSP files

    * To access data like form inputs, session attributes, request parameters, etc., in a declarative way


* EL Syntax:
   ```java
      ${<objectScope>.<attributeName>}
    ```


* Example:

    * Without EL (using Java code in JSP):
      ````java
         <%
          String username = (String) session.getAttribute("username");
           out.println(username);
         %> 
      ````

    * With EL:
      ````java
         ${sessionScope.username}
      ````


**projects:**

1. index.html (Form Page)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Login Page</title>
</head>
<body>
    <h2>Login Form</h2>
    <form action="LoginServlet" method="post">
        Username: <input type="text" name="username" required><br><br>
        Password: <input type="password" name="password" required><br><br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```


2. LoginServlet.java
```java
package com.example;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

@WebServlet("/LoginServlet")
public class LoginServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // Store in session
        HttpSession session = request.getSession();
        session.setAttribute("username", username);
        session.setAttribute("password", password);

        // Forward to JSP
        request.getRequestDispatcher("display.jsp").forward(request, response);
    }
}
```


3.display.jsp (Using Expression Language)
```html
<%@ page contentType="text/html;charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head>
    <title>Display Page</title>
</head>
<body>
    <h2>Welcome!</h2>
    <p><strong>Username:</strong> ${sessionScope.username}</p>
    <p><strong>Password:</strong> ${sessionScope.password}</p>
</body>
</html>
```

output:
```java
Login Form

Username: [Tina]

Password: [1234]

        [ Submit ]
```

After Clicking Submit

```java
Welcome!

Username: tina

Password: 1234
```



## Maven Project

* What is a Maven Project?

  Maven is a build automation and dependency management tool for Java projects. A Maven Project is a Java project structured in a specific way so that Maven can build, run, test, and package it.


* Why Use Maven?

| Feature | Benefit |
|---------|---------|
| Dependency Management | Easily manage and add libraries (e.g., Servlet, JSP, JDBC) from the internet |
| Build Automation | Automate compiling, testing, packaging into `.jar` or `.war` |
| Standard Structure | Projects follow a common folder layout, making them easier to manage and share |
| Integration | Works well with IDEs (Eclipse, IntelliJ) and CI tools (Jenkins, etc.) |


* Key Files in a Maven Project

    * pom.xml: Project Object Model — defines the project, dependencies, plugins, etc.

    * src/main/java/: Java source code

    * src/main/webapp/: Web resources (JSP, HTML, etc.)

    * target/: Where compiled .class files and .war/.jar are generated.


* How to Create a Maven Project in Eclipse (Step-by-Step)

    * Prerequisites:

        * Eclipse IDE for Enterprise Java Developers

        * Apache Tomcat installed

        * Java installed (JDK 8 or higher)


* Step-by-Step: Create Maven Web Project in Eclipse:

    * step 1. Open Eclipse

        * Go to: File → New → Maven Project
    * step 2. Maven Project Wizard

        * Check Create a simple project (skip archetype selection) → Click Next
    * step 3. Project Details

      Enter:

        * Group ID: com.example

        * Artifact ID: LoginApp

        * Packaging: war

        * Version: (Keep default or 1.0-SNAPSHOT)

        * Click Finish
    *  step 4. Project Structure Created:
       ![Screenshot 2025-09-05 074402.png](images/Screenshot%202025-09-05%20074402.png)



### Project Name: LoginApp

* Project Structure (Maven)
  ![Screenshot 2025-09-05 081543.png](images/Screenshot%202025-09-05%20081543.png)

* pom.xml
  ```java
  <project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>LoginApp</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <dependencies>
        <!-- Servlet API -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>

        <!-- JSP API -->
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>javax.servlet.jsp-api</artifactId>
            <version>2.3.3</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
  </project>
  ```

* LoginServlet.java
  ```java
    package com.example;

   import java.io.IOException;
   import javax.servlet.*;
   import javax.servlet.annotation.WebServlet;
   import javax.servlet.http.*;

    @WebServlet("/LoginServlet")
    public class LoginServlet extends HttpServlet {
      protected void doPost(HttpServletRequest request, HttpServletResponse response)
      throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        HttpSession session = request.getSession();
        session.setAttribute("username", username);
        session.setAttribute("password", password);

        RequestDispatcher dispatcher = request.getRequestDispatcher("display.jsp");
        dispatcher.forward(request, response);
    }
   }
   ```

* index.html
   ```html
     <!DOCTYPE html>
     <html>
       <head>
        <title>Login Page</title>
       </head>
       <body>
           <h2>Login</h2>
           <form action="LoginServlet" method="post">
              Username: <input type="text" name="username" required><br><br>
              Password: <input type="password" name="password" required><br><br>
             <input type="submit" value="Submit">
           </form>
       </body>
    </html>
   ```

* display.jsp
  ```html
     <%@ page contentType="text/html;charset=UTF-8" %>
     <!DOCTYPE html>
      <html>
        <head>
             <title>Welcome</title>
        </head>
        <body>
             <h2>Login Successful</h2>
             <p><strong>Username:</strong> ${sessionScope.username}</p>
             <p><strong>Password:</strong> ${sessionScope.password}</p>
        </body>
      </html>
  ```

* How to Run in Eclipse

    * Import Maven Project:
      File → Import → Maven → Existing Maven Projects → Select your folder.

    * Add Tomcat Server:
      Servers → Right-click → New → Apache Tomcat

    * Run Project:
      Right-click project → Run As → Run on Server

    * Open in browser:
      http://localhost:8080/LoginApp/index.html

We will see the Login Form:
```java
       Login

    Username: [ tina ]

    Password: [ 1234 ]

        [ Submit ]
```
Submit the Form

* This sends the data to LoginServlet.java

* Servlet stores data in session

* Then forwards you to display.jsp

Rendered output using Expression Language:

 ```java
   Login Successful

   Username: tina

   Password: 1234
 ```
 



