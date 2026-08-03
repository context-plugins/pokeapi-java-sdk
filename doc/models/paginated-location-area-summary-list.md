
# Paginated Location Area Summary List

*This model accepts additional fields of type Object.*

## Structure

`PaginatedLocationAreaSummaryList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `Next` | `String` | Optional | - | String getNext() | setNext(String next) |
| `Previous` | `String` | Optional | - | String getPrevious() | setPrevious(String previous) |
| `Results` | [`List<LocationAreaSummary>`](../../doc/models/location-area-summary.md) | Required | - | List<LocationAreaSummary> getResults() | setResults(List<LocationAreaSummary> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.LocationAreaSummary;
import co.pokeapi.models.PaginatedLocationAreaSummaryList;
import java.io.IOException;
import java.util.Arrays;

PaginatedLocationAreaSummaryList paginatedLocationAreaSummaryList = new PaginatedLocationAreaSummaryList.Builder(
    123,
    Arrays.asList(
        new LocationAreaSummary.Builder(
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

