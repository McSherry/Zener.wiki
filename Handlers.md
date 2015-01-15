1. [What is a Route Handler?](#what-is-a-route-handler)

## What is a Route Handler?

Route handlers, or just handlers, are the methods returned by the `Router` class and called by `ZenerCore`. They are provided with information about the HTTP request, and are expected to produce a response. Handlers must fit the signature of the `RouteHandler` delegate, shown below.

```c#
delegate void RouteHandler(HttpRequest, HttpResponse, dynamic)
```

The `HttpRequest` class provides the information sent with the client's request, such as the request method and any request variables. The `HttpResponse` class is used to send a response to the client. The `dynamic` parameter contains any [[variables|Routing#variables]] defined in the format string.