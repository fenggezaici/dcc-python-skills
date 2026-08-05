# webServer

# hou.webServer package

_Kind: unknown_



Functions and classes for running a web server inside a graphical or non-graphical Houdini session.

- Houdini’s embedded web server is a multi-threaded HTTP server written in C++
  that can call Python functions (or C++ extensions) to handle web requests.
- Its primary intended use is to build service-oriented APIs to access Houdini scene data.
- There is only one global embedded web server for each running instance of Houdini.
- You can specify path handlers using the [hou.webServer.urlHandler()](urlHandler.html "Decorator for functions that handle requests to Houdini’s web server.") decorator, or build an API using the [hou.webServer.apiFunction()](apiFunction.html "Decorator for functions that can be called through an API endpoint on Houdini’s web server, returning JSON or binary responses.") decorator.
- Then, you can start the embedded server using [hou.webServer.run()](run.html "Starts Houdini’s web server."):

  ```
  hou.webServer.run(8008, debug=True)
  ```

  Note

  If you call this function from a non-graphical session, it *will not return* (unless the server is interrupted or server code calls [hou.webServer.requestShutdown()](requestShutdown.html "Tells Houdini’s web server to shut down after serving all open requests.")).
- To try out the server from the command line:

  1. Put the following code in a `server.py` file:

     `server.py`

     ```
     import hou

     @hou.webServer.urlHandler("/")
     def my_handler(request):
         return hou.webServer.Response(
             "Hello from Houdini %s" % hou.applicationVersionString())

     if __name__ == "__main__":
         hou.webServer.run(8008, debug=True)
     ```
  2. In a shell with the Houdini environment set up, run `hython server.py`.
  3. Point a browser to `http://127.0.0.1:8008/` to see the output.
  4. Stop the server by pressing `⌃ Ctrl` + `C` (Linux and Mac) or `⌃ Ctrl` + `Break`/`⌃ Ctrl` + `ScrLk` on Windows.

## Subtopics 

## Classes 

- [hou.webServer.Request](Request.html "A request made to Houdini’s web server.")

  A request made to Houdini’s web server.
- [hou.webServer.Response](Response.html "A response made back from Houdini’s web server.")

  A response made back from Houdini’s web server.
- [hou.webServer.UploadedFile](UploadedFile.html "A file uploaded in a request made to Houdini’s web server.")

  A file uploaded in a request made to Houdini’s web server.

## Starting and Stopping 

- [hou.webServer.run()](run.html "Starts Houdini’s web server.")

  Starts Houdini’s web server.
- [hou.webServer.requestShutdown()](requestShutdown.html "Tells Houdini’s web server to shut down after serving all open requests.")

  Tells Houdini’s web server to shut down after serving all open requests.
- [hou.webServer.isInDebugMode()](isInDebugMode.html "Returns True if Houdini’s web server was started in debug mode debug=True in )")

  Returns True if Houdini’s web server was started in debug mode debug=True in )

## Handling Web Requests and Returning Responses 

- [hou.webServer.urlHandler()](urlHandler.html "Decorator for functions that handle requests to Houdini’s web server.")

  Decorator for functions that handle requests to Houdini’s web server.
- [hou.webServer.errorResponse()](errorResponse.html "Generates a Response object representing an HTTP error.")

  Generates a Response object representing an HTTP error.
- [hou.webServer.notFoundResponse()](notFoundResponse.html "Generates a Response object representing a 404 Not Found HTTP error.")

  Generates a Response object representing a 404 Not Found HTTP error.
- [hou.webServer.fileResponse()](fileResponse.html "Generates a Response object that sends the contents of a file.")

  Generates a Response object that sends the contents of a file.
- [hou.webServer.redirect()](redirect.html "Generates a Response object representing a 301 Moved or 302 Found HTTP response.")

  Generates a Response object representing a 301 Moved or 302 Found HTTP response.
- [hou.webServer.registerStaticFilesDirectory()](registerStaticFilesDirectory.html "Tells Houdini’s web server to check the given directory for files to automatically serve for URLs that match the given path prefix.")

  Tells Houdini’s web server to check the given directory for files to automatically serve for URLs that match the given path prefix.
- [hou.webServer.registerOpdefPath()](registerOpdefPath.html "Tells Houdini’s web server to use the specified prefix as a handler to serve opdef requests.")

  Tells Houdini’s web server to use the specified prefix as a handler to serve opdef requests.

## API Calls 

- [hou.webServer.apiFunction()](apiFunction.html "Decorator for functions that can be called through an API endpoint on Houdini’s web server, returning JSON or binary responses.")

  Decorator for functions that can be called through an API endpoint on Houdini’s web server, returning JSON or binary responses.
- [hou.webServer.APIError](APIError.html "Raise this exception in apiFunction handlers to indicate an error.")

  Raise this exception in apiFunction handlers to indicate an error.

---

# hou.webServerVerbosity

_Kind: unknown_



[hou](index.html)

# hou.webServerVerbosity module

Enumeration of Web Server verbosity level.

## Values 

`hou.webServerVerbosity.Low`

The server will log as little information as possible.

`hou.webServerVerbosity.Medium`

The server will log most information such as the thread count. The server will leave out information such as request and response data.

`hou.webServerVerbosity.High`

The server will log all possible information.

---
