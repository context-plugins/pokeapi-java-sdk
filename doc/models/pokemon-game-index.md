
# Pokemon Game Index

*This model accepts additional fields of type Object.*

## Structure

`PokemonGameIndex`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GameIndex` | `int` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` | int getGameIndex() | setGameIndex(int gameIndex) |
| `Version` | [`VersionSummary`](../../doc/models/version-summary.md) | Required | - | VersionSummary getVersion() | setVersion(VersionSummary version) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonGameIndex;
import co.pokeapi.models.VersionSummary;
import java.io.IOException;

PokemonGameIndex pokemonGameIndex = new PokemonGameIndex.Builder(
    82,
    new VersionSummary.Builder(
        "name4",
        "url8"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

