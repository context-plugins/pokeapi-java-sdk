
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |

The API client can be initialized as follows:

```java
import co.pokeapi.PokApiClient;
import co.pokeapi.exceptions.ApiException;
import co.pokeapi.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        PokApiClient client = new PokApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .build();

    }
}
```

## PokéAPIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getPokemonApi()` | Provides access to Pokemon controller. | `PokemonApi` |
| `getEvolutionApi()` | Provides access to Evolution controller. | `EvolutionApi` |
| `getBerriesApi()` | Provides access to Berries controller. | `BerriesApi` |
| `getItemsApi()` | Provides access to Items controller. | `ItemsApi` |
| `getMachinesApi()` | Provides access to Machines controller. | `MachinesApi` |
| `getLocationApi()` | Provides access to Location controller. | `LocationApi` |
| `getMovesApi()` | Provides access to Moves controller. | `MovesApi` |
| `getEncountersApi()` | Provides access to Encounters controller. | `EncountersApi` |
| `getGamesApi()` | Provides access to Games controller. | `GamesApi` |
| `getUtilityApi()` | Provides access to Utility controller. | `UtilityApi` |
| `getContestsApi()` | Provides access to Contests controller. | `ContestsApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

