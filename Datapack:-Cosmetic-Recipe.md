Cosmetic recipes are recipes that transform one item without consuming other ingredients. Cosmetic recipes have two types of inputs:

* One "main" item,
* and ![20.x](https://img.shields.io/badge/20.x-green) one, or ![from 21.x](https://img.shields.io/badge/from-21.x-blue) one to eight, "reagent" items.

Reagent items do not get consumed during process. The resulting item will share identical ![20.x](https://img.shields.io/badge/20.x-green) NBT data or ![from 21.x](https://img.shields.io/badge/from-21.x-blue) components with the main item, such as custom name, dyes and enchantments.

Cosmetic items won't match the input if the main item is identical to the result item.

# JSON Format ![26.2.x](https://img.shields.io/badge/26.2.x-mediumvioletred) ![26.3.x](https://img.shields.io/badge/26.3.x-deeppink)

```jsonc
{
  "type": "paraglider:cosmetic",

  "input": "#paraglider:paragliders", // ingredient

  "reagents": [ // 1 ~ 8 entries
    "#c:rods/wooden" // ingredient
  ],

  "result": { "id": "paraglider:paraglider" }, // item stack template
}
```

# JSON Format ![26.1.x](https://img.shields.io/badge/26.1.x-darkviolet)

```jsonc
{
  "type": "paraglider:cosmetic",

  "input": "#paraglider:paragliders", // ingredient

  "reagents": [ // 1 ~ 8 entries
    "#c:rods/wooden" // ingredient
  ],

  "result": { "id": "paraglider:paraglider" }, // item stack template

  // see vanilla recipe format
  "category": "..."
}
```

# JSON Format ![21.x](https://img.shields.io/badge/21.x-blue)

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

# JSON Format ![20.x](https://img.shields.io/badge/20.x-green)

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
