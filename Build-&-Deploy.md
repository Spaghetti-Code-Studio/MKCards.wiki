To build this application with VS Code, it necessary to have:

[.NET 8.0 SDK + ASP.NET Core Runtime 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
> current tested versions SDK 8.0.412 + ASP.NET Core Runtime 8.0.18

It is also heavily recommended to install:

[C# Dev Kit Extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)

[C# Base Extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)

### Through the terminal

To run the application navigate to `/MKcards/MKcards.Server` and run

`dotnet run --urls "http://127.0.0.1:0"` for http

`dotnet run --urls "https://127.0.0.1:0"` for https

or a specific port can be specified instead of letting the system pick a free one

`dotnet run --urls "http://localhost:12345"`

> note that when the selected port is in use, the build will fail <br>
> this will only start the server, the browser will not start automatically <br>
> https seem to consistently throw annoying self-signed certificates warnings

### Using VS Code UI (recommended)

Navigate to the file `/MKcards/MKcards.Server/Program.cs`

Click the "Run" icon in the upper right corner:

<img width="463" height="246" alt="image" src="https://github.com/user-attachments/assets/9b1682d2-3945-4a32-944a-acb4cf04f1a0" />

This will start the the server (and the default selected browser) automatically.

> It might seem like there is a large number of errors at startup, this can be resolved by loading the `_Imports.razor` file located at: <br>
`/MKCards/MKCards/MKCards.Client/_Imports.razor`.
