In this post, we will discuss the ServletContext interface with an example. The ServletContext interface enables servlets to obtain information about their environment. ServletContext defines a set of methods that a servlet uses to communicate with its servlet container, for example, to get the MIME type of a file, dispatch requests, or write to a log file. There is one context per "web application" per Java Virtual Machine.

If any information is shared to many servlet, it is better to provide it from the web.xml file using the <context-param> element.

## ServletContext Interface Methods
