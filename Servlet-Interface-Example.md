The Servlet interface is the central abstraction of the Java Servlet API. All servlets implement this interface either directly, or more commonly, by extending a class that implements the interface. The two classes in the Java Servlet API that implement the Servlet interface are GenericServlet and HttpServlet. For most purposes, Developers will extend HttpServlet to implement their servlets.

This interface defines methods to initialize a servlet, to service requests, and to remove a servlet from the server. These are known as life-cycle methods and are called in the following sequence:

1. The servlet is constructed, then initialized with the init method.
1. Any calls from clients to the service method are handled.
1. The servlet is taken out of service, then destroyed with the destroy method, then garbage collected and finalized.

## Servlet interface class diagram
The below diagram shows the two classes in the Java Servlet API that implement the Servlet interface are GenericServlet and HttpServlet.

diagram here

## Servlet interface methods
Below diagram shows a list of Servlet interface methods:

diagram here

From Servlet 4.0.1, the Servlet interface provides below list of methods:
* void	destroy() - Called by the servlet container to indicate to a servlet that the servlet is being taken out of service.
* String	getInitParameter(String name) - Returns a String containing the value of the named initialization parameter, or null if the parameter does not exist.
* Enumeration<String>	getInitParameterNames() - Returns the names of the servlet's initialization parameters as an Enumeration of String objects, or an empty Enumeration if the servlet has no initialization parameters.
* ServletConfig	getServletConfig() - Returns this servlet's ServletConfig object.
* ServletContext	getServletContext() - Returns a reference to the ServletContext in which this servlet is running.
* String	getServletInfo() - Returns information about the servlet, such as author, version, and copyright.
* String	getServletName() - Returns the name of this servlet instance.
* void	init() - A convenience method which can be overridden so that there's no need to call super.init(config).
* void	init(ServletConfig config) - Called by the servlet container to indicate to a servlet that the servlet is being placed into service.
* void	log(String msg) - Writes the specified message to a servlet log file, prepended by the servlet's name.
* void	log(String message, Throwable t) - Writes an explanatory message and a stack trace for a given Throwable exception to the servlet log file, prepended by the servlet's name.
* abstract void	service(ServletRequest req, ServletResponse res) - Called by the servlet container to allow the servlet to respond to a request.

## Servlet interface example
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

In this example, we create ServletImpl which implements Servlet interface and it's all methods. Let's use @WebServlet annotation to define Servlet component so that web.xml is not required.
```java
package net.javaguides.servlet.tutorial;

import java.io.IOException;

import java.io.PrintWriter;

import javax.servlet.Servlet;
import javax.servlet.ServletConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.annotation.WebServlet;

@WebServlet("/ServletInterface")
public class ServletImpl implements Servlet {

    private ServletConfig config = null;

    @Override
    public void init(ServletConfig config) throws ServletException {
        this.config = config;
        System.out.println("iniside init method : " + config.getServletName());

    }

    @Override
    public ServletConfig getServletConfig() {
        return this.config;
    }

    @Override
    public void service(ServletRequest req, ServletResponse res) throws ServletException, IOException {
        System.out.println("inside service method");
        res.setContentType("text/html");

        PrintWriter out = res.getWriter();
        out.print("<html><body>");
        out.print("<b> Servlet Interface Example</b>");
        out.print("</body></html>");
    }

    @Override
    public String getServletInfo() {
        return "Demonstrated implementaton of Servlet interface";
    }

    @Override
    public void destroy() {
        System.out.println("inside destroy method");
    }
}
```
Output:
Let's deploy above servlet in web container like tomcat 8 and hit http://localhost:8080/java-servlet-tutorial/ServletInterface link in browser will result below web page:

diagram here