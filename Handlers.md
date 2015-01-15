1. [What is a Route Handler?](#what-is-a-route-handler)
2. [Writing Route Handlers](#writing-route-handlers)
    1. [Working with `HttpRequest`](#working-with-httprequest)

## What is a Route Handler?

Route handlers, or just handlers, are the methods returned by the `Router` class and called by `ZenerCore`. They are provided with information about the HTTP request, and are expected to produce a response. Handlers must fit the signature of the `RouteHandler` delegate, shown below.

```c#
delegate void RouteHandler(HttpRequest, HttpResponse, dynamic)
```

The `HttpRequest` class provides the information sent with the client's request, such as the request method and any request variables. The `HttpResponse` class is used to send a response to the client. The `dynamic` parameter contains any [[variables|Routing#variables]] defined in the format string.

## Writing Route Handlers

At their most basic, route handlers are extremely simple. The most basic handler would only require working with the `HttpResponse` class passed to it.  This section will provide details which will make easier the writing of route handlers.

### Working with `HttpRequest`

As mentioned, the class `HttpRequest` provides details of the client's request to the server. It will also parse the request URL's query string (`GET` variables), variables sent in the request's body (`POST` variables), and the cookies the client has sent. Provided below is an outline of the class.

```c#
class HttpRequest
{
    // The HTTP method (e.g. GET, POST, PUT)
    string Method;
    // The path requested (e.g. /users/jane)
    string Path;
    // The HTTP protocol version (e.g. HTTP/1.1)
    string HttpVersion;
    // The headers sent with the request.
    // Implements ICollection<BasicHttpHeader>
    HttpHeaderCollection Headers;
    // The POST variables
    dynamic POST;
    // The GET variables
    dynamic GET;
    // The cookies sent with the request
    dynamic Cookies;
    // The raw bytes of the request body
    byte[] Raw;
}
```