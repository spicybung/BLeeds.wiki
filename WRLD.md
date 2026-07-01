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

WRLD is loosely comparable to RenderWare’s **BSP/world** concept, but it is not a normal RenderWare BSP file. It is part of the Leeds engine resource system and uses its own container headers, local pointer tables, resource ID tables, compact geometry layouts, and streaming rules.

In the Stories games, WRLD data is usually split across a **Master WRLD** and many smaller subordinate WRLDs loaded from the IMG archive.

## Related formats

WRLD is closely related to several other Leeds formats:

```text
.lvz      Master WRLD container
.wrld     subordinate world section, usually streamed from IMG
.chk      texture container used by WRLD/LVZ
.xtx      texture data, usually inside CHK/DTZ-style containers
.mdl      loose model container using related model structures
.dtz      archive/container for game data and some embedded resources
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

WRLD should not be treated as simply “a map file” or “a model file”. It is a streamed world-resource container that can contain both resource definitions and placement information.

## WRLD types

The known WRLD types are:

```text
Master WRLD
Slave WRLD
Triggered WRLD
AREA WRLD
```

### Master WRLD

The **Master WRLD** is the main world file for a level area. In GTA Stories, it normally has the `.lvz` extension.

The Master WRLD stores data shared by the subordinate WRLDs, including commonly used resources, world-group information, interior loading information, timeobject links, 2dfx links, and tables pointing to subordinate WRLD files.

The Master WRLD also contains headers or references for subordinate world groups. These groups are used to position Slave WRLD contents in global map space.

A Master WRLD usually contains:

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

The Master WRLD is the anchor used to make sense of the subordinate WRLDs. Slave WRLD placement data is usually local to its group, and the Master WRLD provides the information needed to place those local coordinates in the full world.

### Slave WRLD

A **Slave WRLD** is a subordinate streamed world section.

A Slave WRLD usually contains:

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

If a resource exists in both the Master WRLD and a Slave WRLD, the Slave WRLD version should be treated as the more local/specific resource for that section.

### Triggered WRLD

A **Triggered WRLD** is a subordinate WRLD loaded only when a game trigger or world-state change requires it.

Triggered WRLD files are used for alternate map states, such as:

```text
destroyed buildings
mission-changed objects
opened or closed structures
temporary world replacements
```

Triggered WRLD files usually contain models and textures, but less placement/world-group data than normal Slave WRLDs. The actual trigger relationship is stored by tables in the Master or Slave WRLD.

### AREA WRLD

**AREA WRLD** appears in **Vice City Stories**.

AREA WRLDs are linked to normal WRLD data and appear to act as additional area-specific resource containers. They can contain models and textures and are part of the same streamed world-resource system.

AREA should be treated as a WRLD-related type, not as a completely separate format.

## Container header

WRLD uses a Leeds container-style header. The global WRLD header is 32 bytes.

```text
0x00  4b  signature
          Usually "DLRW", which is "WRLD" reversed in little-endian order.

0x04  4b  WRLD type
          Known values:
          1 = Master WRLD
          0 = subordinate WRLD

0x08  4b  WRLD size

0x0C  4b  offset/address of the global section
          This is the pointer relocation table / common FAT.

0x10  4b  offset/address of the global section, repeated

0x14  4b  number of offsets in the global section

0x18  4b  continuation address in IMG
          Used by subordinate WRLD/CHK-style streamed resources.
          Usually 0 for the Master WRLD.

0x1C  4b  unused
          Usually 0.
```

The `0x0C` and `0x10` fields usually point to the same global section. This section is used by the engine to relocate local file offsets into valid runtime pointers after the WRLD is loaded.

## Local offsets and pointer relocation

WRLD files are loaded into memory and then fixed up by the engine.

Most internal addresses should be understood as local offsets before relocation:

```text
local offset = offset from the beginning of the file/resource buffer
global pointer = runtime memory address after loading and relocation
```

The common FAT/global section stores offsets to fields that themselves contain pointers. During loading, the engine walks this table and converts those local offsets into usable runtime addresses.

This is the same general pointer-relocation idea used by other Leeds formats such as MDL, LVZ, DTZ, and CHK.

Because of this, many fields described as “addresses” in older documentation are more accurately described as local offsets before relocation.

## Master WRLD header

The Master WRLD header starts after the 32-byte global container header.

Known Master WRLD header size:

```text
800 bytes
```

Important fields:

```text
0x20  4b  offset/address of the resource identification table
```

After this comes a loop/table for subordinate WRLD groups. Each row describes a WRLD group loaded from the IMG archive and gives the group transform or group offset used to position subordinate data.

Older notes describe the group loop as:

```text
4b  offset/address of the array of Slave WRLD starts
4b  WRLD group offset along X
```

This should be understood as a world-group reference table. It links subordinate WRLD files to their global placement basis.

Near the end of the 800-byte Master header are several important tables:

```text
0x320  4b  number of timeobject rows
            One row is 4 bytes.

