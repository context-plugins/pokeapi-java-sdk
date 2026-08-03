
# Paginated Gender Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedGenderSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<GenderSummary>`](../../doc/models/gender-summary.md) | Required | - | List<GenderSummary> getResults() | setResults(List<GenderSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GenderSummary;
import co.pokeapi.models.PaginatedGenderSummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedGenderSummaryList paginatedGenderSummaryList = new PaginatedGenderSummaryList.Builder(
    123,
    Arrays.asList(
        new GenderSummary.Builder(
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

