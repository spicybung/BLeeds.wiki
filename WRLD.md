# WRLD

**WRLD** is a Rockstar Leeds world-resource format used by **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, and **Manhunt 2**.

It stores streamed world data for map sections, including:

```text
models
textures
compact world geometry
object placement data
interior/world-group data
timeobject links
2dfx links
triggered world links
radar texture links, in some versions
```

WRLD is a Leeds world-resource format, not a RenderWare BSP file. It uses Leeds container headers, relocation tables, resource ID tables, compact geometry, and streamed world sections.

In the Stories games, WRLD data is split across a **Master WRLD** and many smaller subordinate WRLDs loaded from the IMG archive.

## Game and platform coverage

WRLD is used by the Rockstar Leeds engine for streamed world resources. The binary layout changes by game and platform.

| Game | Platform | WRLD/LVZ usage |
|---|---|---|
| Grand Theft Auto: Liberty City Stories | PSP | Master LVZ + subordinate WRLD streaming, compact PSP geometry/material records |
| Grand Theft Auto: Liberty City Stories | PS2 | Master LVZ + subordinate WRLD streaming, PS2 compact world geometry |
| Grand Theft Auto: Vice City Stories | PSP | Master LVZ + subordinate WRLD streaming, VCS PSP material and placement layouts |
| Grand Theft Auto: Vice City Stories | PS2 | Master LVZ + subordinate WRLD streaming, VCS PS2 material and placement layouts |
| Manhunt 2 | PSP | Leeds world/resource system with platform-specific geometry |
| Manhunt 2 | PS2 | Leeds world/resource system with platform-specific geometry |
| Manhunt 2 | PC | Leeds-derived world resources converted to PC-oriented layouts |
| Manhunt 2 | Wii | Leeds-derived world resources with Wii-specific geometry and packing |

LCS and VCS share the same high-level WRLD concepts, but their material records, geometry payloads, object metadata, and some Master/Slave tables differ.

PSP and PS2 geometry are not interchangeable. Material and vertex decoding depends on the game and platform.

## Binary conventions

Unless a structure states otherwise:

```text
1b   = 1 byte
2b   = 2 bytes
4b   = 4 bytes
6b   = 6 bytes
8b   = 8 bytes
12b  = 12 bytes
16b  = 16 bytes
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

Stories WRLD data is little-endian.

Most pointer-like fields are serialized as offsets relative to the loaded WRLD resource. The relocation table lists the locations of those pointer fields.

## Binary breakdown

```text
WRLD / LVZ
|
+-- 0x00  global container header               0x20 bytes
|   +-- signature
|   +-- WRLD type
|   +-- resource size
|   +-- relocation/FAT offset
|   +-- relocation/FAT offset copy
|   +-- relocation entry count
|   +-- IMG continuation field
|   +-- reserved
|
+-- 0x20  type-specific header
|   |
|   +-- Master WRLD / LVZ
|   |   +-- resource identification table
|   |   +-- WRLD group table
|   |   +-- subordinate WRLD references
|   |   +-- triggered WRLD references
|   |   +-- timeobject table
|   |   +-- 2dfx table
|   |   +-- interior table
|   |   +-- radar texture table, LCS
|   |
|   +-- Slave WRLD
|       +-- resource identification table
|       +-- placement section offsets
|       +-- linked Triggered WRLD table
|
+-- resource data
|   +-- model resources
|   +-- texture resources
|   +-- placement records
|   +-- compact geometry
|
+-- relocation/common FAT table
```

### Master WRLD layout

```text
0x000  global container header                 0x20
0x020  Master header begins
...
0x320  timeobject count
0x324  timeobject table pointer
0x328  2dfx count
0x32C  2dfx table pointer
0x330  interior-WRLD count
0x334  interior table pointer
0x338  radar texture count                     LCS
0x33C  radar texture-start table pointer       LCS
```

### Slave WRLD layout

```text
0x000  global container header                 0x20

