
# Pokemon Dex Entry

*This model accepts additional fields of type Object.*

## Structure

`PokemonDexEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntryNumber` | `int` | Required | - | int getEntryNumber() | setEntryNumber(int entryNumber) |
| `Pokedex` | [`PokedexSummary`](../../doc/models/pokedex-summary.md) | Required | - | PokedexSummary getPokedex() | setPokedex(PokedexSummary pokedex) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PokedexSummary;
import co.pokeapi.models.PokemonDexEntry;
import java.io.IOException;

PokemonDexEntry pokemonDexEntry = new PokemonDexEntry.Builder(
    244,
    new PokedexSummary.Builder(
        "name0",
        "url4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

