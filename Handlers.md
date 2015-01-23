1. [What is a Route Handler?](#what-is-a-route-handler)
2. [Writing Route Handlers](#writing-route-handlers)
    1. [`HttpRequest` Overview](#httprequest-overview)
    2. [`HttpResponse` Overview](#httpresponse-overview)

## What is a Route Handler?

Route handlers, or just handlers, are the methods returned by the `Router` class and called by `ZenerCore`. They are provided with information about the HTTP request, and are expected to produce a response. Handlers must fit the signature of the `RouteHandler` delegate, shown below.

```c#
delegate void RouteHandler(HttpRequest, HttpResponse, dynamic)
```

The `HttpRequest` class provides the information sent with the client's request, such as the request method and any request variables. The `HttpResponse` class is used to send a response to the client. The `dynamic` parameter contains any [[variables|Routing#variables]] defined in the format string.

## Writing Route Handlers

At their most basic, route handlers are extremely simple. The most basic handler would only require working with the `HttpResponse` class passed to it.  This section will provide details which will make easier the writing of route handlers.

### `HttpRequest` Overview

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
    // Implements ICollection<HttpHeader>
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

The `dynamic` properties of the class (`POST`, `GET`, and `Cookies`), when values are present in the request, have the type `System.Dynamic.ExpandoObject`. The names of the variables sent with the request are filtered to remove characters which cannot be used in C# identifiers (for example, `example-variable` &rarr; `examplevariable`). These variables can then be accessed like properties of the class (`string exVar = HttpRequest.POST.examplevariable;`).

If no values are sent with the request, the associated `dynamic` property will have the type `SynapLink.Zener.Empty`. This means that you can check for `POST`/`GET` variables and cookies in the manner shown below.

```c#
HttpRequest req;

if (req.POST is Empty)
{
    // Handle empty POST
}
else
{
    // Work with POST variables
}
```

`GET` variables in the query string and cookie values are interpreted as strings. `POST` variables, however, are only added to the `ExpandoObject` as strings if they use a `text/*` media type (`text/plain`, `text/html`, etc). If they do not use a `text/*` media type, they are added to the `ExpandoObject` as byte arrays.

`POST` variables are set when the request is sent with the `Content-Type` header set to `application/x-www-form-urlencoded` or `multipart/form-data`. Additionally, when using `multipart/form-data`, only parts with their `Content-Disposition` header set to `form-data` will be set.

### `HttpResponse` Overview

The `HttpResponse` class is used to create the response that will be sent to client. As well as writing directly to the response body, the class also enables the setting of the response status code, response headers, and cookies. The class's general structure is provided below.

```c#
class HttpResponse
{
    // The response line that will be sent with
    // the server's response.
    string ResponseLine;
    // An enum property which sets the status code
    // sent with the response.
    HttpStatus StatusCode;
    // The headers to send with the server's response.
    HttpHeaderCollection Headers;
    // The cookies to send with the server's response.
    HttpCookieCollection Cookies;
    // Whether output should be buffered and sent all
    // at once rather than in separate chunks.
    bool BufferOutput;
    // The encoding used when writing strings to the
    // response.
    Encoding Encoding;

    // Writes the provided parameter to the response body.
    void Write(object);
    void Write(string);
    void Write(IEnumerable<byte>);
    void Write(string, params object[]);
    // Writes the provided parameter to the response body,
    // followed by a new-line (CRLF).
    void WriteLine(object);
    void WriteLine(string);
    void WriteLine(string, params object[]);

    // Closes the response, flushing any buffers and
    // disposing of any disposable resources.
    void Close();
    // Calls HttpResponse#Close.
    void IDisposable.Dispose();
}
```

The class itself does not directly provide methods for adding headers and cookies. Instead, one must use the `Headers` and `Cookies` properties (which implement `ICollection<HttpHeader>` and `ICollection<HttpCookie>`, respectively) and their methods.

The `Write`/`WriteLine` methods which take a `params object[]` parameter are analogous to the `String.Format` method. The `string` parameter is a [.NET composite format string](http://msdn.microsoft.com/en-us/library/txafckwd\(v=vs.110\).aspx), and the contents of the `object[]` are inserted as appropriate.

**Note:** All changes to response headers/cookies/the response status must be made before any calls to `Write` or `WriteLine`. These methods, when called, will send the response headers if they have not already been sent.