0x020  resource identification table pointer
0x024  resource count                          u16
0x026  flags / type value                      u16
0x028  placement section offsets[8]            0x20 bytes
0x048  linked Triggered WRLD count             u16
0x04A  flags / type value                      u16
0x04C  linked Triggered WRLD table pointer     u32
```

## Resource hierarchy

The world stream is organized as:

```text
Master WRLD / LVZ
|
+-- shared resources
+-- world group definitions
+-- Slave WRLD references
|   |
|   +-- local resources
|   +-- placement records
|   +-- linked Triggered WRLDs
|
+-- Triggered WRLD references
+-- timeobjects
+-- 2dfx
+-- interiors
+-- radar resources, LCS
```

Resource lookup for a streamed section is:

```text
1. subordinate WRLD resource table
2. Master WRLD resource table
3. referenced shared texture/model resource
```

## Coordinate spaces

WRLD uses local streamed-section coordinates.

```text
object local matrix
    -> Slave WRLD/group space
    -> Master WRLD group transform
    -> world-space transform
```

The final transform is:

```text
world_matrix = group_matrix * local_matrix
```

If the group only contains translation:

```text
world_position = group_position + local_position
```

If the group contains rotation or scale, the complete matrix is required.

## Related formats

WRLD is closely related to several other Leeds formats:

```text
.lvz Master WRLD container
.wrld subordinate world section, streamed from IMG
.chk texture container used by WRLD/LVZ
.xtx texture data, inside CHK/DTZ-style containers
.mdl loose model container using related model structures
.dtz archive/container for game data and some embedded resources
.img/.dir resource archive and directory
```

The same engine concepts appear across these formats:

```text
local offsets
pointer relocation tables
resource ID tables
model/texture resources
clump/frame/atomic-style structures
compact tri-strip geometry
```

WRLD stores streamed world resources and placement data.

## WRLD types

WRLD types:

```text
Master WRLD
Slave WRLD
Triggered WRLD
AREA WRLD
```

### Master WRLD

The **Master WRLD** is the main world file for a level area. In GTA Stories, it normally has the `.lvz` extension.

The Master WRLD stores data shared by the subordinate WRLDs, including used resources, world-group information, interior loading information, timeobject links, 2dfx links, and tables pointing to subordinate WRLD files.

The Master WRLD also contains headers or references for subordinate world groups. These groups are used to position Slave WRLD contents in global map space.

A Master WRLD contains:

```text
container header
resource identification table
world group table
Slave WRLD group references
Triggered WRLD references
timeobject table
2dfx table
interior table
radar texture table, in LCS
common FAT / pointer relocation section
resource data
```

The Master WRLD supplies the group data required to place subordinate WRLD coordinates in global world space.

### Slave WRLD

A **Slave WRLD** is a subordinate streamed world section.

A Slave WRLD contains:

```text
additional models
additional textures
resource lookup table
object placement data
local coordinate transforms
links to Triggered WRLDs
common FAT / pointer relocation section
```

Slave WRLD placement data is normally relative to a local coordinate system. To calculate global world coordinates, the local transform from the Slave WRLD has to be combined with the world-group information stored in the Master WRLD.

If the same resource ID exists in both Master and Slave WRLD data, the subordinate resource is used for that streamed section.

### Triggered WRLD

A **Triggered WRLD** is a subordinate WRLD loaded only when a game trigger or world-state change requires it.

Triggered WRLD files store alternate map states such as:

```text
destroyed buildings
mission-changed objects
opened or closed structures
temporary world replacements
```

Triggered WRLD files contain models and textures, but less placement/world-group data than normal Slave WRLDs. The actual trigger relationship is stored by tables in the Master or Slave WRLD.

### AREA WRLD

**AREA WRLD** is used in **Vice City Stories**.

AREA WRLDs are VCS area-specific resource containers linked to the normal WRLD stream. They contains models and textures.

AREA belongs to the WRLD resource system.

## Container header

WRLD uses a Leeds container-style header. The global WRLD header is 32 bytes.

```text
0x00 4b signature
 "DLRW", which is "WRLD" reversed in little-endian order.

0x04 4b WRLD type
 Known values:
 1 = Master WRLD
 0 = subordinate WRLD

0x08 4b WRLD size

0x0C 4b offset/address of the global section
 This is the pointer relocation table / common FAT.

0x10 4b offset/address of the global section, repeated

0x14 4b number of offsets in the global section

0x18 4b continuation address in IMG
 Used by subordinate WRLD/CHK-style streamed resources.
 0 for the Master WRLD.

0x1C 4b unused
 0.
