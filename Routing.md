1. [What is a Route?](#what-is-a-route)
2. [Format Strings](#format-strings)
    1. [Variables](#variables)
    2. [Unbounded Variables](#unbounded-variables)
3. [Names](#names)
4. [Method Constraints](#method-constraints)
5. [Handlers](#handlers)

## What is a Route?

Routes are fairly simple. They comprise a format string, a name, an optional method constraint, and a handler. In the `ZenerCore` class, the format string is compared to the path of an HTTP request and the request method is checked against the method constraint. If the path is a match and the method is acceptable, the handler is called. Currently, routes are the only way to respond to an HTTP request.

## Format Strings

A format string defines the format that a path must be in to be considered a match. The path is taken from the HTTP request's request line. For example, in an HTTP request to `127.0.0.1/foo/baz`, the path would be `/foo/baz`. In its most basic form, a format string would be exactly the same as the path. For ease of use, the following formats are considered equal.

```
/foo/baz/
/foo/baz
foo/baz/
foo/baz
```

Additionally, format strings are case-insensitive. This means that a format string such as `/foo/baz/` (and all equivalents) would match the path `/FOO/bAz/` or similar.

**Note:** When using `ZenerCore`, user-defined format strings must not start with the colon (`:`) character. Format strings starting with a colon character are reserved for internal use.

### Variables

As well as the basic format string shown above, format strings can contain variables. These variables are passed to the [[route handler|Handlers]] when that handler is called. Variables are defined in format strings using square brackets (`[]`). The name of the variable is placed between these square brackets. This name is used to identify the variable when it is passed to the handler. An example is given below.

```
/users/[username]/profile
```

This format string would then match any path with one or more characters in place of `[username]`. The paths `/users/jane/profile` and `/users/0/profile`, for example, would be considered matches. With these examples, the variable `username` would have the values `jane` and `0`. The value in place of `[username]` can contain any valid URI characters, excluding forward slashes.

Additionally, variables that do not immediately follow a forward slash (such as `/foo[baz]`), or variables which are not immediately followed by a forward slash or the end of the path (such as `/[foo]baz`) are not supported. While they may work, this functionality is not guaranteed to persist.

### Unbounded Variables

While the variables described above are useful, the restriction on what the values can contain can prevent certain uses. To get around this, Zener supports a second type of variable. This type is termed "unbounded." 

Declaring an unbounded variable is much the same as declaring a normal variable. The only difference is that a single asterisk (`*`) must prefix the variable's name. An example is given below.

```
/users/[*username]
```

This format would then match paths such as `/users/jane/doe`, with the variable `username` having the value `jane/doe`. As unbounded variables can contain any character, there is no character that can indicate the end of a value. Thus, unbounded variables may only appear at the end of a format string. A format string such as `/a/[*b]/c` would never have any matches.

## Names

Route names don't currently have a use (although the `Router` class can look handlers up by name). Route names can be any string value. By default, they're set to the route's format string.

## Method Constraints

Method constraints allow you to specify which HTTP request methods are acceptable for the route. For example, if you were using the format string `/account/messages/[messageId]`, you could have a route constrained to `GET` to show the message content and another constrained to `DELETE` to delete the message.

Method constraints use an `IList<string>` to store all acceptable methods. The methods themselves are case-insensitive, meaning `GET == get == GeT`.

## Handlers

Route handlers are covered in their own article: [[Handlers]].