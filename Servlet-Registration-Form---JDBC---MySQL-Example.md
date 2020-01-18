This article is a series of Servlet Tutorial. In this article, we will build a simple Employee Registration module using Servlet, JDBC, and MySQL database.

Notice that in this article, we are not using JSP to develop a web application. If you want to use JSP and servlet together then check out below tutorials:


In this example, we will write the JDBC code separate from the Servlet. Servlet file we will be used only for handling HTTP request and business logic. We use the JDBC API to connect to the MySQL database.

You can download the source code of this article from my GitHub repository. The link has given at end of this article.

# What we will build?
We will build a simple Employee Registration module using Servlet, JDBC, and MySQL database. Here is the registration form:


# Tools and technologies used
* IDE - Eclipse Neon.3
* JDK - 1.8 or later
* Apache Tomcat - 8.5
* MySQL - mysql-connector-java-8.0.13.jar
* Servlet - 2.5+
# Development Steps
1. Create an Eclipse Dynamic Web Project
1. Add Dependencies
1. Project Structure
1. MySQL Database Setup
1. Create a JavaBean - Employee.java
1. Create a EmployeeDao.java
1. Create a employeeregister.html
1. Create a employeedetail.html
1. Demo

# employeeregister.html
```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="ISO-8859-1">
    <title>Insert title here</title>
</head>

<body>
    <div align="center">
        <h1>Employee Register Form</h1>
        <form action="register" method="post">
            <table style="with: 80%">
                <tr>
                    <td>First Name</td>
                    <td><input type="text" name="firstName" /></td>
                </tr>
                <tr>
                    <td>Last Name</td>
                    <td><input type="text" name="lastName" /></td>
                </tr>
                <tr>
                    <td>UserName</td>
                    <td><input type="text" name="username" /></td>
                </tr>
                <tr>
                    <td>Password</td>
                    <td><input type="password" name="password" /></td>
                </tr>
                <tr>
                    <td>Address</td>
                    <td><input type="text" name="address" /></td>
                </tr>
                <tr>
                    <td>Contact No</td>
                    <td><input type="text" name="contact" /></td>
                </tr>
            </table>
            <input type="submit" value="Submit" />
        </form>
    </div>
</body>
</html>
```
# employeedetails.html
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
	<h1>Employee successfully registered !</h1>
</body>
</html>
```
# login.html
```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="ISO-8859-1">
    <title>Insert title here</title>
</head>

<body>
    <div align="center">
        <h1>Employee Login Form</h1>
        <form action="login" method="post">
            <table style="with: 100%">
                <tr>
                    <td>UserName</td>
                    <td><input type="text" name="username" /></td>
                </tr>
                <tr>
                    <td>Password</td>
                    <td><input type="password" name="password" /></td>
                </tr>
            </table>
            <input type="submit" value="Submit" />
        </form>
    </div>
</body>
</html>
```
# loginsuccess.html
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
 <div align="center">
  <h1>You have logined successfully</h1>
 </div>
</body>
</html>
```

