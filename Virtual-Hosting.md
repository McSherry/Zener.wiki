1. [What is a Virtual Host?](#what-is-a-virtual-host)
2. [Format Strings](#format-strings)
    1. [Variables](#variables)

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