The error handling API is provided by `ZenerCore` and allows user-defined error handlers for HTTP errors. This, for example, allows the displaying of a customised `404 Not Found` page.

1. [Using the API](#using-the-api)
    1. [Adding Error Handlers](#adding-error-handlers)
    2. [Invoking Error Handlers](#invoking-error-handlers)

## Using the API

Unlike other `ZenerCore` APIs, this API does not require activation. It is enabled by default and cannot be disabled. The API itself does not define any routes.

### Adding Error Handlers

The error handling API uses the routes added to `ZenerCore` to retrieve its handlers. Error-handling routes must use a format string comprising a colon followed by the HTTP status code to be handled. For example, to handle `405 Method Not Allowed`, a route with the format string `:405` would be added.

These error handlers have to be written slightly differently to normal route handlers. They use the same delegate (shown below), but do not have access to all of the information a normal handler would have.

```c#
delegate void RouteHandler(HttpRequest, HttpResponse, dynamic)
```

The `HttpRequest` passed to error handlers is `null`. This is because there is no guarantee on how much request information is available. In the worst case scenario, only data from the request line would be available. The `HttpResponse` can be used as normal.

The `dynamic` parameter passed to error handlers is always an `ExpandoObject`. It contains a single value, named `Exception`, which has the type `HttpException` and contains the exception that caused the error handler to be executed.

An example error handler, taken from `HttpServer.cs`, is shown below. This is the error handler used when no user-defined handler exists.

```c#
internal static void DefaultErrorHandler(
    HttpRequest req, HttpResponse res, dynamic param
    )
{
    var exception = (HttpException)param.Exception;

    res.BufferOutput = true;
    res.Headers.Add("Content-Type", "text/plain");

    res.Write(
        "{0} {1}\n\n",
        exception.StatusCode.GetCode(),
        exception.StatusCode.GetMessage()
        );

    res.WriteLine(exception);
}
```