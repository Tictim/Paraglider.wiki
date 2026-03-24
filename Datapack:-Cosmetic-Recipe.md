Cosmetic recipes are recipes that do not consume the ingredients. Cosmetic recipes have two kinds of inputs:

* One "main" item,
* and ![Static Badge](https://img.shields.io/badge/20.x-green) one, or ![Static Badge](https://img.shields.io/badge/from-21.x-blue) one to eight, "reagent" items.

Reagent items do not get consumed during process. The result item will share identical ![Static Badge](https://img.shields.io/badge/20.x-green) NBT data or ![Static Badge](https://img.shields.io/badge/from-21.x-blue) components with the main item, such as custom name, dyes and enchantments.

Cosmetic items won't match the input if the main item is identical to the result item.

# JSON Format ![Static Badge](https://img.shields.io/badge/21.x-blue)

```jsonc
{
  "type": "paraglider:cosmetic",

  "input": { // ingredient
    "tag": "paraglider:paragliders"
  },

  "reagents": [ // 1 ~ 8 entries
    { // ingredient
      "tag": "c:rods/wooden"
    }
  ],

  "result": "paraglider:paraglider", // item ID

  // see vanilla recipe format
  "category": "...",
  "group": "..."
}
```

# JSON Format ![Static Badge](https://img.shields.io/badge/20.x-green)

```jsonc
{
  "type": "paraglider:cosmetic",
  // 
  
  "input": { // ingredient
    "tag": "paraglider:paragliders"
  },
  "reagent": { // ingredient
    "tag": "forge:rods/wooden"
  },

  "result": "paraglider:paraglider", // item ID

  // see vanilla recipe format
  "group": "..."
}
```
