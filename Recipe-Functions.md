## Recipe Types

`shapeless(ingredients, result, count, id, (subfolder))`
- `ingredients` is the ingredients in the recipe, in list form
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`shaped(ingredients, pattern, result, count, id, (subfolder))`
- `ingredients` is the ingredients of the recipe, in a list, with form `{ingredient, key}`
- `pattern` is the recipe pattern, using the keys established in the previous arguments, in list form
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`stonecutting(ingredient, result, count, id, (subfolder))`
- `ingredient` is the ingredient of the recipe
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`smelting(ingredient, result, id, (experience), (cookingtime), (subfolder))`
- `ingredient` is the ingredient of the recipe
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `experience` is an optional argument, how much experience the player will gain from the recipe
- `cookingtime` is an optional argument, how long the recipe will take, in ticks (default is 200, or 10 seconds)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`blasting(ingredient, result, id, (experience), (cookingtime), (subfolder))`
- `ingredient` is the ingredient of the recipe
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `experience` is an optional argument, how much experience the player will gain from the recipe
- `cookingtime` is an optional argument, how long the recipe will take, in ticks (default is 200, or 10 seconds)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`smoking(ingredient, result, id, (experience), (cookingtime), (subfolder))`
- `ingredient` is the ingredient of the recipe
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `experience` is an optional argument, how much experience the player will gain from the recipe
- `cookingtime` is an optional argument, how long the recipe will take, in ticks (default is 200, or 10 seconds)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

`campfire_cooking(ingredient, result, id, (experience), (cookingtime), (subfolder))`
- `ingredient` is the ingredient of the recipe
- `result` is the result of the recipe
- `count` is the amount the recipe outputs
- `id` is the id of the recipe, what the file will be saved as (do not have duplicates)
- `experience` is an optional argument, how much experience the player will gain from the recipe
- `cookingtime` is an optional argument, how long the recipe will take, in ticks (default is 200, or 10 seconds)
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe

## Recipe Removal

`remove(id, (subfolder))`
- `id` is the full id of the recipe to be removed
- `subfolder` is an optional argument that allows you to specify a subfolder for your recipe