0x324  4b  offset/address of the timeobject table

0x328  4b  number of 2dfx rows
            One row is 48 bytes.

0x32C  4b  offset/address of the 2dfx table

0x330  4b  number of Slave WRLD files with interiors
            One row is 6 bytes.

0x334  4b  offset/address of the interior loading table

0x338  4b  number of radar-attached textures
            LCS only.

0x33C  4b  offset/address of the radar texture-start table
            LCS only.
```

The Master WRLD also stores the total number of world resources for the level area. This includes the Master WRLD itself and subordinate WRLD resources.

Unused or alignment areas are commonly filled with:

```text
AA AA AA AA ...
```

## Timeobject table

The timeobject table links map objects to time-based or state-based visibility behavior.

Known row size:

```text
4 bytes
```

Known row structure:

```text
0x00  2b  trigger/state value
0x02  2b  IPL/object ID
```

The exact meaning of the trigger/state value depends on the game and table context. It can be used for time-of-day behavior or game-process state.

## 2dfx table

The 2dfx table stores world effect entries attached to map objects or positions.

Known row size:

```text
48 bytes
```

The table is referenced from the Master WRLD header:

```text
count  at 0x328
offset at 0x32C
```

2dfx entries are not normal collision or mesh geometry. They represent effects such as lights, glows, particles, corona-style effects, and other map-attached visual helpers.

## Interior loading table

The interior table links Slave WRLD files to interior loading information.

Known row size:

```text
6 bytes
```

Known row structure:

```text
0x00  1b  position in the WRLD group
0x01  1b  WRLD group number
0x02  2b  unknown
0x04  2b  interior Slave WRLD number
```

This table allows the game to associate an interior state or interior number with a subordinate WRLD.

The exact interpretation of the unknown field is still not fully confirmed.

## Radar texture table

In **Liberty City Stories**, radar textures are linked through the Master WRLD/LVZ system.

Radar textures are stored in CHK containers and loaded from IMG by headers referenced from the Master WRLD.

In LCS, the number of radar texture entries is usually equal to the number of Slave WRLD files.

Triggered WRLD files do not normally have radar textures.

## Radar CHK header

Radar CHK files use a similar Leeds container header.

```text
0x00  4b  signature
          Usually "xet"

0x04  4b  radar texture number
          Example: if this value is 45, the CHK contains radar45.

0x08  4b  CHK size

0x0C  4b  offset/address of the global section

0x10  4b  offset/address of the global section, repeated

0x14  4b  number of offsets in the global section

0x18  4b  continuation address in IMG

0x1C  4b  unused
          Usually 0.
```

CHK uses the same local-offset relocation idea as WRLD.

## Slave WRLD header

The Slave WRLD header starts after the 32-byte global container header.

Known Slave WRLD header size:

```text
48 bytes
```

Known structure:

```text
0x20  4b  offset/address of the resource identification table

0x24  2b  number of resources in this WRLD

0x26  2b  unknown
          Usually 0x12.

0x28  32b  eight offsets/addresses to IPL or placement sections
           The last offset points to the end of the last table.

0x48  2b  number of linked Triggered WRLD files

0x4A  2b  flag/unknown
          Usually 0x12.

