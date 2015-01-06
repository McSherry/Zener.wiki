The filesystem API is one of the APIs provided by the `ZenerCore` class. It allows client-side code (such as JavaScript) to access the filesystem of the system that Zener is running on.

1. [Using the API](#using-the-api)
    1. [Overview](#overview)
    2. [The `GET` Method](#the-get-method)
    3. [The `HEAD` Method](#the-head-method)
    4. [The `POST` Method](#the-post-method)
    5. [The `DELETE` Method](#the-delete-method)
2. [Error Handling](#error-handling)

## Using the API

Depending on the application you're using Zener in, you may not want to allow client-side code access to the filesystem. To ensure that this API isn't accidentally left enabled, it is disabled by default. To enable the API, the appropriate property in the `ZenerContext` class you'll be passing to `ZenerCore` needs to be set.

```c#
var ctx = new ZenerContext()
{
    EnableFileSystemApi = true
};
```

Alternatively, you can use named parameters in the constructor to enable it, as is shown below.

```c#
var ctx = new ZenerContext(
    address: ...,
    port:    ...,

    useFilesystem: true
);
```

When this is enabled, the appropriate routes (starting with `:fs`) are added to the `ZenerCore`'s router. The main route has the format `:fs/[*path]`.

### Overview

The API uses HTTP methods to specify intent. The method in use, along with the item at the given path, determine the action that will be taken. A quick reference of actions is given below.

| HTTP Method  |     File Action     |    Directory Action         |
|--------------|---------------------|-----------------------------|
|   `GET`      | Read file contents. | Retrieve directory listing. |
|   `HEAD`     | Check file exists.  | Check directory exists.     |
|   `POST`     | Create file.        | &mdash;                     |
|   `DELETE`   | Delete file.        | Delete directory.           |

Excluding `HEAD`, all API endpoints return a JSON response. Minimally, this response contains a `status` name-value pair containing the HTTP status of the response.

The API accepts, as the value of its `path` variable, both absolute and relative file paths. File paths may contain forward- or backwards-slashes, and any URL encoding (e.g. `%5C` in the URL will be treated as `\`) will be decoded.

### The `GET` Method

The `GET` method is used to read file contents or retrieve a directory listing. Which action is taken is determined automatically.

When reading a file, its contents are treated as ASCII text, and are URL-encoded before being returned via the API. For example, `GET`ting a file with the contents `Hello, World!` would return the following response on success.

```json
{
    "file": "Hello%2C+World%21",
    "status": 200
}
```

Instead of file contents, `GET`ting a directory will return two arrays of paths: one listing all files in the directory, and one listing all other directories in the specified directory. These paths are given in full (i.e. `C:\Foo\Baz.txt` instead of `Baz.txt`), and are URL-encoded. An example successful response is provided below.

```json
{
    "files": [ "H%3A%5CFoo%5Cfile.txt", "H%3A%5CFoo%5Cfile2.txt" ],
    "directories": [ "H%3A%5CFoo%5CBaz" ],
    "status": 200
}
```

This response would be given for a request to `:fs/H:\Foo`, a directory containing the files `file.txt` and `file2.txt`, and a subdirectory `Baz`.

**Note:** To access the application's current directory, you would send a `GET` request to `:fs` with no further path (e.g. `127.0.0.1/:fs` would provide the directory listing for the current directory).

### The `HEAD` Method

The `HEAD` method is used when you need to check whether a file or directory exists. It doesn't return a response body due to the HTTP specification's requirement for responses to `HEAD` requests, but will return an HTTP `200` status code on success.

The path provided in the URL should be the path of the file you want to check.

### The `POST` Method

If you need to create a file, or write to an existing file, the `POST` method should be used. The path used in the URL should be the path of the file you want to create or write to. As with most other methods, the `POST` method will return a JSON response containing `status` and `message` variables. The `status` variable contains the HTTP response status.

```json
{
    "message": "File created.",
    "status":  200
}
```

To specify the data to be written to the file, a `POST` variable with the name `fileContent` should be included with the request. This variable can be passed with the `application/x-www-form-urlencoded` or `multipart/form-data` media types, although the latter is recommended for larger files.

### The `DELETE` Method

The `DELETE` method allows the deletion of files and directories. The provided path must be the file or directory to be deleted. Upon successful deletion, this API will return a JSON response with `status` and `message` variables.

```json
{
    "message": "File deleted.",
    "status":  200
}
```

## Error Handling

The filesystem API indicates that an error occured through HTTP response status codes. This status code (with all methods excluding `HEAD`) is also present in the JSON response body, in the form of a name-value pair with the name `status`.

A reference of HTTP status codes and their meanings is given below.

|    HTTP Status Code    |    Error / Meaning    |
|------------------------|-----------------------|
|    `400`               | The provided path was invalid. |
|    `401`               | You don't have permission to access this file/directory. |
|    `404`               | The file/directory was not found. |
|    `405`               | The specified request method was not supported. |
|    `414`               | The provided path was too long for the filesystem. |
|    `500`               | An unspecified I/O error occurred. Try again. |

Unless otherwise specified, all API methods will return `200` on success.