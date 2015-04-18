## Binaries

Prebuilt binaries won't be available until Zener hits `v1.0.0`, but Git tags are pushed for each version. You can grab the source code (and binaries when they're available) from the [Releases](https://github.com/SynapLink/Zener/releases) page. There is also a [NuGet package](https://www.nuget.org/packages/Zener) available for download.

## Hello, World!

The utilities Zener provides are all brought together in the `ZenerCore` class. `ZenerCore` abstracts over Zener's HTTP server and routing, and should be great for most use-cases. To get started, here's a "Hello, World!" example.

```c#
using McSherry.Zener;

using Console = System.Console;
using IPAddress = System.Net.IPAddress;

namespace HelloWorld
{
    class Program
    {
        static void Main()
        {
            ZenerContext ctx = new ZenerContext(
                defaultAddress: IPAddress.Loopback,
                defaultPort:    8080
            );
            ZenerCore zc = new ZenerCore(ctx);

            zc.DefaultHost.Routes.AddHandler(
                "/",
                (rq, rs, pr) => rs.Write("Hello, World!")
            );
        }
    }
}
```

The class `ZenerCore` takes a `ZenerContext` as an argument for its constructor. The context class contains all the information `ZenerCore` needs to get started. In this case, we've specified a default IP address and a default port. These are used to set up a default virtual host, which we then add a route to.

Once you've started your application with the above code, you should be able to head to [`127.0.0.1:8080`](http://127.0.0.1:8080) to see the message.

## Further Reading

- [[Routing]] &ndash; Details on Zener's routing system and route formats
- [[Virtual Hosting]] &ndash; The low-down on virtual hosting with Zener
- [[Handlers]] &ndash; Everything you need to know about handling requests