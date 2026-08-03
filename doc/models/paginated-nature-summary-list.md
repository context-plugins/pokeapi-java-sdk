
# Paginated Nature Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedNatureSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<NatureSummary>`](../../doc/models/nature-summary.md) | Required | - | List<NatureSummary> getResults() | setResults(List<NatureSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.NatureSummary;
import co.pokeapi.models.PaginatedNatureSummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedNatureSummaryList paginatedNatureSummaryList = new PaginatedNatureSummaryList.Builder(
    123,
    Arrays.asList(
        new NatureSummary.Builder(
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

