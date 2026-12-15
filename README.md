# pokésharp-api-client
A C#/.NET 10 Api Client for [PokeApi](https://pokeapi.co/) generated with [OpenApi Generator](https://openapi-generator.tech/#try). <br>

PokéSharp is intended for C# Developers who want to interact with [PokeApi](https://pokeapi.co/) in their C# Application (ie: Console App, Web Api).

[![NuGet](https://img.shields.io/nuget/v/PokeSharp)](https://www.nuget.org/packages/PokeSharp/)

# Usage
There are two ways to use the PokéSharp client:
1. The latest released [Nuget Package](https://www.nuget.org/packages/PokeSharp/) (recommended).
2. Cloning the repository locally (for modifying client).

## Using the Nuget Package
If you would like to use the PokéSharp Api Client as is, this is your simplest option.

1. Install the package to your application via .NET CLI <br>
`dotnet add package PokeSharp --version 1.1.1`
2. todo setup client

### Client Examples

todo

### Pagination Examples

todo

## Cloning and Modifying the Client

todo

## Remember to Cache
OpenApi Generator does not add caching by default, as it is a simple wrapper client for the Api. <br>

It is important for developers consuming this client in their application to remember to implement caching. <br>

Caching resources is part of [PokeApi's Free Use Policy](https://pokeapi.co/v2#rules) and must be adhered to.