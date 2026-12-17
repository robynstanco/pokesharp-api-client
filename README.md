# pokésharp-api-client
A C#/.NET 10 Api Client for [PokéApi](https://pokeapi.co/) generated with [OpenApi Generator](https://openapi-generator.tech/#try). <br>

PokéSharp is intended for C# Developers who want to interact with [PokéApi](https://pokeapi.co/) in their C# Application (ie: Console App, Web Api).

[![NuGet](https://img.shields.io/nuget/v/PokeSharp)](https://www.nuget.org/packages/PokeSharp/)
[![Build and Publish](https://img.shields.io/github/actions/workflow/status/robynstanco/pokesharp-api-client/nuget-publish.yaml)](https://github.com/robynstanco/pokesharp-api-client/actions/workflows/nuget-publish.yaml)


# Prerequisites
Install the following dependencies on your machine if you haven't already:
1. [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (includes runtimes and cli).
2. [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) (Community is fine). 

# Usage
There are two ways to use the PokéSharp client:
1. The latest released [Nuget Package](https://www.nuget.org/packages/PokeSharp/) (recommended).
2. Cloning this repository locally (for modifying client).

## Using the Nuget Package
If you would like to use the PokéSharp Api Client as is, this is your simplest option.

1. Install the package to your C# Application via .NET CLI or PMC: <br>
    a. .NET CLI: `dotnet add package PokeSharp --version 1.1.1`<br>
    b. PMC: `NuGet\Install-Package PokeSharp -Version 1.1.1`
2. Configure the client while building your application:
    ```csharp
    builder.ConfigureApi(options =>
    {
        options.AddApiHttpClients(client =>
        {
            client.BaseAddress = new Uri(ClientUtils.BASE_ADDRESS);
        }, clientBuilder =>
        {
            clientBuilder
                .AddTimeoutPolicy(TimeSpan.FromSeconds(5))
                .AddCircuitBreakerPolicy(10, TimeSpan.FromSeconds(30));
        });
    });
    ```
3. You are ready to use the PokéSharp Api Client! See below for dependency injection examples.
    
### Client Examples

todo

### Pagination Examples

todo

## Cloning and Modifying the Client

todo

## Remember to Cache
OpenApi Generator does not add caching by default, as it is a simple wrapper client for the Api. <br>

It is important for developers consuming this client in their application to remember to implement caching. <br>

Caching resources is part of [PokéApi's Free Use Policy](https://pokeapi.co/v2#rules) and must be adhered to.