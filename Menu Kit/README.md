# Consolidated Menus – Menu Kit

Put your mod's decorations into the **Consolidated Menus** build menus (Anno 117). It takes about five minutes, and players who don't use Consolidated Menus see your mod exactly as before.

## What's in this folder

| File | What it is |
|---|---|
| `consolidated_menus.include.xml` | The kit. Every sub-menu is listed as a ready-made block; you fill in your GUIDs. |
| `modinfo_snippet.json` | The two lines your `modinfo.json` needs. |
| `Example Mod - Kit Statues/` | A complete small mod using the kit (rename `modinfo.json.example` to `modinfo.json` to try it). |

The **Menu Guide** spreadsheet shows every menu with its icon, GUID and everything already in it, which is the easiest way to choose where your assets belong. Once your mod uses the kit, add your assets to it too (step 5):
https://docs.google.com/spreadsheets/d/1slqzaGwDEkx9HxnoajmIwQUe5s1DnsIdskLZGO5B09Y/edit?gid=829722869#gid=829722869

## Quick start

1. Copy `consolidated_menus.include.xml` into your mod at `data/base/config/export/`.
2. Include it as the **last** line of your `assets.xml`:
   ```xml
   <Include File="./consolidated_menus.include.xml" />
   ```
3. Open the file and switch on the block for the sub-menu your assets go in.
   Every sub-menu has a ready-made block, but they all start switched off: anything between `<!--` and `-->` is a comment, and the game ignores it. Each block has a label line above it with the sub-menu's name, its GUID and a few things already in it, so you can search the file for the name (for example "Animals").
   This is the Animals block as it comes in the kit:
   ```xml
   <!-- Props and Decor › Statues › Animals  (sub-menu 1602011156)  e.g. Lion statue, marble, Golden Lion Statue, ... -->
   <!--
   <ModOp Type="add" Path="@1602011156/ConstructionCategory/BuildingList">
     <Item><Building><AssociatedRegions>Roman;Celtic;Egyptian</AssociatedRegions>YOUR_GUID</Building></Item>
   </ModOp>
   -->
   ```
   - Delete the `<!--` line and the `-->` line around the block. Keep the label line; it's just a note.
   - Replace `YOUR_GUID` with your asset's GUID.
   - For more assets, copy the `<Item>` line, one per asset.

   After that, the block looks like this:
   ```xml
   <!-- Props and Decor › Statues › Animals  (sub-menu 1602011156)  e.g. Lion statue, marble, Golden Lion Statue, ... -->
   <ModOp Type="add" Path="@1602011156/ConstructionCategory/BuildingList">
     <Item><Building><AssociatedRegions>Roman;Celtic;Egyptian</AssociatedRegions>1234567890</Building></Item>
     <Item><Building><AssociatedRegions>Roman;Celtic;Egyptian</AssociatedRegions>1234567891</Building></Item>
   </ModOp>
   ```
   Do the same for each sub-menu you use. Leave the other blocks switched off, or delete them.
4. Add Consolidated Menus to your `modinfo.json` as optional and load it first:
   ```json
   "Dependencies": {
     "Optional": [ "consolidated-menus" ],
     "LoadAfter": [ "consolidated-menus" ]
   }
   ```
   Keep anything else that's already in your `Dependencies`. Don't put it in `Require`: your mod should still work without it.
5. **List your assets in the Menu Guide** so other players and mod makers can see what's in each menu: https://docs.google.com/spreadsheets/d/1slqzaGwDEkx9HxnoajmIwQUe5s1DnsIdskLZGO5B09Y/edit?gid=829722869#gid=829722869
   - Open the tab of the category your sub-menu is in (Structures, Props & Decor, Nature or Ground Patterns).
   - Insert one row per asset under that sub-menu's row.
   - Fill in the asset's name (English, and any other languages you have), GUID, Kind (e.g. `OrnamentalBuilding`), From mod (your mod's name) and Menu path (copy it from the sub-menu row).
   - Icon link is optional: a public address of a PNG of your asset.
   - Don't change the Menus or How to use tabs; they are protected.

Everything in the kit file is inside `<Group Condition="#consolidated-menus">`, so it only applies when Consolidated Menus is active.

## Hide your own menu (optional)

If your mod has its own build-menu entry, remove it while Consolidated Menus is active so your assets don't show up twice. The block is at the end of the kit file:

```xml
<ModOp Type="remove" Path="@14194/ConstructionCategory/BuildingList/Item[Building='YOUR_MENU_GUID']" />
```

Use the GUID of your menu and of the menu it sits in: `14194` is the Latium build bar, `96841` Albion and `153558` Aegyptus. If you added your menu to all three, add one line for each.

## Rules and tips

- **Every sub-menu always exists**, also the ones other mods fill (for example the Pools menus under Ground Patterns). A sub-menu with nothing in it isn't shown in the game, so you can use any of them.
- **Sub-menu GUIDs never change.** You can rely on them in released mods.
- **Use the sub-menus, not the top tabs.** Each region has its own copy of the four top tabs (Structures, Props & Decor, Nature, Ground Patterns), but the sub-menus inside them are shared, so one entry shows up in Latium, Albion and Aegyptus.
- **Regions.** `AssociatedRegions` in the `<Item>` decides in which regions the entry is shown. Your asset itself should also allow those regions (`<Building><AssociatedRegions>Roman;Celtic;Egyptian</AssociatedRegions></Building>`), or it can't be built there.
- **Unlocked.** Decorations should have `<Locked><DefaultLockedState>0</DefaultLockedState></Locked>` if they should be available from the start.
- **Order.** `Type="add"` puts your items at the end of the sub-menu. To place them after a specific item, use:
  ```xml
  <ModOp Type="addNextSibling" Path="@1602011156/ConstructionCategory/BuildingList/Item[contains(Building,'1602011167')]">
    <Item><Building><AssociatedRegions>Roman;Celtic;Egyptian</AssociatedRegions>1234567890</Building></Item>
  </ModOp>
  ```
- **Floors and roads** work the same way: their sub-menus are under Ground Patterns.
- **Several mods in one sub-menu** is fine. Each mod's items are added in load order.
- **Check it:** after starting the game, `mods/mod-loader.log` lists any ModOp that didn't match.

## Need a sub-menu that doesn't exist?

Ask Azurespecter on the Consolidated Menus mod page. New sub-menus get new GUIDs; existing ones are never renumbered.

## Credits

Consolidated Menus by Azurespecter, based on the menus of Decorations by Maggus.