```

The `0x0C` and `0x10` fields point to the same global section. This section is used by the engine to relocate local file offsets into valid runtime pointers after the WRLD is loaded.

## Local offsets and pointer relocation

WRLD files are loaded into memory and then fixed up by the engine.

Most internal addresses should be understood as local offsets before relocation:

```text
local offset = offset from the beginning of the file/resource buffer
global pointer = runtime memory address after loading and relocation
```

The common FAT/global section stores offsets to fields that themselves contain pointers. During loading, the engine walks this table and converts those local offsets into usable runtime addresses.

This is the same general pointer-relocation idea used by other Leeds formats such as MDL, LVZ, DTZ, and CHK.

Because of this, many fields described as “addresses” in earlier documentation are are local offsets before relocation.

## Master WRLD header

The Master WRLD header starts after the 32-byte global container header.

Master WRLD header size:

```text
800 bytes
```

Fields:

```text
0x20 4b offset/address of the resource identification table
```

After this comes a loop/table for subordinate WRLD groups. Each row describes a WRLD group loaded from the IMG archive and gives the group transform or group offset used to position subordinate data.

Older notes describe the group loop as:

```text
4b offset/address of the array of Slave WRLD starts
4b WRLD group offset along X
```

This is the world-group reference table. It links subordinate WRLD files to their global placement basis.

Near the end of the 800-byte Master header are several important tables:

```text
0x320 4b number of timeobject rows
 One row is 4 bytes.

0x324 4b offset/address of the timeobject table

0x328 4b number of 2dfx rows
 One row is 48 bytes.

0x32C 4b offset/address of the 2dfx table

0x330 4b number of Slave WRLD files with interiors
 One row is 6 bytes.

0x334 4b offset/address of the interior loading table

0x338 4b number of radar-attached textures
 LCS only.

0x33C 4b offset/address of the radar texture-start table
 LCS only.
```

The Master WRLD also stores the total number of world resources for the level area. This includes the Master WRLD itself and subordinate WRLD resources.

Unused or alignment areas are filled with:

```text
AA AA AA AA ...
```

## Timeobject table

The timeobject table links map objects to time-based or state-based visibility behavior.

Row size:

```text
4 bytes
```

Row structure:

```text
0x00 2b trigger/state value
0x02 2b IPL/object ID
```

The trigger/state value controls the time or game-state condition associated with the object.

## 2dfx table

The 2dfx table stores world effect entries attached to map objects or positions.

Row size:

```text
48 bytes
```

The table is referenced from the Master WRLD header:

```text
count at 0x328
offset at 0x32C
```

2dfx entries store map effects such as lights, coronas, particles, glows, and related world effects.

## Interior loading table

The interior table links Slave WRLD files to interior loading information.

Row size:

```text
6 bytes
```

Row structure:

```text
0x00 1b position in the WRLD group
0x01 1b WRLD group number
0x02 2b unknown
0x04 2b interior Slave WRLD number
```

This table associates subordinate WRLD files with interior loading data.

The field at `0x02` is undocumented.

## Radar texture table

In **Liberty City Stories**, radar textures are linked through the Master WRLD/LVZ system.

Radar textures are stored in CHK containers and loaded from IMG by headers referenced from the Master WRLD.

In LCS, the number of radar texture entries is equal to the number of Slave WRLD files.

Triggered WRLD files do not normally have radar textures.

## Radar CHK header

Radar CHK files use a similar Leeds container header.

```text
0x00 4b signature
 "xet"

0x04 4b radar texture number
 Example: if this value is 45, the CHK contains radar45.

0x08 4b CHK size

0x0C 4b offset/address of the global section

0x10 4b offset/address of the global section, repeated

0x14 4b number of offsets in the global section

0x18 4b continuation address in IMG

0x1C 4b unused
 0.
```

CHK uses the same local-offset relocation idea as WRLD.

## Slave WRLD header

The Slave WRLD header starts after the 32-byte global container header.

Slave WRLD header size:

```text
48 bytes
```

Structure:

```text
0x20 4b offset/address of the resource identification table

0x24 2b number of resources in this WRLD

0x26 2b unknown
 0x12.

0x28 32b eight offsets/addresses to IPL or placement sections
 The last offset points to the end of the last table.

0x48 2b number of linked Triggered WRLD files

0x4A 2b flag/unknown
 0x12.