0x4C  4b  offset/address of the linked Triggered WRLD table
```

The eight offsets at `0x28` are used to locate the internal placement/IPL-style sections. These sections describe placed models, transforms, local coordinates, and related map-object data.

## Linked Triggered WRLD table

Slave WRLDs can link to Triggered WRLD files.

Known row size:

```text
4 bytes
```

Known row structure:

```text
0x00  2b  trigger/state value
0x02  2b  linked Triggered or Slave WRLD number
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
0x00  4b  offset/address of resource
```

For Master WRLD rows, the resource ID is usually implied by the row index.

Subordinate WRLD row:

```text
0x00  4b  resource ID
0x04  4b  offset/address of resource
```

This difference matters because subordinate WRLDs need to map local resource IDs back into the level’s shared resource namespace.

## Resource priority

When a resource exists in both the Master WRLD and a subordinate WRLD, the subordinate WRLD should be considered the local override for that section.

General lookup behavior:

```text
1. check local/subordinate WRLD resources
2. fall back to Master WRLD resources
3. use shared texture/model resources if referenced by ID
```

This allows common resources to live in the Master WRLD while section-specific resources remain in the streamed Slave WRLD.

## Placement/IPL sections

Slave WRLDs contain placement sections comparable in purpose to IPL entries, but stored in a compact binary format.

The Slave WRLD header contains eight offsets to these sections:

```text
0x28  32b  eight placement/IPL section offsets
```

The last offset acts as an end marker for the previous table.

These sections are used to place resources from the resource table into the world.

Placement data can include:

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

The last offset usually points to an `AAAAAAAA` technical/alignment sector.

This sector is used by the engine as an end marker for IPL-style loading.

## Model scaling and coordinate table

Known row size:

```text
80 bytes
```

Known row structure:

```text
0x00  2b   IPL/object ID
            The high bit may contain a flag.
            Use ID & 0x7FFF to get the real object ID.

0x02  2b   resource ID

0x04  8b   local bounding sphere
            Usually 4 half-floats:
            X, Y, Z, radius.

0x0C  4b   alignment / unknown

0x10  64b  matrix4x4
```

The matrix stores the object transform.

It can represent:

```text
position
rotation
scale
orientation vectors
```

The matrix is local to the WRLD/group context. To get a final world transform, combine it with the relevant Master WRLD group transform or group offset.

## Local and global coordinates

Slave WRLD object coordinates are usually not absolute world coordinates.

They are relative to a local WRLD group.

To calculate global coordinates:

```text
global transform = Master WRLD group transform * Slave WRLD local transform
```

In simpler cases, this may behave like adding a group offset to a local position.

In more complete cases, the matrix basis must be preserved because scale and rotation can also be encoded in the transform.

## Model resources inside WRLD

WRLD model resources are related to MDL model data, but they are often stored in a more compact world-streaming form.

A WRLD model resource may contain:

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

WRLD geometry is optimized for streamed world rendering. It is not always byte-identical to a loose `.mdl` model, even though many high-level concepts are shared.

## WRLD material list

WRLD material rows are more compact than loose MDL material rows.

Instead of texture names, WRLD normally stores texture IDs or hashes. These IDs resolve through the WRLD/LVZ resource system.

### PS2 WRLD material header

```text
0x00  2b  number of materials
0x02  2b  size of material section
```

### PSP WRLD material header

```text
0x00  4b  number of materials
0x04  4b  unknown float
          Usually 0 for LODs.
```

## LCS PS2 WRLD material row

Known row size:

```text
22 bytes
```

Structure:

```text
0x00  2b  texture ID

0x02  2b  tri-strip size / vertex count
          Use value & 0x7FFF.
          The high bit is used as a backface-culling flag.

0x04  2b  U multiplier
          Half-float.

0x06  2b  V multiplier
          Half-float.

0x08  2b  unknown / flags

0x0A  12b  bounding box
           6 signed shorts:
           min X, min Y, min Z,
           max X, max Y, max Z
```

## VCS PS2 WRLD material row

Known row size:

```text
24 bytes
```

Structure:

```text
0x00  4b  tri-strip size / packed strip information
          Divide by 2 using integer division.
          If the original value leaves a remainder of 1,
          backface culling is enabled.

0x04  2b  texture ID

0x06  2b  U multiplier
          Half-float.

0x08  2b  V multiplier
          Half-float.

0x0A  2b  unknown / flags

0x0C  12b  bounding box
           6 signed shorts:
           min X, min Y, min Z,
           max X, max Y, max Z
```

## LCS PSP WRLD material row

Known row size:

```text
10 bytes or 24 bytes
```

The row length depends on the float in the PSP material header.

If the float is 0, rows can be 10 bytes.

If the float is not 0, rows can be 24 bytes.

Compact 10-byte structure:

```text
0x00  2b  texture ID

0x02  2b  vertex count / packed strip information
          Use value & 0x7FFF.
          The high bit is used as a backface-culling flag.

0x04  2b  U multiplier
          Half-float.

0x06  2b  V multiplier
          Half-float.

0x08  2b  unknown / flags
```

Expanded 24-byte structure:

```text
0x00  2b  texture ID

