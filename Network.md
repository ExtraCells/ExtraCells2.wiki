### ME Fluid Terminal
Much like an [ME Terminal](http://ae-mod.info/ME-Terminal/), this allows you to view fluids stored on the network. Requires a bucket or something similar (Portable Tank) to add and remove fluids.

### ME Fluid Interface
Behaves like an [ME Interface](http://ae-mod.info/ME-Interface/) but for fluids, interacting with tanks, fluiducts and similar. Filter fluids using a bucket or [Fluid Pattern](https://github.com/ExtraCells/ExtraCells2/wiki/Items#me-fluid-pattern).

### ME Fluid Export Bus
See [ME Export Bus](http://ae-mod.info/ME-Export-Bus/). Filter fluids using a bucket or Fluid Pattern if there is no way to obtain that fluid's bucket.

### ME Fluid Import Bus
See [ME Import Bus](http://ae-mod.info/ME-Export-Bus/). Filter fluids using a bucket or Fluid Pattern if there is no way to obtain that fluid's bucket.

### ME Fluid Storage Bus
See [ME Storage Bus](http://ae-mod.info/ME-Storage-Bus/). Filter fluids using a bucket or Fluid Pattern if there is no way to obtain that fluid's bucket.

### ME Fluid Storage Monitor
See [ME Storage Monitor](http://ae-mod.info/ME-Storage-Monitor/). Configure using a bucket or Fluid Pattern if there is no way to obtain that fluid's bucket.

### ME Fluid Level Emitter
See [ME Level Emitter](http://ae-mod.info/ME-Level-Emitter/). Configure using a bucket or Fluid Pattern if there is no way to obtain that fluid's bucket.

### ME Fluid Annihilation Plane
See [ME Annihilation Plane](http://ae-mod.info/ME-Annihilation-Plane/).

### ME Fluid Formation Plane
See [ME Formation Plane](http://ae-mod.info/ME-Formation-Plane/).

### ME Drive (Blast Resistant)
Behaves like an [ME Drive](http://ae-mod.info/ME-Drive/) but only holds up to 3 [Storage Cells](https://github.com/ExtraCells/ExtraCells2/wiki/Storage-Cells). It can sustain practically any blast.

### ME Drive Fixture
Behaves like an [ME Drive](http://ae-mod.info/ME-Drive/) but in the panel form. It can hold 6 [Storage Cells](https://github.com/ExtraCells/ExtraCells2/wiki/Storage-Cells).

### ME Energy Cell Fixture
Behaves like an [ME Energy Cell](http://ae-mod.info/ME-Energy-Cell/) but in the panel form. It can store ? RF.

### ME Fluid Assembler
AE2 cannot autocraft using fluids on the network added by Extra Cells 2. The Fluid Assembler behaves like a [Molecular Assembler](http://ae-mod.info/Molecular-Assembler/), allowing crafting with fluids using those in Fluid Storage Cells. Like the Molecular Assembler, it requires a [Crafting CPU](http://ae-mod.info/Crafting-CPU/). It can hold 9 patterns, without the aid of an ME Interface. It currently cannot be upgraded.

### ME Fluid Auto Filler

### ME Fluid Conversion Monitor
See [ME Conversion Monitor](http://ae-mod.info/ME-Conversion-Monitor/).

### ME Ore Dictionary Export Bus
Like an [ME Export Bus](http://ae-mod.info/ME-Export-Bus/), it exports items from the network, however instead of filtering by item, it filters with the ore dictionary. To know what to type, you can view which dictionary items are in by press F3+H together and then hovering over items. Note that not all items are listed in the ore dictionary, and so cannot be exported in this way.

- Pattern Syntax: `[!][@~]<pattern>`
- Filter syntax: `<pattern> [&|] <pattern2> [&|] ...`
- Parentheses NOT supported.
- `@` prefix for resource namespace matching (e.g. `@minecraft` `@AppliedEnergistics`)
- `~` prefix for resource path matching
- `!` for negation (use before `@` and `~` if applicable)
- `*` can be used in any position, although usage of `*` that isn't beginning or end may result in performance hits due to usage of regex matching.

Usage with pure oredict matches (no `@` and `~`) will result in querying the oredict once and building a whitelist that is saved and the filter is only evaluated once.

Using `@` and `~` will result in the filter being evaluated for every item in AE until it finds a match. May be more performance intensive.

**Examples**
- `@minecraft & ore*` (All vanilla ores);
- `@mine* | @thermal*` (All blocks from mods with namespaces that starts with mine or thermal);
- `oreGold | oreIron` (Gold and iron ore only);