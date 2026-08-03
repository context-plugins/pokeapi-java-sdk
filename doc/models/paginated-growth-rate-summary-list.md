
# Paginated Growth Rate Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedGrowthRateSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<GrowthRateSummary>`](../../doc/models/growth-rate-summary.md) | Required | - | List<GrowthRateSummary> getResults() | setResults(List<GrowthRateSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.GrowthRateSummary;
import co.pokeapi.models.PaginatedGrowthRateSummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedGrowthRateSummaryList paginatedGrowthRateSummaryList = new PaginatedGrowthRateSummaryList.Builder(
    123,
    Arrays.asList(
        new GrowthRateSummary.Builder(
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

