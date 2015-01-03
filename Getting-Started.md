## Binaries

Prebuilt binaries won't be available until Zener hits `v1.0.0`, but Git tags are pushed for each version. You can grab the source code (and binaries when they're available) from the [Releases](https://github.com/SynapLink/Zener/releases) page. In future, NuGet packages will also be available.

## Hello, World!

The utilities Zener provides are all brought together in the `ZenerCore` class. `ZenerCore` abstracts over Zener's HTTP server and routing, and should be great for most use-cases. To get started, here's a "Hello, World!" example.

```c#
using System;
using SynapLink.Zener;
using IPAddress = System.Net.IPAddress;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            ZenerCoreContext ctx = new ZenerCoreContext(
                address: IPAddress.Loopback,
                port:    8080
            );
            ZenerCore zc = new ZenerCore(ctx);

            zc.Routes.AddHandler(
                "/",
                (rq, rs, pr) => rs.Write("Hello, World!")
            );

            Console.Read();
        }
    }
}
```

The class `ZenerCore` takes a `ZenerCoreContext` as an argument for its constructor. The context class contains all the information `ZenerCore` needs to get started, such as the IP address and port to bind to. In this case, we set the IP address to the IPv4 loopback, and the port to `8080`.

Once you've started your application with the above code, you should be able to head to [`127.0.0.1:8080`](http://127.0.0.1:8080) to see the message.

## Further Reading

- [[Routing]] &ndash; Details on Zener's routing system and route formats
- [[Handlers]] &ndash; Everything you need to know about handling requests