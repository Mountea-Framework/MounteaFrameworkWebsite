# Crafting system

A crafting recipe produces one item template from **one list of mandatory ingredients**. Every ingredient in the list is required. Different recipes may produce the same item, for example using different materials or crafting stations.

## Create a recipe

1. Open **Mountea Crafting Recipes Editor** from the Mountea inventory menu in Unreal Editor.
2. Click **New Template**. The recipes editor shares its toolbar and browser/details layout with the Inventory Template Editor.
3. Set **Result Item**, **Quantity Per Creation**, and the **Recipe Ingredients** list. Each ingredient needs an item template and a positive required quantity.
4. Optionally select **Required Crafting Place** and set **Crafting Time**.
5. Click **Save Template** and choose an asset location. **Save All Templates** saves modified recipes. Use the recipe row actions to duplicate or delete a recipe.

The browser groups recipes by the result item category and uses the same row styles and locate, duplicate, and delete icons as the Inventory Template Editor. Search matches result names, asset paths, GUIDs, stations, and categories. An asterisk marks an unsaved recipe. Duplicate creates a new recipe identity; saving edits preserves the existing GUID.

Ingredients remain subclassable `UMounteaRecipeIngredient` UObjects. Create a Blueprint or C++ subclass to add custom fields, and choose it as the recipe's **Default Ingredient Class** or select a derived class for an individual inline ingredient. Each recipe owns its ingredient instances; duplication preserves their derived classes and additional fields. Reimport updates base requirements while retaining matching existing ingredient subclasses.

A recipe must contain at least one ingredient. Repeated entries for the same item are added together when checking and consuming ingredients. To offer a different combination of materials, create a separate recipe instead of adding ingredient options.

## Make the recipe available

Add the recipe to **Allowed Recipes** in your crafting configuration, or use that configuration's **Load All Recipes** editor action. Saving an asset alone does not add it to the runtime configuration.

The crafting participant must know the recipe and have a related inventory. A recipe-grant item currently grants one recipe. A required crafting place must match the participant's active station; recipes without a required place can be crafted without a station.

## Crafting and UI

Pass the participant and recipe to **Start Crafting**. Ingredients come from the recipe itself; callers do not supply a separate ingredient list. The server validates the recipe and consumes its required materials for one creation.

- **Get Recipe Ingredient Quantities** returns every ingredient's owned and required quantities (`X = owned`, `Y = required`), including missing ingredients.
- **Get Maximum Craftable Units** returns the number of result units supported by the available materials. Requirements are specified per creation: a recipe producing three units still consumes its ingredient list once per creation.
- **Is Crafting Possible** checks recipe knowledge, result validity, station requirements, and ingredients. Crafting also checks whether the inventory can accept the result.

Crafting time is currently stored as recipe data; the participant's default implementation still completes crafting immediately.

## Import and export

Use the shared toolbar's **Import Template** and **Export Item** actions. In this editor they operate on recipes. Select multiple recipes to export a bundle.

| File | Contents |
| --- | --- |
| `.mntearecipe` | One ZIP archive containing `recipe.json` and referenced item JSON files |
| `.mntearecipes` | A ZIP bundle of individual `.mntearecipe` archives |
| `.mnteainventory` | Workspace format; recipes use the same flat ingredient model |

The canonical recipe JSON has a top-level `ingredients` array:

```json
{
  "guid": "11111111-1111-4111-8111-111111111111",
  "name": "IronSwordRecipe",
  "result": { "itemRef": "22222222-2222-4222-8222-222222222222" },
  "qtyMin": 1,
  "qtyMax": 1,
  "reqs": { "station": "None", "duration": 0 },
  "ingredients": [
    { "ref": { "guid": "33333333-3333-4333-8333-333333333333" }, "qty": 2 }
  ]
}
```

Result and ingredient GUIDs must refer to bundled or existing item templates. Reimport matches the recipe GUID and updates the existing asset.

All item, recipe, and loadout exchanges use a shared ZIP contract. Recipe input must contain one flat `ingredients` array; group-based recipes and raw-JSON files are rejected. Update Inventour to the shared contract before exchanging newly authored data. Different ingredient combinations must be separate recipes.

