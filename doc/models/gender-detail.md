
# Gender Detail

*This model accepts additional fields of type Object.*

## Structure

`GenderDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required, Read-only | - | int getId() | setId(int id) |
| `Name` | `String` | Required | **Constraints**: *Maximum Length*: `200` | String getName() | setName(String name) |
| `PokemonSpeciesDetails` | [`List<PokemonSpeciesDetail2>`](../../doc/models/pokemon-species-detail-2.md) | Required, Read-only | - | List<PokemonSpeciesDetail2> getPokemonSpeciesDetails() | setPokemonSpeciesDetails(List<PokemonSpeciesDetail2> pokemonSpeciesDetails) |
| `RequiredForEvolution` | [`List<RequiredForEvolution>`](../../doc/models/required-for-evolution.md) | Required, Read-only | - | List<RequiredForEvolution> getRequiredForEvolution() | setRequiredForEvolution(List<RequiredForEvolution> requiredForEvolution) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenderDetail;
import co.pokeapi.models.PokemonSpecies;
import co.pokeapi.models.PokemonSpeciesDetail2;
import co.pokeapi.models.RequiredForEvolution;
import java.io.IOException;
import java.util.Arrays;

GenderDetail genderDetail = new GenderDetail.Builder(
    214,
    "name8",
    Arrays.asList(
        new PokemonSpeciesDetail2.Builder(
            1,
            new PokemonSpecies.Builder(
                "bulbasaur",
                "https://pokeapi.co/api/v2/pokemon-species/1/"
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new RequiredForEvolution.Builder(
            "wormadam",
            "https://pokeapi.co/api/v2/pokemon-species/413/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

