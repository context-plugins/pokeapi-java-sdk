
# Pokemon Encounter

*This model accepts additional fields of type Object.*

## Structure

`PokemonEncounter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - | Pokemon1 getPokemon() | setPokemon(Pokemon1 pokemon) |
| `VersionDetails` | [`List<VersionDetail2>`](../../doc/models/version-detail-2.md) | Required | - | List<VersionDetail2> getVersionDetails() | setVersionDetails(List<VersionDetail2> versionDetails) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.ConditionValues;
import co.pokeapi.models.EncounterDetails;
import co.pokeapi.models.Method;
import co.pokeapi.models.Pokemon1;
import co.pokeapi.models.PokemonEncounter;
import co.pokeapi.models.Version;
import co.pokeapi.models.VersionDetail2;
import java.io.IOException;
import java.util.Arrays;

PokemonEncounter pokemonEncounter = new PokemonEncounter.Builder(
    new Pokemon1.Builder(
        "gloom",
        "https://pokeapi.co/api/v2/pokemon/44/"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new VersionDetail2.Builder(
            new Version.Builder(
                "ruby",
                "https://pokeapi.co/api/v2/version/7/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            60,
            new EncounterDetails.Builder(
                20,
                30,
                60,
                new Method.Builder(
                    "surf",
                    "https://pokeapi.co/api/v2/encounter-method/5/"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .conditionValues(new ConditionValues.Builder(
                    "name0",
                    "url4"
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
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