0x02  2b  vertex count / packed strip information
          Use value & 0x7FFF.

0x04  2b  U multiplier
          Half-float.

0x06  2b  V multiplier
          Half-float.

0x08  2b  unknown / flags

0x0A  2b  unknown / flags

0x0C  12b  bounding box
           6 signed shorts.
```

## VCS PSP WRLD material row

Known row size:

```text
24 bytes
```

Structure:

```text
0x00  2b  texture ID

0x02  2b  vertex count / packed strip information
          Use value & 0x7FFF.
          The high bit is used as a backface-culling flag.

0x04  2b  U multiplier
          Half-float.

0x06  2b  V multiplier
          Half-float.

0x08  2b  unknown / flags

0x0A  2b  unknown / flags

0x0C  12b  bounding box
           6 signed shorts.
```

## Bounding boxes

WRLD bounding boxes are stored as signed shorts.

They are decoded the same way as compact vertex coordinates:

```text
decoded = signed_short / 32768.0 * scale
```

For full model-space coordinates, translation or group transforms may also need to be applied.

## WRLD geometry

WRLD geometry is stored as tri-strips.

The number of vertices in a tri-strip is stored in the material row or packed strip field.

The first tri-strip begins immediately after the material list.

Each following tri-strip begins after the previous strip ends.

In compact WRLD geometry, one vertex row is commonly:

```text
10 bytes
```

Known 10-byte vertex row:

```text
0x00  2b  UV
0x02  2b  vertex color / prelight
0x04  2b  X coordinate
0x06  2b  Y coordinate
0x08  2b  Z coordinate
```

The coordinate values are signed shorts.

Typical coordinate decoding:

```text
coord = signed_short / 32768.0 * scale
```

UV and prelight decoding follows the same general rules as PS2 MDL/WRLD data, but the exact interpretation depends on platform and resource type.

## UV coordinates

WRLD UVs are compact.

For WRLD/LVZ resources, UV values are usually decoded differently from loose MDL UVs.

Known behavior:

```text
WRLD/LVZ UVs: divide by 255
loose MDL UVs: divide by 128
```

Material rows also include U and V multipliers, stored as half-floats.

Final UVs need to account for both the compact UV value and the material multiplier.

## Vertex prelight

Stories WRLD prelight is usually stored in compact RGBA 5551-style data.

This is the same general color format used by Stories PS2 MDL prelight blocks.

For Manhunt 2, prelight handling can differ. Manhunt 2 MDL data may use full BGRA bytes instead of Stories-style 5551 color.

## Tri-strip winding and culling

Tri-strip material rows can store a backface-culling flag.

Known behavior:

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

WRLD textures are usually stored as CHK/texture resources and referenced by ID.

The WRLD material rows generally do not store texture names directly. They store texture IDs, hashes, or resource references.

Texture resolution requires the WRLD/LVZ resource identification table and the related CHK/XTX data.

## Relationship to MDL

WRLD and MDL share many Leeds engine concepts, but they are not the same thing.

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
MDL usually stores standalone model resources.
WRLD stores streamed world resources and placement data.

MDL material rows can reference texture-list entries.
WRLD material rows usually use compact texture IDs/hashes.

MDL geometry can use PS2-style block sections.
WRLD geometry can use compact 10-byte vertex rows.

WRLD has world-group, placement, interior, trigger, and resource lookup tables.
MDL does not.
```

## Relationship to LVZ

`.lvz` is the Master WRLD file.

It is not a separate unrelated format. It is the master world container for a streamed level area.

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

The external `.dir` is not enough to understand world streaming by itself. The Leeds engine uses WRLD/LVZ tables to resolve how streamed world sections relate to each other.

## Technical alignment sectors

WRLD data frequently contains technical alignment or end-marker sectors filled with:

```text
AA AA AA AA ...
```

These are not normal resource data.

They are used for alignment, table termination, or engine loading behavior.

When parsing WRLD files, these blocks should not be mistaken for models, textures, or placement rows.

## Known tools

Known tools historically associated with WRLD/LVZ research include:

```text
GTA Stories IMG Tool
GTA LCS Texture Editor
by HackMan128
```

```text
Stories WRLD Tool
LCS IPL generator
by Heromant
```

```text
GTA Stories Map Converter v1.0
Manhunt2 PS2 to PC Level Converter
by MAJEST1C_R3
```

These tools were important for early research, but the format should now be documented directly rather than only described through old tool behavior.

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
