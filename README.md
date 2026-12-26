# pokésharp-api-client

A C#/.NET 10 Api Client for [PokéApi](https://pokeapi.co/) generated with [OpenApi Generator](https://openapi-generator.tech/#try). <br>

PokéSharp is intended for C# Developers who want to interact with [PokéApi](https://pokeapi.co/) in their C# Application (ie: Console App, ASP.NET Core Web Api).

[![NuGet](https://img.shields.io/nuget/v/PokeSharp)](https://www.nuget.org/packages/PokeSharp/)
[![NuGet Downloads](https://img.shields.io/nuget/dt/PokeSharp)](https://www.nuget.org/stats/packages/PokeSharp?groupby=Version)
[![Build and Publish](https://img.shields.io/github/actions/workflow/status/robynstanco/pokesharp-api-client/nuget-publish.yaml)](https://github.com/robynstanco/pokesharp-api-client/actions/workflows/nuget-publish.yaml)
![GitHub Release Date](https://img.shields.io/github/release-date/robynstanco/pokesharp-api-client)
![GitHub top language](https://img.shields.io/github/languages/top/robynstanco/pokesharp-api-client)

# Prerequisites

Install the following dependencies on your machine:
1. [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (includes runtimes and cli).
2. [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) (Community is fine). 

# Usage

There are two ways to use the PokéSharp client:
1. The latest released [Nuget Package](https://www.nuget.org/packages/PokeSharp/) (recommended).
2. Cloning this repository locally (for modifying/re-generating the client).

## Using the Nuget Package

If you would like to use the PokéSharp Api Client as is, this is your simplest option.

1. Install the package to your C# Application via .NET CLI or PMC: <br>
    a. .NET CLI: `dotnet add package PokeSharp --version 1.2.0`<br>
    b. PMC: `NuGet\Install-Package PokeSharp -Version 1.2.0`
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

You are ready to use the PokéSharp Api Client! See below for dependency injection examples.
    
### Client Examples

By default, [OpenApi Generator](https://openapi-generator.tech/#try) groups endpoints into separate Api classes based on the specifications `tags`. <br>

For example, [PokéApi](https://pokeapi.co/) provides Berries, Pokémon, Locations, etc. The generated client has an interface for each you can inject into your application such as `IBerriesApi`, `IPokemonApi`, and `ILocationsApi`. This allows developers to only inject the groups they want to interact with. For an extensive list of all of the grouped endpoints see [here](https://pokeapi.co/v2/openapi).<br>

Below is an example using the `IPokemonApi` to get a Pokémon by Id (or friendly name) with `IMemoryCache` resource caching. <br>

```csharp
using Microsoft.Extensions.Caching.Memory;
using PokedexLite.Api.Services.Interfaces;
using PokeSharp.Api;
using PokeSharp.Model;

namespace PokedexLite.Api.Services.Implementations;

public class PokemonApiClientService(IPokemonApi pokemonApi, IMemoryCache cache) : IPokemonApiClientService
{
    private readonly IPokemonApi _pokemonApi = pokemonApi ?? throw new ArgumentNullException(nameof(pokemonApi));

    private readonly IMemoryCache _cache = cache ?? throw new ArgumentNullException(nameof(cache));

    public async Task<PokemonDetail?> GetPokemon(string id)
    {
        var cacheKey = $"pokemon:{id}";

        var pokemonApiResponse = await _cache.GetOrCreateAsync(cacheKey, async entry =>
        {
            entry.SetSlidingExpiration(TimeSpan.FromSeconds(30))
                .SetAbsoluteExpiration(TimeSpan.FromMinutes(5))
                .SetPriority(CacheItemPriority.High)
                .SetSize(2048);

            return await _pokemonApi.PokemonRetrieveOrDefaultAsync(id); // Calling the Api Client => PokeApi here!
        });

        var pokemonDetail = pokemonApiResponse?.Ok(); // Deserialize response!

        return pokemonDetail;
    }
}
```

### Pagination Examples

The [PokéApi](https://pokeapi.co/) also contains lots of helpful paginated endpoints. Below is an example of a paginated endpoint from the same Api.<br>

```csharp
using Microsoft.Extensions.Caching.Memory;
using PokedexLite.Api.Services.Interfaces;
using PokeSharp.Api;
using PokeSharp.Model;

namespace PokedexLite.Api.Services.Implementations;

public class PokemonApiClientService(IPokemonApi pokemonApi, IMemoryCache cache) : IPokemonApiClientService
{
    private readonly IPokemonApi _pokemonApi = pokemonApi ?? throw new ArgumentNullException(nameof(pokemonApi));

    private readonly IMemoryCache _cache = cache?? throw new ArgumentNullException(nameof(cache));

    public async Task<PaginatedPokemonSummaryList?> GetPokemon(int limit, int offset)
    {
        var cacheKey = $"pokemon:list:{limit}:{offset}";

        var pokemonListApiResponse = await _cache.GetOrCreateAsync(cacheKey, async entry =>
        {
            entry.SetSlidingExpiration(TimeSpan.FromSeconds(30))
             .SetAbsoluteExpiration(TimeSpan.FromMinutes(5))
             .SetPriority(CacheItemPriority.High)
             .SetSize(2048);

            return await _pokemonApi.PokemonListOrDefaultAsync(limit, offset); // Calling the Api Client => PokeApi here!
        });

        var paginatedPokemonSummaryList = pokemonListApiResponse?.Ok(); // Deserialize response!

        return paginatedPokemonSummaryList;
    }
}
```

## Cloning and Modifying the Client

If you would like to modify the client, follow these steps on your local machine:

1. Clone this repository to your desired workspace: <br>
`git clone https://github.com/robynstanco/pokesharp-api-client`
2. Install latest Java (JDK & JRE) which is needed for [OpenApi Generator](https://openapi-generator.tech/#try) CLI.
3. Install [OpenApi Generator](https://openapi-generator.tech/#try) CLI with npm: <br>
`npm install @openapitools/openapi-generator-cli -g`
4. Re-generate the client using the [OpenApi Generator](https://openapi-generator.tech/#try) CLI: <br>
`npx @openapitools/openapi-generator-cli generate -i ./openapi.yml -g csharp -o ./ --skip-validate-spec --global-property apiDocs=false,modelDocs=false,apiTests=false,modelTests=false --additional-properties=library=generichost,nullableReferenceTypes=true,packageName=PokeSharp,packageVersion=1.2.0,targetFramework=net10.0` <br>
<strong>Note:</strong> these are all the command line properties used by the author of this repository. If you'd like to change how the client behaves, try modifying the [OpenApi Generator C# command properties](https://openapi-generator.tech/docs/generators/csharp/). 
5. Use the newly generated client in your C# application!

## Remember to Cache

OpenApi Generator does not add caching by default, as it is a simple wrapper client for the Api. <br>

It is important for developers consuming this client in their application to remember to [implement caching](https://learn.microsoft.com/en-us/dotnet/core/extensions/caching). <br>

Caching resources is part of [PokéApi's Free Use Policy](https://pokeapi.co/v2#rules) and must be adhered to.