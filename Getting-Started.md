## Binaries

Prebuilt binaries won't be available until Zener hits `v1.0.0`, but Git tags are pushed for each version. You can grab the source code (and binaries when they're available) from the [Releases](https://github.com/SynapLink/Zener/releases) page. In future, NuGet packages will also be available.

## Hello, World!

The utilities Zener provides are all brought together in the `ZenerCore` class. `ZenerCore` abstracts over Zener's HTTP server and routing, and should be great for most use-cases. To get started, here's a "Hello, World!" example.

```c#
using System;
using SynapLink.Zener;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            ZenerCore zc = new ZenerCore(80);

            zc.Routes.AddHandler(
                "/",
                (rq, rs, pr) => rs.Write("Hello, World!")
            );

            Console.Read();
        }
    }
}
```

In this example, we used the constructor with the signature `ZenerCore(ushort)`. This constructor takes the TCP port to bind to (in this case, we're using port 80 as that's the HTTP port), and binds to that port on the IPv4 loopback address (`127.0.0.1`, or `localhost`).

Once you've started your application with the above code, you should be able to head to [`127.0.0.1`](http://127.0.0.1) to see the message.

## Further Reading

- [[Routing]] &ndash; Details on Zener's routing system and route formats
- [[Handlers]] &ndash; Everything you need to know about handling requests