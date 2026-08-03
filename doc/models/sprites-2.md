
# Sprites 2

*This model accepts additional fields of type String.*

## Structure

`Sprites2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Default` | `String` | Optional | - | String getDefault() | setDefault(String mDefault) |
| `AdditionalProperties` | `Map<String, String>` | Optional | - | String getAdditionalProperty(String key) | additionalProperty(String key, String value) |

## Example

```java
import co.pokeapi.models.Sprites2;

Sprites2 sprites2 = new Sprites2.Builder()
    .mDefault("default8")
.additionalProperty("back_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/412.png")
.additionalProperty("back_female", "Sprites2_additionalProperties4")
.additionalProperty("back_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/412.png")
.additionalProperty("back_shiny_female", "Sprites2_additionalProperties6")
.additionalProperty("front_default", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/412.png")
.additionalProperty("front_female", "Sprites2_additionalProperties8")
.additionalProperty("front_shiny", "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/412.png")
.additionalProperty("front_shiny_female", "Sprites2_additionalProperties0")
    .build();
```

