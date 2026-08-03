
# Held by Pokemon

*This model accepts additional fields of type Object.*

## Structure

`HeldByPokemon`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - | Pokemon1 getPokemon() | setPokemon(Pokemon1 pokemon) |
| `VersionDetails` | [`List<VersionDetail3>`](../../doc/models/version-detail-3.md) | Required | - | List<VersionDetail3> getVersionDetails() | setVersionDetails(List<VersionDetail3> versionDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.HeldByPokemon;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail3;
import java.io.IOException;
import java.util.Arrays;

HeldByPokemon heldByPokemon = new HeldByPokemon.Builder(
    new Pokemon1.Builder(
        "gloom",
        "https://pokeapi.co/api/v2/pokemon/44/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionDetail3.Builder(
            5,
            new Version.Builder(
                "ruby",
                "https://pokeapi.co/api/v2/version/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

