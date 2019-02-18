In this example, we will discuss how to @MultipartConfig annotation to handle file upload through a servlet.

The @MultipartConfig annotation, when specified on a Servlet, indicates that the request it expects is of type multipart/form-data. The HttpServletRequest object of the corresponding servlet must make available the mime attachments via the getParts and getPart methods to iterate over the various mime attachments.

## The @MultipartConfig annotation attributes
The below diagram shows that class diagram of @MultipartConfig annotation:

diagram here

The @MultipartConfig annotation supports the following optional attributes:

* location: An absolute path to a directory on the file system. The location attribute does not support a path relative to the application context. This location is used to store files temporarily while the parts are processed or when the size of the file exceeds the specified fileSizeThreshold setting. The default location is "".

* fileSizeThreshold: The file size in bytes after which the file will be temporarily stored on disk. The default size is 0 bytes.

* MaxFileSize: The maximum size allowed for uploaded files, in bytes. If the size of any uploaded file is greater than this size, the web container will throw an exception (IllegalStateException). The default size is unlimited.

* maxRequestSize: The maximum size allowed for a multipart/form-data request, in bytes. The web container will throw an exception if the overall size of all uploaded files exceeds this threshold. The default size is unlimited.

## @MultipartConfig annotation example
The following example illustrates how to configure a servlet to handle file upload using @MultipartConfig annotation:

```java
import java.io.IOException;
 
import javax.servlet.annotation.MultipartConfig;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
 
@WebServlet("/upload")
@MultipartConfig(
        fileSizeThreshold   = 1024 * 1024 * 1,  // 1 MB
        maxFileSize         = 1024 * 1024 * 10, // 10 MB
        maxRequestSize      = 1024 * 1024 * 15, // 15 MB
        location            = "c:/servlet/upload"
)
public class FileUploadServlet extends HttpServlet {
 
    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws IOException {
        // handles file upload...
    }
}
```
Instead of using the @MultipartConfig annotation to hard-code these attributes in your file upload servlet, you could add the following as a child element of the servlet configuration element in the web.xml file.
```xml
<multipart-config>
    <location>/tmp</location>
    <max-file-size>20848820</max-file-size>
    <max-request-size>418018841</max-request-size>
    <file-size-threshold>1048576</file-size-threshold>
</multipart-config>
```
## Reference
* https://javaee.github.io/javaee-spec/javadocs/javax/servlet/annotation/MultipartConfig.html