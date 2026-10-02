# LVZ

`*.lvz` is the **Master WRLD** format used by Rockstar Leeds in **Grand Theft Auto: Liberty City Stories** and **Grand Theft Auto: Vice City Stories**.

An LVZ is the top-level world resource for a streamed map area. It contains shared world resources, world-group data, subordinate WRLD references, placement-related tables, interior data, timeobject data, 2dfx data, resource lookup tables, and pointer relocation information.

LVZ is part of the same format family as `*.wrld`. The difference is role:

```text
.lvz   Master WRLD
.wrld  subordinate WRLD
```

It is not a RenderWare BSP and it is not an archive format.

## Contents

1. [Game and platform coverage](#game-and-platform-coverage)
2. [Binary conventions](#binary-conventions)
3. [World hierarchy](#world-hierarchy)
4. [High-level binary layout](#high-level-binary-layout)
5. [Global container header](#global-container-header)
6. [Pointer relocation](#pointer-relocation)
7. [Master WRLD header](#master-wrld-header)
8. [Resource identification table](#resource-identification-table)
9. [World groups](#world-groups)
10. [Subordinate WRLD references](#subordinate-wrld-references)
11. [Timeobject table](#timeobject-table)
12. [2dfx table](#2dfx-table)
13. [Interior table](#interior-table)
14. [Radar texture table](#radar-texture-table)
15. [Model resources](#model-resources)
16. [Material data](#material-data)
17. [Geometry data](#geometry-data)
18. [Texture resources](#texture-resources)
19. [Placement data](#placement-data)
20. [Local and global coordinates](#local-and-global-coordinates)
21. [Platform-specific material rows](#platform-specific-material-rows)
22. [LVZ and WRLD](#lvz-and-wrld)
23. [LVZ and DTZ](#lvz-and-dtz)
24. [LVZ and IMG/DIR](#lvz-and-imgdir)
25. [Related formats](#related-formats)
26. [Undocumented fields](#undocumented-fields)

## Game and platform coverage

LVZ is used by GTA Stories on PSP and PS2.

| Game | Platform | Master world format | Main differences |
|---|---|---|---|
| Liberty City Stories | PSP | LVZ | PSP material rows and compact PSP geometry |
| Liberty City Stories | PS2 | LVZ | PS2 material rows and PS2 world geometry |
| Vice City Stories | PSP | LVZ | VCS PSP material rows and VCS world tables |
| Vice City Stories | PS2 | LVZ | VCS PS2 material rows and VCS world tables |

LCS and VCS use the same Master WRLD concept but do not use identical binary layouts.

PSP and PS2 world geometry are not interchangeable.

## Binary conventions

Unless stated otherwise:

```text
1b   = 1 byte
2b   = 2 bytes
4b   = 4 bytes
6b   = 6 bytes
8b   = 8 bytes
12b  = 12 bytes
16b  = 16 bytes
24b  = 24 bytes
32b  = 32 bytes
48b  = 48 bytes
64b  = 64 bytes
80b  = 80 bytes

u8   = unsigned 8-bit integer
s8   = signed 8-bit integer
u16  = unsigned 16-bit integer
s16  = signed 16-bit integer
u32  = unsigned 32-bit integer
s32  = signed 32-bit integer
f16  = IEEE-754 half float
f32  = IEEE-754 single-precision float
ptr  = 32-bit local offset before relocation
```

Stories world data is little-endian.

## World hierarchy

The world stream is organized around one Master WRLD and a set of subordinate resources.

```text
Master WRLD / LVZ
|
+-- shared resource table
+-- world groups
+-- subordinate WRLD references
|   |
|   +-- Slave WRLD
|   |   +-- local resources
|   |   +-- placement tables
|   |   +-- linked Triggered WRLDs
|   |
|   +-- Triggered WRLD
|       +-- alternate resources
|       +-- alternate world state
|
+-- timeobjects
+-- 2dfx
+-- interiors
+-- radar texture references, LCS
```

The Master WRLD supplies the shared namespace and the group transforms used by subordinate WRLDs.

## High-level binary layout

```text
LVZ / Master WRLD
|
+-- 0x00  global container header
|
+-- 0x20  Master WRLD header
|   +-- resource identification table pointer
|   +-- world-group table
|   +-- subordinate WRLD references
|   +-- Triggered WRLD references
|   +-- timeobject count + table pointer
|   +-- 2dfx count + table pointer
|   +-- interior count + table pointer
|   +-- radar count + table pointer, LCS
|
+-- resource identification table
|
+-- world resource data
|   +-- models
|   +-- textures
|   +-- materials
|   +-- geometry
|
+-- object/world tables
|
+-- relocation/common FAT table
```

The Master header is 800 bytes.

## Global container header

The WRLD-family global container header is 32 bytes.

```text
0x00  4b  signature
0x04  4b  WRLD type
0x08  4b  WRLD size
0x0C  4b  relocation/common FAT offset
0x10  4b  relocation/common FAT offset, repeated
0x14  4b  relocation entry count
0x18  4b  continuation address in IMG
0x1C  4b  reserved
```

### Signature

Stored signature:

```text
DLRW
```

This is `WRLD` in little-endian byte order.

### WRLD type

```text
1  Master WRLD / LVZ
0  subordinate WRLD
```

### Continuation address

The field at `0x18` is used by streamed subordinate resources stored in IMG.

For Master WRLD data:

```text
0x18 = 0
```

in normal files.

## Pointer relocation

LVZ stores local offsets in fields that become runtime pointers after loading.

The relocation/common FAT table contains the locations of pointer fields.

```text
pointer field location
    -> listed in relocation table
    -> local offset stored in field
    -> loader adds resource base address
    -> runtime pointer
```

The relocation header fields are:

```text
0x0C  relocation table offset
0x10  relocation table offset copy
0x14  relocation entry count
```

Each relocation entry is a 32-bit offset identifying a pointer-bearing field.

## Master WRLD header

The Master WRLD header begins at:

```text
0x20
```

Header size:

```text
800 bytes
```

The first documented field is:

```text
0x20  4b  resource identification table pointer
```

The header also contains world-group data, subordinate world references, and the fixed table references near the end of the structure.

Documented fields near the end of the header:

```text
0x320  4b  timeobject row count
0x324  4b  timeobject table pointer

0x328  4b  2dfx row count
0x32C  4b  2dfx table pointer

0x330  4b  interior WRLD row count
0x334  4b  interior table pointer

0x338  4b  radar texture count
0x33C  4b  radar texture-start table pointer
```

The radar fields are used by LCS.

Unused/alignment areas can contain:

```text
AA AA AA AA ...
```

## Resource identification table

The resource identification table resolves world resource IDs to data inside the LVZ.

For the Master WRLD:

```text
row size = 4 bytes
```

Row:

```text
0x00  4b  resource pointer/offset
```

The resource ID is implied by the row index.

Example:

```text
row 0 -> resource ID 0
row 1 -> resource ID 1
row 2 -> resource ID 2
...
```

Subordinate WRLDs use explicit resource IDs and therefore use a different row layout.

## World groups

Subordinate WRLD coordinates are stored relative to a world group.

The Master WRLD contains the table that connects subordinate WRLD files to those groups.

Earlier format notes describe group entries with fields such as:

```text
4b  pointer/offset to subordinate WRLD starts
4b  group X offset
```

The group data supplies the basis used to convert local subordinate coordinates into full map coordinates.

The complete group-row layout is not fully documented.

## Subordinate WRLD references

LVZ references the subordinate world files used by the area.

These include:

```text
Slave WRLD
Triggered WRLD
AREA WRLD, VCS
```

### Slave WRLD

Slave WRLDs contain section-local resources and placement data.

Typical contents:

```text
models
textures
resource table
placement tables
local transforms
linked Triggered WRLD table
relocation table
```

### Triggered WRLD

Triggered WRLDs contain alternate or conditional world data.

Examples:

```text
destroyed building state
mission-specific object state
open/closed structure state
temporary replacement geometry
```

### AREA WRLD

VCS also uses AREA WRLD resources.

AREA WRLD belongs to the same streamed world-resource system and contains area-specific resources.

## Timeobject table

The timeobject table is referenced from:

```text
0x320  count
0x324  table pointer
```

Row size:

```text
4 bytes
```

Row:

```text
0x00  2b  trigger/state value
0x02  2b  IPL/object ID
```

The row links an object ID to a time or game-state condition.

## 2dfx table

The 2dfx table is referenced from:

```text
0x328  count
0x32C  table pointer
```

Row size:

```text
48 bytes
```

2dfx records store world effects attached to map locations or objects.

Examples include:

```text
lights
coronas
glows
particles
map effects
```

The complete 48-byte row layout is not documented here.

## Interior table

The interior table is referenced from:

```text
0x330  count
0x334  table pointer
```

Row size:

```text
6 bytes
```

Row:

```text
0x00  1b  position in WRLD group
0x01  1b  WRLD group number
0x02  2b  undocumented
0x04  2b  interior Slave WRLD number
```

This table links subordinate WRLD files to interior loading data.

## Radar texture table

LCS uses radar texture references in the Master WRLD.

The table fields are:

```text
0x338  radar texture count
0x33C  radar texture-start table pointer
```

Radar textures are stored in CHK resources and streamed from IMG.

The radar texture count is tied to the subordinate world set.

Triggered WRLDs do not carry normal radar texture entries.

## Model resources

LVZ model resources use Leeds world-model structures rather than embedded standalone `.mdl` files.

A world model can contain:

```text
clump/frame/atomic-style structures
material rows
texture references
geometry header
tri-strip data
bounding data
scale values
translation values
render method data
```

World models are packed for streamed rendering.

Loose MDL and WRLD/LVZ model data share high-level structures but use different material and geometry layouts.

## Material data

WRLD/LVZ material rows are smaller than loose MDL material rows.

A world material row contains:

```text
texture ID
strip size or strip vertex count
UV multipliers
flags
optional bounding box
```

The exact row format depends on:

```text
game
platform
```

The material list appears directly before the compact strip data.

## Geometry data

WRLD/LVZ geometry is organized as triangle strips.

The first strip begins directly after the material list.

Each material record supplies the strip size or vertex count.

One documented compact world vertex row is:

```text
size: 10 bytes

0x00  2b  UV
0x02  2b  prelight/color
0x04  2b  X
0x06  2b  Y
0x08  2b  Z
```

Coordinates are signed 16-bit values.

Coordinate decoding:

```text
coord = signed_short / 32768.0 * scale
```

Where a translation term exists in the parent geometry/model data:

```text
coord = signed_short / 32768.0 * scale + translate
```

### Triangle strips

Triangle-strip reconstruction alternates winding:

```text
triangle 0: v0, v1, v2
triangle 1: v2, v1, v3
triangle 2: v2, v3, v4
...
```

Degenerate triangles are discarded when converting strips to triangle lists.

## Texture resources

World materials normally use texture IDs rather than texture names.

Texture lookup follows the world resource tables:

```text
material texture ID
    -> WRLD/LVZ resource table
    -> CHK/XTX texture resource
```

Relevant texture formats include:

```text
.chk
.xtx
```

Radar CHK files use the same Leeds relocation model as WRLD.

## Placement data

Placement data is stored in subordinate WRLDs and linked through Master WRLD group data.

One documented placement/scaling record is 80 bytes:

```text
0x00  2b   IPL/object ID
0x02  2b   resource ID
0x04  8b   local bounding sphere
0x0C  4b   alignment / undocumented
0x10  64b  matrix4x4
```

Object ID:

```text
object_id = raw_id & 0x7FFF
```

The high bit carries an additional flag.

The bounding sphere uses four half floats:

```text
X
Y
Z
radius
```

The matrix contains:

```text
orientation
rotation
scale
position
```

## Local and global coordinates

Subordinate WRLD transforms are local to the world group.

Final transform:

```text
world_matrix = master_group_matrix * local_matrix
```

For translation-only groups:

```text
world_position = group_offset + local_position
```

Rotation and scale require full matrix multiplication.

## Platform-specific material rows

### LCS PS2

Row size:

```text
22 bytes
```

Layout:

```text
0x00  2b  texture ID
0x02  2b  strip size/count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  12b bounding box, s16[6]
```

Strip decode:

```text
strip_size = raw_value & 0x7FFF
backface_culling = (raw_value & 0x8000) != 0
```

### VCS PS2

Row size:

```text
24 bytes
```

Layout:

```text
0x00  4b  packed strip value
0x04  2b  texture ID
0x06  2b  U multiplier, f16
0x08  2b  V multiplier, f16
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]
```

Strip decode:

```text
vertex_count = raw_value // 2
backface_culling = (raw_value & 1) != 0
```

### LCS PSP

Row size:

```text
10 or 24 bytes
```

The PSP material-list header controls which form is present.

Compact row:

```text
0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
```

Expanded row:

```text
0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]
```

### VCS PSP

Row size:

```text
24 bytes
```

Layout:

```text
0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]
```

## UV decoding

World UV data is packed more tightly than loose MDL UV data.

Stories world geometry uses:

```text
UV / 255.0
```

before applying the material multiplier.

Loose MDL commonly uses:

```text
UV / 128.0
```

Final world UV:

```text
U = decoded_U * material_U_multiplier
V = decoded_V * material_V_multiplier
```

## Prelight

Stories world prelight uses compact 16-bit color data.

The common Stories PS2 form is RGBA 5551:

```text
R 5 bits
G 5 bits
B 5 bits
A 1 bit
```

## LVZ and WRLD

LVZ and WRLD are the same world-resource family with different roles.

```text
LVZ
    Master WRLD
    shared resources
    world groups
    subordinate references
    interiors
    timeobjects
    2dfx
    radar references

WRLD
    subordinate world section
    local resources
    placement data
    local transforms
    linked Triggered WRLDs
```

A subordinate WRLD depends on the Master WRLD for global placement and shared resource lookup.

## LVZ and DTZ

LVZ and DTZ both use Leeds relocated resource structures but contain different classes of data.

### LVZ

```text
world streaming
world groups
models
textures
materials
geometry
placements
interiors
timeobjects
2dfx
subordinate WRLD references
```

### DTZ

```text
game data
IDE-style model metadata
handling data
weapon data
ped data
carcols data
timecyc data
water data
resource mapping
embedded runtime data
```

LVZ is world data.

DTZ is game-data and metadata storage.

## LVZ and IMG/DIR

IMG stores resource sectors.

DIR stores archive names and sector locations.

LVZ stores the world structure that references streamed resources.

```text
IMG   raw archived resources
DIR   filename + start sector + sector count
DTZ   game metadata/resource mapping
LVZ   Master WRLD
WRLD  subordinate world section
```

Changing an IMG entry does not change the world relationships stored in LVZ/WRLD.

## Related formats

```text
.anim   animation data
.at3    ATRAC audio
.cam    camera data
.chk    texture container
.col2   collision
.cut    cutscene data
.dtz    game-data container
.gxt    text database
.ifp    animation package
.img    resource archive
.dir    resource archive directory
.lvz    Master WRLD
.mdl    model data
.pss    video
.raw    audio data
.scm    script
.sdt    audio directory/data
.vb     audio data
.wrld   subordinate world data
.xtx    texture data
```

## Undocumented fields

The following fields remain unidentified or incomplete:

```text
complete Master WRLD header between 0x24 and 0x31F
complete world-group row layout
complete subordinate WRLD reference row layout
complete Triggered WRLD metadata
complete AREA WRLD metadata in VCS
2dfx 48-byte row layout
interior row field at +0x02
LCS PS2 material field at +0x08
VCS PS2 material field at +0x0A
LCS PSP material fields at +0x08 and +0x0A
VCS PSP material fields at +0x08 and +0x0A
complete PSP compact geometry variants
complete PS2 world render packet variants
```