0x4C 4b offset/address of the linked Triggered WRLD table
```

The eight offsets at `0x28` are used to locate the internal placement/IPL-style sections. These sections describe placed models, transforms, local coordinates, and related map-object data.

## Linked Triggered WRLD table

Slave WRLDs can link to Triggered WRLD files.

Row size:

```text
4 bytes
```

Row structure:

```text
0x00 2b trigger/state value
0x02 2b linked Triggered or Slave WRLD number
```

The linked WRLD is loaded when the trigger/state value becomes active.

## Resource identification table

The resource identification table lets the engine resolve a resource ID into an offset inside the WRLD.

The row size depends on the WRLD type.

For a Master WRLD:

```text
4 bytes per row
```

For a subordinate WRLD:

```text
8 bytes per row
```

Master WRLD row:

```text
0x00 4b offset/address of resource
```

For Master WRLD rows, the resource ID is implied by the row index.

Subordinate WRLD row:

```text
0x00 4b resource ID
0x04 4b offset/address of resource
```

Subordinate rows carry explicit resource IDs because they participate in the level-wide resource namespace.

## Resource priority

When a resource exists in both the Master WRLD and a subordinate WRLD, the subordinate WRLD should be considered the local override for that section.

General lookup behavior:

```text
1. check local/subordinate WRLD resources
2. fall back to Master WRLD resources
3. use shared texture/model resources if referenced by ID
```

Shared resources are stored in the Master WRLD; section-specific resources are stored in subordinate WRLDs.

## Placement/IPL sections

Slave WRLDs contain placement sections comparable in purpose to IPL entries, but stored in a compact binary format.

The Slave WRLD header contains eight offsets to these sections:

```text
0x28 32b eight placement/IPL section offsets
```

The last offset acts as an end marker for the previous table.

These sections are used to place resources from the resource table into the world.

Placement records contain fields such as:

```text
IPL/object ID
resource ID
local bounding sphere
matrix transform
scale vectors
rotation
local position
```

## Jump table for model scaling and coordinates

Immediately after the Slave WRLD header is a jump table for model scaling and coordinate data.

Each entry is a 32-bit offset pointing into the internal binary placement/scaling table.

The last offset points to an `AAAAAAAA` technical/alignment sector.

This sector is used by the engine as an end marker for IPL-style loading.

## Model scaling and coordinate table

Row size:

```text
80 bytes
```

Row structure:

```text
0x00 2b IPL/object ID
 The high bit contains a flag.
 Use ID & 0x7FFF to get the real object ID.

0x02 2b resource ID

0x04 8b local bounding sphere
 4 half-floats:
 X, Y, Z, radius.

0x0C 4b alignment / unknown

0x10 64b matrix4x4
```

The matrix stores:

```text
position
rotation
scale
orientation vectors
```

The matrix is local to the WRLD/group context. To get a final world transform, combine it with the relevant Master WRLD group transform or group offset.

## Local and global coordinates

Slave WRLD object coordinates are not absolute world coordinates.

They are relative to a local WRLD group.

To calculate global coordinates:

```text
global transform = Master WRLD group transform * Slave WRLD local transform
```

If the group uses only translation, this reduces to adding the group offset. If rotation or scale is present, the full matrix multiplication is required.

## Model resources inside WRLD

WRLD model resources are related to MDL model data, but they are often stored in a more compact world-streaming form.

A WRLD model resource contains:

```text
clump-like data
frame data
atomic data
texture references
material rows
geometry header
tri-strip geometry
compact vertex rows
```

WRLD geometry uses a compact streaming layout and is not byte-identical to loose `.mdl` geometry.

## WRLD material list

WRLD material rows are more compact than loose MDL material rows.

Instead of texture names, WRLD normally stores texture IDs or hashes. These IDs resolve through the WRLD/LVZ resource system.

### PS2 WRLD material header

```text
0x00 2b number of materials
0x02 2b size of material section
```

### PSP WRLD material header

```text
0x00 4b number of materials
0x04 4b unknown float
 0 for LODs.
```

## LCS PS2 WRLD material row

Row size:

```text
22 bytes
```

Structure:

```text
0x00 2b texture ID

0x02 2b tri-strip size / vertex count
 Use value & 0x7FFF.
 The high bit is used as a backface-culling flag.

0x04 2b U multiplier
 Half-float.

0x06 2b V multiplier
 Half-float.

