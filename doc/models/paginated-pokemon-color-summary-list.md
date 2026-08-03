
# Paginated Pokemon Color Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedPokemonColorSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<PokemonColorSummary>`](../../doc/models/pokemon-color-summary.md) | Required | - | List<PokemonColorSummary> getResults() | setResults(List<PokemonColorSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.PaginatedPokemonColorSummaryList;
import co.pokeapi.models.PokemonColorSummary;
import java.io.IOException;
import java.util.Arrays;

PaginatedPokemonColorSummaryList paginatedPokemonColorSummaryList = new PaginatedPokemonColorSummaryList.Builder(
    123,
    Arrays.asList(
        new PokemonColorSummary.Builder(
            "name6",
            "url0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.next("http://api.example.org/accounts/?offset=400&limit=100")
.previous("http://api.example.org/accounts/?offset=200&limit=100")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

