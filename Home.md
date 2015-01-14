![Zener Logo](https://raw.githubusercontent.com/wiki/SynapLink/Zener/images/zener_logo_704x288.png)

## What is Zener?

If your software uses an HTML renderer to present its GUI, and you're using frameworks such as the [Chromium Embedded Framework](https://code.google.com/p/chromiumembedded/) or [Awesomium](http://www.awesomium.com/), you don't want to have to deal with loading files and pushing them to the HTML renderer's view. Instead, you just want to get on with developing and making sure your software does what it's supposed to. This is where Zener comes in.

Zener is an embeddable HTTP server with supporting logic. It handles loading resources and provides a set of APIs that allows your front-end code (such as JavaScript or Dart) to communicate with your back-end logic. Zener can simplify development and means you can use the same client&harr;server mindset you would when writing web applications.

Zener is written in C# 5.0, and is compatible with the .NET Framework, version 4.0.