0x08 2b unknown / flags

0x0A 12b bounding box
 6 signed shorts:
 min X, min Y, min Z,
 max X, max Y, max Z
```

## VCS PS2 WRLD material row

Row size:

```text
24 bytes
```

Structure:

```text
0x00 4b tri-strip size / packed strip information
 Divide by 2 using integer division.
 If the original value leaves a remainder of 1,
 backface culling is enabled.

0x04 2b texture ID

0x06 2b U multiplier
 Half-float.

0x08 2b V multiplier
 Half-float.

0x0A 2b unknown / flags

0x0C 12b bounding box
 6 signed shorts:
 min X, min Y, min Z,
 max X, max Y, max Z
```

## LCS PSP WRLD material row

Row size:

```text
10 bytes or 24 bytes
```

The row length depends on the float in the PSP material header.

If the float is 0, rows can be 10 bytes.

If the float is not 0, rows can be 24 bytes.

Compact 10-byte structure:

```text
0x00 2b texture ID

0x02 2b vertex count / packed strip information
 Use value & 0x7FFF.
 The high bit is used as a backface-culling flag.

0x04 2b U multiplier
 Half-float.

0x06 2b V multiplier
 Half-float.

0x08 2b unknown / flags
```

Expanded 24-byte structure:

```text
0x00 2b texture ID

0x02 2b vertex count / packed strip information
 Use value & 0x7FFF.

0x04 2b U multiplier
 Half-float.

0x06 2b V multiplier
 Half-float.

0x08 2b unknown / flags

0x0A 2b unknown / flags

0x0C 12b bounding box
 6 signed shorts.
```

## VCS PSP WRLD material row

Row size:

```text
24 bytes
```

Structure:

```text
0x00 2b texture ID

0x02 2b vertex count / packed strip information
 Use value & 0x7FFF.
 The high bit is used as a backface-culling flag.

0x04 2b U multiplier
 Half-float.

0x06 2b V multiplier
 Half-float.

0x08 2b unknown / flags

0x0A 2b unknown / flags

0x0C 12b bounding box
 6 signed shorts.
```

## Bounding boxes

WRLD bounding boxes are stored as signed shorts.

They are decoded the same way as compact vertex coordinates:

```text
decoded = signed_short / 32768.0 * scale
```

Translation and group transforms are applied after coordinate decoding when required by the resource.

## WRLD geometry

WRLD geometry is stored as tri-strips.

The number of vertices in a tri-strip is stored in the material row or packed strip field.

The first tri-strip begins immediately after the material list.

Each following tri-strip begins after the previous strip ends.

In compact WRLD geometry, one vertex row is :

```text
10 bytes
```

10-byte vertex row:

```text
0x00 2b UV
0x02 2b vertex color / prelight
0x04 2b X coordinate
0x06 2b Y coordinate
0x08 2b Z coordinate
```

The coordinate values are signed shorts.

Typical coordinate decoding:

```text
coord = signed_short / 32768.0 * scale
```

UV and prelight decoding is platform- and resource-specific.

## UV coordinates

WRLD stores compact UV values.

WRLD/LVZ and loose MDL use different UV decode divisors.

Encoding:

```text
WRLD/LVZ UVs: divide by 255
loose MDL UVs: divide by 128
```

Material rows also include U and V multipliers, stored as half-floats.

Final UVs need to account for both the compact UV value and the material multiplier.

## Vertex prelight

Stories WRLD prelight uses compact RGBA 5551 data.

This is the same general color format used by Stories PS2 MDL prelight blocks.

Manhunt 2 uses different prelight storage on some model/world paths, including full BGRA bytes.

## Tri-strip winding and culling

Tri-strip material rows can store a backface-culling flag.

Encoding:

```text
LCS PS2 / PSP:
 high bit of strip count is culling flag
 real count = value & 0x7FFF

VCS PS2:
 packed strip value is divided by 2
 odd remainder indicates backface culling
