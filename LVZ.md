# LVZ

`*.lvz` is the master world file used by Rockstar Leeds in the GTA Stories engine. It appears in **Grand Theft Auto: Liberty City Stories** and **Grand Theft Auto: Vice City Stories**, and is closely related to the `*.wrld` files used by the same engine family.

An LVZ is best understood as a **Master WRLD**. It is not just a loose archive and it is not a normal RenderWare world. It is a Leeds engine world container that holds the main streaming/world data for a map area, along with references and headers for related world chunks.

In RenderWare terms, it fills a role similar to a BSP/world file, but the internal layout is specific to the Leeds engine and to the target platform. The format is tied to the way the PSP and PS2 versions store models, textures, placement data, and render-ready geometry.

## Contents

1. [General information](#general-information)
2. [Relationship with WRLD](#relationship-with-wrld)
3. [Master, Slave, and Triggered WRLDs](#master-slave-and-triggered-wrlds)
4. [High-level structure](#high-level-structure)
5. [Dump-container header](#dump-container-header)
6. [Pointer reallocation table](#pointer-reallocation-table)
7. [Methods table](#methods-table)
8. [World header](#world-header)
9. [Model data](#model-data)
10. [Texture data](#texture-data)
11. [Material data](#material-data)
12. [Geometry data](#geometry-data)
13. [Object placement data](#object-placement-data)
14. [Interior and visibility data](#interior-and-visibility-data)
15. [Platform differences](#platform-differences)
16. [LVZ compared with DTZ](#lvz-compared-with-dtz)
17. [LVZ compared with IMG/DIR](#lvz-compared-with-imgdir)
18. [Known related files](#known-related-files)
19. [Research notes](#research-notes)

## General information

LVZ files are used for world streaming. They contain the master world data for an area and cooperate with other world files loaded by the engine.

The name `LVZ` is usually associated with the master world file. A matching area may also use slave or triggered WRLD data. The master file contains the main resource layout and the data needed by the engine to find, load, and render parts of the world.

The format should not be treated as a generic archive format. Although it contains many resource-like sections, the internal data is arranged as live engine structures. Many fields are pointers, offsets, linked-list nodes, or compact render data that only make sense after the game has fixed up the file in memory.

Because of this, an LVZ parser usually has to handle:

```text
container header
pointer relocation data
method/render callback references
world headers
model records
texture records
material records
geometry records
placement records
visibility or sector records
linked object/frame/atomic-style structures
```

The exact set of sections can differ between game, platform, and world file type.

## Relationship with WRLD

LVZ and WRLD are part of the same world format family.

A WRLD file stores world-rendering data: geometry, textures, materials, object placement, and engine-side structures used to render the map. An LVZ is the master version of this format.

The common model is:

```text
LVZ  = Master WRLD
WRLD = Slave or triggered world data, depending on usage
```

The master file usually contains the most important shared data for the area. Slave WRLDs contain additional geometry or resources. Triggered WRLDs are loaded only when a specific condition or zone requires them.

This is why LVZ should be documented together with WRLD instead of as a completely separate unrelated format.

## Master, Slave, and Triggered WRLDs

The Leeds engine world format can be divided into three practical categories.

### Master WRLD / LVZ

The master world file contains the main world structure for an area.

It can contain:

```text
common models
common textures
world geometry
material rows
object placement data
interior information
visibility information
headers for slave WRLDs
headers for triggered WRLDs
engine method references
pointer relocation information
```

The master file is the central world file. It is the safest place to look when trying to understand how an area is assembled.

### Slave WRLD

A slave WRLD contains additional world data used by the current area.

It may contain:

```text
extra models
extra textures
extra world geometry
extra placement records
```

A slave WRLD depends on the master file for context. It should not always be interpreted as a complete standalone map.

### Triggered WRLD

A triggered WRLD is loaded only when required by the game.

Typical use cases include:

```text
interiors
mission-specific world changes
streamed chunks enabled by trigger zones
alternate visibility states
special map pieces
```

Triggered WRLDs let the game keep memory usage lower by loading only the world pieces that are currently needed.

## High-level structure

An LVZ file follows the same general idea as other Leeds engine dump-container files. The file begins with a small container header. That header points to tables used by the engine to convert stored local pointers into usable memory pointers.

The broad layout is:

```text
LVZ dump-container header
pointer reallocation table
methods table
world root/header structures
texture list or texture references
model/atomic/clump-like structures
material list
geometry list
object placement data
visibility/interior/sector data
string/name data
platform-specific render data
```

The order is not always friendly for manual reading. Some data is only reachable by following pointers or relocated offsets. A parser should not assume that every important structure is laid out linearly after the previous one.

## Dump-container header

LVZ uses the Leeds engine dump-container style header.

The same style appears in MDL and DTZ files. The header identifies the dumped engine object, its size, and the tables needed to fix pointers after loading.

A typical header is:

```text
0x00  4b   signature
0x04  4b   usually 0
0x08  4b   size of the dump-container
0x0C  4b   size of the data inside the container
0x10  4b   pointer/offset to the pointer reallocation table
0x14  4b   number of pointers in the pointer reallocation table
0x18  4b   pointer/offset to the methods table
0x1C  2b   number of virtual-method pointers
0x1E  2b   number of render-method pointers
```

For MDL files the signature is usually shown as `ldm`. For LVZ/WRLD-family files, the exact signature should be checked from the file being parsed instead of blindly assuming the MDL signature.

The important part is not only the signature. The important part is that the file stores engine pointers as file-local values. The game repairs these pointers after loading the container.

## Pointer reallocation table

The pointer reallocation table is one of the most important parts of the file.

It contains offsets to every field in the file that stores a pointer. When the game loads the file, it walks this table and converts those stored values into valid memory addresses.

In practical terms:

```text
stored pointer field -> points somewhere inside the LVZ data
relocation table     -> tells the loader where pointer fields are located
loader fixup         -> converts local pointer values to real memory pointers
```

This means LVZ data often looks confusing if read as ordinary raw offsets. A structure may contain many values that are not simple integers. They may be local pointers waiting to be relocated.

Any serious LVZ reader should first identify and apply, or at least understand, the pointer relocation table.

## Methods table

The methods table stores function/method references used by the engine.

The table is usually split into two groups:

```text
virtual methods
rendering methods
```

The virtual-method section is more important for DTZ and higher-level engine structures. The rendering-method section is important for model/world rendering. In MDL files, render methods are connected to Atomics. In LVZ/WRLD files, they help describe how world geometry or world objects should be drawn.

These are not normal file offsets to geometry. They are engine callback references or method identifiers. A tool can usually preserve them without fully understanding every callback, but deleting or corrupting them can make the game fail to render the affected object or world chunk.

## World header

After the container-level data, the LVZ points into world-level structures.

The world header is the root of the map data. It is expected to connect to:

```text
world model lists
world texture lists
world material lists
world geometry lists
placement/object arrays
slave WRLD headers
triggered WRLD headers
visibility data
interior data
```

The exact layout is still less completely documented than MDL. However, based on how Leeds engine resources behave, the world header should be treated as a live engine object rather than a simple archive directory.

The header may contain counts, pointers, linked-list roots, or references to child structures. Some sections may point into arrays. Others may use linked cycles similar to the Clump/Atomic and Frame/Atomic cycles seen in MDL.

## Model data

LVZ can contain model data directly or contain references to model-like world structures.

These are not necessarily stored as standalone `*.mdl` files. World models can be compacted into WRLD/LVZ-specific structures. The engine uses the same general rendering concepts as MDL, but the world version is optimized for fast loading and lower memory usage.

World model data may include:

```text
bounding sphere
bounding box
material references
texture references
tri-strip references
render method references
geometry flags
vertex count
tri-strip count
scale and translation values
```

Compared with normal MDL files, world model data is often more compact and less friendly to edit manually.

## Texture data

LVZ files can contain or reference textures used by the world.

In the Stories games, textures are commonly stored in `*.chk` or `*.xtx` resources. World data may refer to textures by name, index, ID, or hash depending on platform and file type.

For MDL, a texture list stores texture names and a texture count. For WRLD/LVZ, the material list can use compact texture IDs instead of full texture names.

This means texture lookup usually works like this:

```text
material row -> texture ID/hash/index -> texture table or loaded texture dictionary
```

A parser should not assume that every world material has a readable texture name beside it.

## Material data

LVZ/WRLD material rows are more compact than normal MDL material rows.

The MDL material row stores a texture number and a relative jump to the beginning of the tri-strips. The world version stores the information in a more compact form so the engine can read map geometry quickly.

Known WRLD material-list behavior:

### PS2 WRLD material-list header

```text
2b   material count
2b   material section size
```

### PSP WRLD material-list header

```text
4b   material count
4b   float, often 0 for LODs
```

### LCS PS2 material row

The LCS PS2 row is 22 bytes.

```text
2b   texture ID
2b   tri-strip size
     high bit is used as a backface-culling flag
2b   U multiplier, half float
2b   V multiplier, half float
2b   unknown, probably flags
12b  bounding box, 6 signed shorts
```

The tri-strip size must be masked with `0x7FFF` to remove the backface-culling flag.

```text
strip_size = raw_strip_size & 0x7FFF
backface_culling = (raw_strip_size & 0x8000) != 0
```

### VCS PS2 material row

The VCS PS2 row is 24 bytes.

```text
4b   tri-strip size and culling flag
2b   texture ID
2b   U multiplier, half float
2b   V multiplier, half float
2b   unknown, probably flags
12b  bounding box, 6 signed shorts
```

For VCS PS2, the stored tri-strip size is handled differently.

```text
vertex_count = raw_strip_size / 2, integer division
backface_culling = (raw_strip_size % 2) != 0
```

### LCS PSP material row

LCS PSP rows can be either 10 bytes or 24 bytes. The row length is determined by the float in the material-list header.

If the float is 0, the row is usually the shorter 10-byte form. If the float is not 0, the row is usually the 24-byte form.

```text
2b   texture ID
2b   vertex count, high bit may be culling flag
2b   U multiplier, half float
2b   V multiplier, half float
2b   unknown flags
2b   optional unknown flags
12b  optional bounding box, 6 signed shorts
```

### VCS PSP material row

VCS PSP normally uses the 24-byte row.

```text
2b   texture ID
2b   vertex count, high bit may be culling flag
2b   U multiplier, half float
2b   V multiplier, half float
2b   unknown flags
2b   unknown flags
12b  bounding box, 6 signed shorts
```

## Geometry data

LVZ/WRLD geometry is usually stored as tri-strips.

A tri-strip is a connected sequence of vertices used to draw multiple triangles efficiently. The Stories engine relies heavily on tri-strips for world rendering.

In world geometry, the material row usually gives the size or vertex count of the tri-strip. The first tri-strip starts immediately after the material list. Each following tri-strip starts after the previous one.

A known WRLD vertex row is 10 bytes:

```text
2b   UV
2b   vertex color / prelight
2b   X coordinate
2b   Y coordinate
2b   Z coordinate
```

Coordinates are stored as signed integer values and decoded using the scale values belonging to the model or geometry header.

A typical coordinate decode is:

```text
coord = signed_value / 32768.0 * scale + translation
```

The bounding boxes stored in material rows use the same general coordinate decoding idea.

UV values and prelight values are compact. They should be decoded according to the game and platform. For Stories world data, UV values are commonly packed into small integer fields rather than stored as full floats.

## Object placement data

LVZ is expected to contain object placement data or references to object placement data.

This is one of the major differences between a world file and a plain model file. An MDL describes one model or a group of related model parts. An LVZ describes a world area and therefore has to describe where things exist in the map.

Placement data may include:

```text
model ID or model reference
position
rotation
scale or draw distance data
interior ID
visibility/streaming flags
LOD relationship
sector or area information
```

The exact layout can differ between LCS, VCS, PSP, and PS2.

Conceptually, this is similar to the role played by IDE/IPL in the older GTA III-era RenderWare games, but LVZ/WRLD is not just a text IPL replacement. It stores binary engine structures and render-ready world data.

## Interior and visibility data

The master world file can contain interior and visibility information.

This can include:

```text
interior IDs
area or room identifiers
visibility links
triggered world references
streaming sectors
cull-style data
world state flags
```

The engine uses this information to decide which pieces of the world should be active and visible.

Triggered WRLDs are especially important here. They allow the game to load optional pieces only when a trigger, mission, interior, or visibility condition requires them.

## Platform differences

LVZ/WRLD data is platform-specific.

The same general format family exists on PSP and PS2, but the internal render data is not always identical.

Known differences include:

```text
material row size
geometry row layout
texture reference style
alignment
render packet data
PS2 VIF/GIF-style data
PSP compact vertex-array data
```

This is the same general problem seen with MDL. The format name is shared, but the actual render data is tied to the platform.

A parser should detect at least:

```text
game: LCS or VCS
platform: PSP or PS2
world type: master, slave, or triggered
```

Without those distinctions, the same byte sequence can be interpreted incorrectly.

## LVZ compared with DTZ

LVZ and DTZ both use Leeds engine container ideas, but they serve different purposes.

### LVZ

```text
world/map rendering container
master WRLD data
models/textures/materials/geometry/placements
slave and triggered world references
streaming and visibility behavior
```

### DTZ

```text
game data container
binary IDE-style data
model metadata
handling, weapon, ped, carcols, timecyc, waterpro, and other data depending on game
embedded or referenced resource tables
```

DTZ tells the game about many kinds of data. LVZ is specifically about world/map content.

## LVZ compared with IMG/DIR

LVZ should not be confused with IMG/DIR.

IMG/DIR stores loose file resources by sector. LVZ stores world engine structures.

In LCS and VCS, the game can depend on embedded or companion mapping data from DTZ/LVZ-style resources instead of only a normal external DIR file. This is why editing an IMG or DIR alone may not be enough when the game still expects old sector or resource information elsewhere.

A rough comparison:

```text
IMG      raw resource storage
DIR      file name, start sector, sector count
DTZ      game metadata and resource mapping/data
LVZ      master world/map structure
WRLD     slave or triggered world structure
```

## Known related files

Related Leeds engine formats include:

```text
.anim   animation data
.at3    ATRAC3/ATRAC3Plus audio
.cam    camera data
.chk    texture container
.col2   collision data
.cut    cutscene data
.dtz    game data container
.ifp    animation package, depending on game/context
.img    resource archive
.dir    resource directory
.lvz    master world file
.mdl    model file
.raw    audio archive/data
.sdt    audio directory/data
.xtx    texture data
.wrld   world file
```

## Research notes

LVZ is still less completely documented than MDL. The safest current description is:

```text
LVZ is the master WRLD file used by GTA Stories.
It stores world/map data as relocated Leeds engine structures.
It contains or references models, textures, materials, geometry, placement data, interiors, and related WRLD headers.
It is platform-specific and should be parsed differently for LCS/VCS and PSP/PS2.
```

The most important thing to avoid is treating LVZ as either a normal archive or a normal RenderWare DFF/BSP. It is neither. It is a dumped Leeds engine world object with pointer relocation, method tables, compact world materials, tri-strip geometry, and world streaming data.
