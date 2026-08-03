
# Pokemon Specy

*This model accepts additional fields of type Object.*

## Structure

`PokemonSpecy`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | Pokemon species name. | String getName() | setName(String name) |
| `Url` | `String` | Optional | The URL to get more information about the species | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokemonSpecy;
import java.io.IOException;

PokemonSpecy pokemonSpecy = new PokemonSpecy.Builder()
    .name("bulbasaur")
    .url("https://pokeapi.co/api/v2/pokemon-species/1/")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

