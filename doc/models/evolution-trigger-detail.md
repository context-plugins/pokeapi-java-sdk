
# Evolution Trigger Detail

*This model accepts additional fields of type Object.*

## Structure

`EvolutionTriggerDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `Names` | [`List<EvolutionTriggerName>`](../../doc/models/evolution-trigger-name.md) | Required, Read-only | - | List<EvolutionTriggerName> getNames() | setNames(List<EvolutionTriggerName> names) |
| `PokemonSpecies` | [`List<PokemonSpecy1>`](../../doc/models/pokemon-specy-1.md) | Required, Read-only | - | List<PokemonSpecy1> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpecy1> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.EvolutionTriggerDetail;
import co.pokeapi.models.EvolutionTriggerName;
import co.pokeapi.models.LanguageSummary;
import co.pokeapi.models.PokemonSpecy1;
import java.io.IOException;
import java.util.Arrays;

EvolutionTriggerDetail evolutionTriggerDetail = new EvolutionTriggerDetail.Builder(
    232,
    "name4",
    Arrays.asList(
        new EvolutionTriggerName.Builder(
            "name0",
            new LanguageSummary.Builder(
                "name2",
                "url6"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonSpecy1.Builder(
            "ivysaur",
            "https://pokeapi.co/api/v2/pokemon-species/2/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

