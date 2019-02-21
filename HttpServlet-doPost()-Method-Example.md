In this post, we will demonstrate the usage of the HttpServlet class provided doPost() method with an example. the doPost() method is called by the server (via the service method) to allow a servlet to handle a POST request. Generally, we use the doPost() method for sending information to the server like HTML form data.

## Add servlet dependency to pom.xml or classpath
Let's add servlet 4.0.1 dependency to pom.xml:
```xml
        <!-- https://mvnrepository.com/artifact/javax.servlet/javax.servlet-api -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>
```
If your project is not a maven project then you can download jar file and keep in classpath.

### Handling HTTP POST Request Example
Here we will develop a servlet that handles an HTTP POST request. Let's create a student.jsp file which contains a Student registration HTML form code:

```jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
	pageEncoding="ISO-8859-1"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>JSP Actions Example</title>
</head>
<body>

<h1> Student Registration Page</h1>
	<form action="<%= request.getContextPath() %>/StudentServlet" method="post">
		First Name: <input type="text" name="firstName">
		<br> <br> 
		
		Last Name: <input type="text" name="lastName">
		<br> <br> 
		
		Email ID: <input type="email" name="emailId">
		<br> <br> 
		
		Password: <input type="password" name="password"><br>
		
		<br> 
		<input type="submit" value="register">
	</form>
</body>
</html>
```
Notice that the action parameter of the form tag specifies a URL. The URL identifies a servlet to process the HTTP POST request.

Let's run this example in tomcat server and hit http://localhost:8080/java-servlet-tutorial/student.jsp link into a browser will result below web page:

diagram here
Let's create StudentServlet.java file and enter the following code into it. The doPost( ) method is overridden to process any HTTP POST requests that are sent to this servlet. It uses the getParameter( ) method of HttpServletRequest to obtain the selection that was made by the user. A response is then formulated.
```java
package net.javaguides.servlet.tutorial.examples;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/StudentServlet")
public class StudentServlet extends HttpServlet {

    private static final long serialVersionUID = 1 L;

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

        String firstName = req.getParameter("firstName");
        String lastName = req.getParameter("lastName");
        String emailId = req.getParameter("emailId");
        String password = req.getParameter("password");

        resp.setContentType("text/html");
        PrintWriter printWriter = resp.getWriter();
        printWriter.print("<html>");
        printWriter.print("<body>");
        printWriter.print("<h1>Student Resistration Form Data</h1>");
        printWriter.print("<p> firstName :: " + firstName + "</p>");
        printWriter.print("<p> lastName :: " + firstName + "</p>");
        printWriter.print("<p> firstName :: " + firstName + "</p>");
        printWriter.print("<p> firstName :: " + firstName + "</p>");
        printWriter.print("</body>");
        printWriter.print("</html>");
        printWriter.close();

        System.out.println("firstName :: " + firstName);
        System.out.println("lastName :: " + lastName);
        System.out.println("emailId :: " + emailId);
        System.out.println("password :: " + password);
    }
}
```

Let's fill above Student registration form and hit submit button will result below page:

diagram here

## Reference
* https://javaee.github.io/javaee-spec/javadocs/javax/servlet/http/HttpServlet.html