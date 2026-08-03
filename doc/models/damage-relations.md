
# Damage Relations

*This model accepts additional fields of type Object.*

## Structure

`DamageRelations`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `NoDamageTo` | [`List<NoDamageTo>`](../../doc/models/no-damage-to.md) | Required | - | List<NoDamageTo> getNoDamageTo() | setNoDamageTo(List<NoDamageTo> noDamageTo) |
| `HalfDamageTo` | [`List<HalfDamageTo>`](../../doc/models/half-damage-to.md) | Required | - | List<HalfDamageTo> getHalfDamageTo() | setHalfDamageTo(List<HalfDamageTo> halfDamageTo) |
| `DoubleDamageTo` | [`List<DoubleDamageTo>`](../../doc/models/double-damage-to.md) | Required | - | List<DoubleDamageTo> getDoubleDamageTo() | setDoubleDamageTo(List<DoubleDamageTo> doubleDamageTo) |
| `NoDamageFrom` | [`List<NoDamageFrom>`](../../doc/models/no-damage-from.md) | Required | - | List<NoDamageFrom> getNoDamageFrom() | setNoDamageFrom(List<NoDamageFrom> noDamageFrom) |
| `HalfDamageFrom` | [`List<HalfDamageFrom>`](../../doc/models/half-damage-from.md) | Required | - | List<HalfDamageFrom> getHalfDamageFrom() | setHalfDamageFrom(List<HalfDamageFrom> halfDamageFrom) |
| `DoubleDamageFrom` | [`List<DoubleDamageFrom>`](../../doc/models/double-damage-from.md) | Required | - | List<DoubleDamageFrom> getDoubleDamageFrom() | setDoubleDamageFrom(List<DoubleDamageFrom> doubleDamageFrom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import co.pokeapi.ApiHelper;
import co.pokeapi.models.DamageRelations;
import co.pokeapi.models.DoubleDamageFrom;
import co.pokeapi.models.DoubleDamageTo;
import co.pokeapi.models.HalfDamageFrom;
import co.pokeapi.models.HalfDamageTo;
import co.pokeapi.models.NoDamageFrom;
import co.pokeapi.models.NoDamageTo;
import java.io.IOException;
import java.util.Arrays;

DamageRelations damageRelations = new DamageRelations.Builder(
    Arrays.asList(
        new NoDamageTo.Builder(
            "flying",
            "https://pokeapi.co/api/v2/type/3/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new HalfDamageTo.Builder(
            "bug",
            "https://pokeapi.co/api/v2/type/7/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new DoubleDamageTo.Builder(
            "poison",
            "https://pokeapi.co/api/v2/type/4/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new NoDamageFrom.Builder(
            "electric",
            "https://pokeapi.co/api/v2/type/13/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new HalfDamageFrom.Builder(
            "poison",
            "https://pokeapi.co/api/v2/type/4/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new DoubleDamageFrom.Builder(
            "water",
            "https://pokeapi.co/api/v2/type/11/"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

