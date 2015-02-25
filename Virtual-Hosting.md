1. [What is a Virtual Host?](#what-is-a-virtual-host)
2. [Format Strings](#format-strings)
    1. [Variables](#variables)
3. [Examples](#examples)

## What is a Virtual Host?

In HTTP/1.1, clients send a `Host` header containing the domain name and port of the host they wish to request (for example, a client might send the header `Host: www.example.org:8080`). This allows a server with a single IP address to serve a large number of websites.

Zener's virtual hosts are implemented in the `McSherry.Zener.Core.VirtualHost` class, and comprise a [[format string|Routing#format-strings]], an `IPAddress` to bind to, a port to bind to, and a `Router` containing a set of routes.

## Format Strings

As with routes, virtual hosts use a format string. The format strings are roughly the same, so it is recommended to read the notes on [[route format strings|Routing#format-strings]]. As with route format strings and forward slashes, periods at the very start or the very end of a virtual host format string will be ignored. That is, the following formats are considered equivalent.

```
.example.com.
.example.com
example.com.
example.com
```

Format strings mustn't contain ports. A format string containing a port will never be matched with a request.

### Variables

The format strings for virtual hosts can have variables, and variables are declared in format strings in exactly the same manner  as they are in route format strings (for example, `[username].example.org`). However, unlike with route format strings, the variables in virtual host format strings may be unbounded variables.

In addition, the same rules for variable positioning apply, but with a period (`.`) in place of a forward slash (`/`). That is, a variable that does not immediately follow or immediately precede a period is not guaranteed to work.

**The variables in a virtual host format string are accessible via the `dynamic` parameter in a route handler.** Developers must take care to not duplicate parameter names, as `ZenerCore` will overwrite one of the variables with the other.

## Examples

Virtual hosts are added via the `HostRouter` class, which maintains a set of `VirtualHost` instances and also provides methods for finding virtual hosts based on a hostname and port. `ZenerCore` exposes its `HostRouter` via the property `Hosts`.

The most basic overload of `HostRouter.AddHost` only requires a single parameter: the hostname of the virtual host. A `Hello, World!` example using this overload is shown below.

```c#
ZenerContext ctx = new ZenerContext(
    defaultAddress: IPAddress.Any,
    defaultPort:    8080
    );
ZenerCore zc = new ZenerCore(ctx);

zc.Hosts.AddHost("127.0.0.1")
    .Routes.AddHandler(
        format:  "/",
        handler: (request, response, parameters) =>
        {
            response.Write("Hello, World! VHost for 127.0.0.1");
        });
zc.Hosts.AddHost("127.0.0.2")
    .Routes.AddHandler(
        format: "/",
        handler: (request, response, parameters) =>
        {
            response.Write("Hi, World! VHost for 127.0.0.2");
        });
```

Once your program is running using this code, you should be able to navigate to [`127.0.0.1:8080`](http://127.0.0.1:8080) and [`127.0.0.2:8080`](http://127.0.0.2:8080), and you should see the two different messages. This works because the IP address range `127.0.0.0/8` (`127.0.0.0`&ndash;`127.255.255.255`) is reserved for mapping back to the local host (operating systems may not map the full range), and because we used the `IPAddress.Any` address value.

There are various other overloads of `AddHost` that allow specifying a name for the virtual host, an IP address to bind to (instead of using the default), a port to bind to (instead of using the default), and a `Router` to use with that virtual host.