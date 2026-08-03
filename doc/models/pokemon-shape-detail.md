
# Pokemon Shape Detail

*This model accepts additional fields of type Object.*

## Structure

`PokemonShapeDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `AwesomeNames` | [`List<AwesomeName>`](../../doc/models/awesome-name.md) | Required, Read-only | - | List<AwesomeName> getAwesomeNames() | setAwesomeNames(List<AwesomeName> awesomeNames) |
| `Names` | [`List<Name1>`](../../doc/models/name-1.md) | Required, Read-only | - | List<Name1> getNames() | setNames(List<Name1> names) |
| `PokemonSpecies` | [`List<PokemonSpeciesSummary>`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - | List<PokemonSpeciesSummary> getPokemonSpecies() | setPokemonSpecies(List<PokemonSpeciesSummary> pokemonSpecies) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.AwesomeName;
import co.pokeapi.models.Language;
import co.pokeapi.models.Name1;
import co.pokeapi.models.PokemonShapeDetail;
import co.pokeapi.models.PokemonSpeciesSummary;
import java.io.IOException;
import java.util.Arrays;

PokemonShapeDetail pokemonShapeDetail = new PokemonShapeDetail.Builder(
    128,
    "name0",
    Arrays.asList(
        new AwesomeName.Builder(
            "Pomaceous",
            new Language.Builder(
                "en",
                "https://pokeapi.co/api/v2/language/9/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new Name1.Builder(
            "https://pokeapi.co/api/v2/language/9/",
            "Ball"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new PokemonSpeciesSummary.Builder(
            "name4",
            "url8"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

