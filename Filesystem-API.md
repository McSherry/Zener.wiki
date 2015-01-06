The filesystem API is one of the APIs provided by the `ZenerCore` class. It allows client-side code (such as JavaScript) to access the filesystem of the system that Zener is running on.

1. [Using the API](#using-the-api)
    1. [The `:fs` Route](#the-fs-route)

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