```

Tri-strip decoding must account for alternating triangle winding.

Degenerate triangles may be present and should be skipped when reconstructing triangle lists.

## Texture resources

WRLD textures are stored as CHK/texture resources and referenced by ID.

WRLD material rows store texture IDs, hashes, or resource references rather than texture names.

Texture resolution requires the WRLD/LVZ resource identification table and the related CHK/XTX data.

## Platform-specific material summary

| Game / platform | WRLD material row |
|---|---:|
| LCS PS2 | 22 bytes |
| VCS PS2 | 24 bytes |
| LCS PSP | 10 or 24 bytes |
| VCS PSP | 24 bytes |

### LCS PS2

```text
0x00  u16  texture ID
0x02  u16  strip count/size + culling bit
0x04  f16  U multiplier
0x06  f16  V multiplier
0x08  u16  flags / undocumented
0x0A  s16[6] bounding box
```

### VCS PS2

```text
0x00  u32  packed strip size/count + culling bit
0x04  u16  texture ID
0x06  f16  U multiplier
0x08  f16  V multiplier
0x0A  u16  flags / undocumented
0x0C  s16[6] bounding box
```

### LCS PSP

Compact row:

```text
0x00  u16  texture ID
0x02  u16  strip vertex count + culling bit
0x04  f16  U multiplier
0x06  f16  V multiplier
0x08  u16  flags / undocumented
```

Expanded row adds:

```text
0x0A  u16    flags / undocumented
0x0C  s16[6] bounding box
```

### VCS PSP

```text
0x00  u16  texture ID
0x02  u16  strip vertex count + culling bit
0x04  f16  U multiplier
0x06  f16  V multiplier
0x08  u16  flags / undocumented
0x0A  u16  flags / undocumented
0x0C  s16[6] bounding box
```

## Relationship to MDL

WRLD and MDL use related Leeds structures but serve different purposes.

Loose `.mdl` files are model containers.

WRLD files are streamed world containers.

Shared concepts include:

```text
container headers
pointer relocation
clump/frame/atomic-style model structures
geometry headers
materials
tri-strips
compact vertices
texture references
```

Important differences:

```text
MDL stores standalone model resources.
WRLD stores streamed world resources and placement data.

MDL material rows can reference texture-list entries.
WRLD material rows use compact texture IDs/hashes.

MDL geometry can use PS2-style block sections.
WRLD geometry can use compact 10-byte vertex rows.

WRLD has world-group, placement, interior, trigger, and resource lookup tables.
MDL does not.
```

## Relationship to LVZ

`.lvz` is the Master WRLD container for a streamed level area.

The LVZ/Master WRLD provides:

```text
shared resources
subordinate WRLD references
world group transforms
interior information
timeobject information
2dfx information
radar texture links
global resource lookup
```

Slave WRLD files depend on the Master WRLD to resolve their final placement in the world.

## Relationship to IMG

WRLD files are streamed from IMG archives.

The global WRLD header contains a continuation field used for subordinate resources stored in IMG.

The Master WRLD/LVZ contains tables that allow the engine to find and load subordinate WRLD sections from the IMG archive.

The `.dir` archive index only identifies archive entries. WRLD/LVZ tables define how streamed sections relate to each other.

## Technical alignment sectors

WRLD data frequently contains technical alignment or end-marker sectors filled with:

```text
AA AA AA AA ...
```

These blocks are alignment or end-marker data.

When parsing WRLD files, these blocks are not models, textures, or placement rows.

## Known tools

Known tools include:

```text
GTA Stories IMG Tool(old)
GTA LCS Texture Editor(old)
```

```text
Stories WRLD Tool(old)
LCS IPL generator(old)
by Heromant
```

```text
GTA Stories Map Converter v1.0
Manhunt2 PS2 to PC Level Converter
by MAJEST1C_R3
```

## Related GTA Stories formats

```text
.anim
.at3
.cam
.chk
.xtx
.col2
.cut
.dtz
.ifp
.img
.dir
.irx
.gxt
.lvz
.mdl
.pss
.raw
.sdt
.scm
.vb
.wrld
```

## Undocumented fields

The following fields are not fully identified:

```text
Master WRLD group-table fields beyond the documented group reference/offset values
Master WRLD fields between the resource table pointer and the tables at 0x320
Slave WRLD field at 0x26
Slave WRLD field at 0x4A
interior table field at +0x02
LCS PS2 material field at +0x08
VCS PS2 material field at +0x0A
LCS PSP material fields at +0x08 and +0x0A
VCS PSP material fields at +0x08 and +0x0A
complete AREA WRLD header differences in VCS
complete Triggered WRLD type/header differences
complete Manhunt 2 WRLD platform layouts
```
