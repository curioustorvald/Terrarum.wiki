## Metadata
Every module must be able to introduce themselves through the `metadata.properties` file.

The metadata file is a standard-issue Java properties file with some required keys.

### metadata.properties
A metadata must have the following keys:

- **propername** — the displayed name of the module
- **description** — a short text describing the module
- **author** — the author of the module
- **package** — the root package of the module
- **entrypoint** — the fully-qualified class name of the Entry Point (see Contents § Entry Point)
- **version** — the version of the module. The version format must strictly follow the [Semver 2.0.0](https://semver.org/) scheme
- **releasedate** — the release date of the module of the version. The date format must be `YYYY-MM-DD`
- **jar** — the name of the Jar file the module's codes are contained. If there is none, leave it as a blank
- **jarhash** — the Sha256sum of the Jar file. If there is no Jar file, leave it as a blank
- **dependency** — list the other modules that this module requires

### Dependency Format

The dependency string has the following syntax:
- `module_name version`
- `module1 version;module2 version`
- `module1 version;module2 version;module3 version; ...`

The version string has the following syntax:
- `a.b.c` — the exact version a.b.c
- `a.b.c+` — Any version between a.b.c and a.b.65535
- `a.b.*` — Any version between a.b.0 and a.b.65535
- `a.b+` — Any version between a.b.0 and a.255.65535
- `a.*` — Any version between a.0.0 and a.255.65535
- `*` — Any version (for test only!)

For example, if your module requires `basegame` 0.3 or higher, the dependency string will be `basegame 0.3+`.

- Why can't I specify the `+` sign on the major version number?
    - The change on the major version number denotes incompatible API changes, and therefore you're expected to investigate the changes, test if your module still works, and then manually update your module to ensure the end user that your module is still operational with the new version of the dependency.

### icon.png
A module can have an icon about themselves. The image must be sized 48x48 and in 32-bit colour PNG format.

### Jar File
A module may have one Jar file. Two or more Jars are not allowed: if your module requires external libraries, package them as a Fatjar.

## Contents
Except for the [[retextures|Modules:Retextures]], there are *technically* no strict directory structure required, certain ingame elements loaded by the engine expects certain paths.

A [sample project](https://github.com/curioustorvald/terrarum-sample-module-project) is available!

### Entry Point
If your module has a Jar file, it must have a single class that extends `net.torvald.terrarum.ModuleEntryPoint`: such class is called an Entry Point. The Entry Point initialises and installs your module to the game. What the Entry Point does to load your module depends on you, but the engine provides the **Modmgr** for installing ingame elements to the game.

### The Modmgr

The Modmgr provides the functions to load the following ingame elements:
- ModMgr.**GameBlockLoader** — loads the blocks and wires
- ModMgr.**GameItemLoader** — loads the items
- ModMgr.**GameMaterialLoader** — loads the materials that come with the blocks and items
- ModMgr.**GameLanguageLoader** — loads the text translations
- ModMgr.**GameRetextureLoader** — loads the retextures
- ModMgr.**GameCraftingRecipeLoader** — loads the crafting recipes

The Modmgr will load the blocks/items, assign them the Item IDs, and register them to their respective *Codex*.

#### GameBlockLoader

The GameBlockLoader looks for the `<module root>/blocks/blocks.csv` for the list of blocks and the `<module root>/wires/wires.csv` for the list of wires.

Every block within a module gets a unique number as an ID. A texture of the block must be named as the ID, with the extension of `.tga`.

The Item ID for the blocks will be `<module name>:<id defined in the csv>` e.g. `basegame:32`

##### blocks.csv

Every block's property is defined on the csv file with following columns:

- id: ID of this block
- drop: Which item the DroppedItem actually adds to your inventory
- spawn: Which item the DroppedItem should impersonate when spawned
- name: String identifier of the block
- shdr: Shade Red (light absorption). Valid range 0.0–1.0+
- shdg: Shade Green (light absorption). Valid range 0.0–1.0+
- shdb: Shade Blue (light absorption). Valid range 0.0–1.0+
- shduv: Shade UV (light absorbtion). Valid range 0.0–1.0+
- lumr: Luminosity Red (light intensity). Valid range 0.0–1.0+
- lumg: Luminosity Green (light intensity). Valid range 0.0–1.0+
- lumb: Luminosity Blue (light intensity). Valid range 0.0–1.0+
- lumuv: Luminosity UV (light intensity). Valid range 0.0–1.0+
- str: Strength of the block
- dsty: Density of the block. Water have 1000 in the in-game scale
- mate: Material of the block (defined in the MaterialCodex; see GameMaterialLoader)
- solid: Whether the file has full collision (0/1)
- plat: Whether the block should behave like a platform (0/1)
- wall: Whether the block can be used as a wall (0/1)
- grav: Whether the block should fall through the empty space. N/A to not make it fall; 0 to fall immediately (e.g. Sand), non-zero to indicate that number of floating blocks can be supported (e.g. Scaffolding)
- dlfn: Dynamic Light Function. 0=Static. Please see <strong>notes</strong>
- fv: Vertical friction when player slide on the cliff. 0 means not slide-able
- fr: Horizontal friction. &lt;16:slippery; 16:regular; &gt;16:sticky
- colour: [Fluids] Colour of the block in hexadecimal RGBA.
- vscs: [Fluids] Viscocity of the block. 16 for water.
- refl: [NOT Fluids] Reflectance of the block, used by the light calculation. Valid range 0.0–1.0
- tags: Tags used by the crafting system and the game's internals

Notes on `dlfn`:

- dlfn stands for the Dynamic Luminosity Function.
- 0—static; 1—torch flicker; 2—current global light (sun, star, moon); 3—daylight at noon; 4—slow breath; 5—pulsating

##### Block Texture Format

Block spritesheet must be one of following sizes (assuming global TILE_SIZE of 16): 16x16, 64x16, 128x16, 112x112, 224x224. Different sheet size denotes different format of the sheet.

- 16x16: Just a single tile. No autotiling will be performed, and the other tiles won't connect to it.
- 64x16: A "wall sticker". Used by torches. Indices: free-floating, planted-on-left, planted-on-right, planted-on-bottom
- 128x16: A "platforms". Used by platforms. Indices: middle, right-end, left-end, planted-on-left-middle, planted-on-left-end, planted-on-right-middle, planted-on-right-end, single-piece
- 112x112: The full autotiling.

![(if this image does not load, please look at the ingame asset located on assets/mods/basegame/blocks/33.tga)](autotiling1.png)

- The "empty" tile at the (6,5) work as a "barcode" to assign properties. Each row on the square encodes a number in binary: pixel plotted = 1
	- Topmost row: the connection type
		- …0000—connect mutually (every tile tagged as 0 will connect to each other); …0001—connect to self
	- Second row: the mask type
		- …0010—use the autotiling (this row is reserved for future expansion; for now just mark it accordingly)
- 224x224: Same as 112x112, but has seasonal variations. On render, colours from the current and the next seasons will be blended according to the ingame calendar time.
	- Top left—summer; Top right—autumn; Bottom right—winter; Bottom left—spring

#### GameItemLoader

The GameItemLoader looks for the `<module root>/items/itemid.csv` for the list of items.

The Item ID for the items will be `item@<module name>:<id defined in the csv>` e.g. `item@basegame:1`

##### itemid.csv

Every item's id-classname pair is defined on the csv file with following columns:

- id: ID of this item
- classname: the full classname of the item which extends `net.torvald.terrarum.gameitems.GameItem` 

#### GameMaterialLoader

The GameMaterialLoader looks for the `<module root>/materials/materials.csv` for the list of materials.

TODO

#### GameLanguageLoader

The GameMaterialLoader looks for the `<module root>/locales/` for the translations.

TODP

#### GameRetextureLoader

The GameRetextureLoader looks for the `<module root>/retextures/` for the retextures.

For the retexture file formats, please refer to the [[Modules:Retextures]].

#### GameCraftingRecipeLoader

The GameCraftingRecipeLoader looks for the `<module root>/crafting/*.json` for the crafting recipes.

TODQ

### The Title Screen

For your set of modules to be recognised as a fully-fledged game, the first module in the Load Order must have a Title Screen, which extends `net.torvald.terrarum.IngameInstance`. When a game is being loaded, the Title Screen will be presented first to the end users. Other than that, a title screen is simply a standard `com.badlogic.gdx.Screen`.

Only the first module will be inspected for loading the Title Screen; other instances of it on the subsequent modules, if any, will be ignored.