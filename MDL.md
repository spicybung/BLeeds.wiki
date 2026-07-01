# MDL

**MDL** is Rockstar Leeds’ internal model format for the GTA Stories engine family. It is used by **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, **Grand Theft Auto: Chinatown Wars**, and **Manhunt 2**. The name overlaps with several unrelated “MDL” formats used by other games, so this page only describes the Leeds-engine format.

MDL is not a portable replacement for RenderWare DFF. It is a platform-bound runtime format. The PSP, PS2, PC, and Wii variants are related, but their geometry storage, vertex packing, material rows, and sometimes frame/bone metadata differ.

---

## Contents

1. [Overview](#overview)
2. [Known model classes](#known-model-classes)
3. [Container header](#container-header)
4. [Top-level MDL header](#top-level-mdl-header)
5. [Clump](#clump)
6. [Frame list and hierarchy](#frame-list-and-hierarchy)
7. [Texture list](#texture-list)
8. [Geometry header](#geometry-header)
9. [Atomic](#atomic)
10. [Materials](#materials)
11. [PS2 geometry streams](#ps2-geometry-streams)
12. [WRLD/LVZ geometry](#wrldlvz-geometry)
13. [Skinning and animation notes](#skinning-and-animation-notes)
14. [Vehicle notes](#vehicle-notes)
15. [Manhunt 2 MDL](#manhunt-2-mdl)
16. [Open questions](#open-questions)
17. [Related formats and tools](#related-formats-and-tools)

---

## Overview

An MDL file is normally made from:

- a small dump-container header;
- a top-level model header;
- one or more Clumps;
- a frame hierarchy;
- one or more Atomics;
- one or more geometry sections;
- material rows;
- texture references;
- platform-specific vertex/strip data;
- optional collision or bone/skin data depending on the model type.

The format is pointer-heavy. Many fields are stored as local offsets or local pointers in the file. At load time the game relocates them using the pointer reallocation table in the container header.

A practical importer should not treat MDL like DFF with different section IDs. MDL borrows some RenderWare-like ideas, such as Clumps, Frames, Atomics, Materials, tri-strips, and skinned geometry, but the layout is Leeds-specific.

The most important first step is detecting the model class:

```text
simple object
vehicle
ped
cutscene ped
cutscene object
embedded WRLD/LVZ model
Manhunt 2 model
```

A wrong class guess can make a valid file look corrupt. Ped models, cutscene models, and vehicles can all contain Clumps and Atomics, but their top-level headers and frame metadata are different.

---

## Known model classes

### Simple object MDL

Simple object MDLs usually contain an array of pointers to Atomics. The number of Atomics is usually known from the IDE entry rather than being fully self-describing in the MDL header.

Typical use:

```text
map objects
props
static world models
some non-skinned extras
```

Simple objects normally do not use bone IDs. Frame bone fields are usually `-1` or unused, depending on platform/version.

### Vehicle MDL

Vehicle MDLs contain a Clump, optional extras, and material-pointer arrays used for primary and secondary car-colour remapping.

Vehicle extras are important: they are loaded separately and do not behave like normal Atomics attached to the main Clump. A reader should not assume every visible part is present in the Clump-Atomic cycle.

Typical use:

```text
cars
bikes
boats
vehicle extras
breakable or detachable vehicle parts
```

### Ped MDL

Ped MDLs contain collision and a Clump pointer at the top level.

Typical top-level structure:

```text
0x00  4 bytes  pointer to collision data, usually embedded
0x04  4 bytes  pointer to Clump
```

Ped models are skinned. Their geometry can include skinning blocks, inverse bone matrices, bone parameters, and frame bone IDs.

### Cutscene ped / cutscene object MDL

Cutscene peds and some cutscene objects use a different header style. The old wiki description lists this as a 16-byte Clump-like top-level structure.

Cutscene models should be treated carefully because they can share some ped-like skinning behaviour without matching the normal ped header exactly.

### WRLD/LVZ embedded model

MDL-like geometry can be embedded in WRLD/LVZ/DTZ containers. The material rows and geometry packing can differ from standalone MDL even when the renderer concepts are similar.

For importer purposes:

```text
standalone MDL geometry != WRLD/LVZ geometry
```

The UV divisor, material row layout, and vertex row layout can differ.

### Manhunt 2 MDL

Manhunt 2 uses a related Leeds-engine model format. On PS2 and PSP, files may use the `.DFF` extension even though they are not normal GTA III/VC/SA RenderWare DFF files.

---

## Container header

The dump-container header begins the file.

```text
0x00  4 bytes  signature, usually "ldm"
0x04  4 bytes  zero
0x08  4 bytes  size of the MDL dump-container
0x0C  4 bytes  size of the data inside the MDL container
0x10  4 bytes  pointer to the pointer reallocation table
0x14  4 bytes  number of pointers in the pointer reallocation table
0x18  4 bytes  pointer to the methods table
0x1C  2 bytes  number of pointers in methods-table section 1
0x1E  2 bytes  number of pointers in methods-table section 2
```

The pointer reallocation table contains the locations of pointer fields. The loader uses this table to convert file-local pointers into absolute runtime pointers.

The methods table has two known sections:

```text
section 1  virtual methods, mainly used by DTZ
section 2  rendering methods, present in MDL and DTZ
```

The rendering-method entries point toward Atomic-related renderer fields. These method IDs are one reason Atomics should be parsed before making assumptions about how a geometry section should be drawn.

---

## Top-level MDL header

The top-level MDL header depends on the model class.

### Simple object header

```text
0x00  X bytes  array of pointers to model Atomics
```

The number of entries is normally defined by the model IDE data.

### Vehicle header, LCS

```text
0x00  4 bytes   pointer to Clump
0x04  4 bytes   number of extras
0x08  4 bytes   pointer to an array of pointers to extra model Atomics
0x0C  100 bytes 25 pointers to materials recolored by primary colour
0x70  100 bytes 25 pointers to materials recolored by secondary colour
```

### Vehicle header, VCS

```text
0x00  4 bytes   pointer to Clump
0x04  4 bytes   number of extras
0x08  4 bytes   pointer to an array of pointers to extra model Atomics
0x0C  120 bytes 30 pointers to materials recolored by primary colour
0x84  100 bytes 25 pointers to materials recolored by secondary colour
```

### Ped header

```text
0x00  4 bytes  pointer to collision data, usually embedded
0x04  4 bytes  pointer to Clump
```

### Cutscene ped / object header

```text
0x00  16 bytes  Clump-like top-level data
```

The exact meaning of each field should be verified per game and platform.

---

## Clump

A Clump owns a frame hierarchy and participates in the Atomic list.

```text
0x00  4 bytes  section ID
0x04  4 bytes  pointer/jump to the main frame, also called Root Frame

Clump-Atomic cycle:
0x08  4 bytes  pointer to first Atomic's Clump-cycle node
0x0C  4 bytes  pointer to last Atomic's Clump-cycle node
```

If the Clump has no Atomics, the first and last cycle pointers point back to the Clump-cycle node itself.

The Clump-Atomic cycle is not the same as the Frame-Atomic cycle. Both must be respected:

```text
Clump-Atomic cycle  all Atomics belonging to the Clump
Frame-Atomic cycle  Atomics attached to a particular Frame
```

Vehicle extras are a special case. They are loaded separately and do not necessarily participate in the main model Clump cycle.

---

## Frame list and hierarchy

Frames form the transform hierarchy. Atomics attach geometry to Frames.

There are two known GTA Stories frame layouts. LCS PS2 has one layout; LCS PSP, VCS PSP, and VCS PS2 use the other known layout.

### LCS PS2 Frame layout

```text
0x00  4 bytes   section type
0x04  4 bytes   offset/pointer to parent Frame

Frame-Atomic cycle:
0x08  4 bytes   pointer to first Atomic's Frame-cycle node
0x0C  4 bytes   pointer to last Atomic's Frame-cycle node

0x10  64 bytes  local transform matrix, relative to parent Frame
0x50  64 bytes  global/display transform matrix
0x90  4 bytes   pointer to child Frame
0x94  4 bytes   pointer to sibling Frame
0x98  4 bytes   pointer to root Frame
0x9C  4 bytes   bone ID
0xA0  4 bytes   pointer to bone parameters
0xA4  4 bytes   pointer to frame name
0xA8  4 bytes   model information-node ID, mainly vehicles
```

### LCS PSP, VCS PSP, and VCS PS2 Frame layout

```text
0x00  4 bytes   section type
0x04  4 bytes   offset/pointer to parent Frame

Frame-Atomic cycle:
0x08  4 bytes   pointer to first Atomic's Frame-cycle node
0x0C  4 bytes   pointer to last Atomic's Frame-cycle node

0x10  64 bytes  local transform matrix, relative to parent Frame
0x50  64 bytes  global/display transform matrix
0x90  4 bytes   pointer to child Frame
0x94  4 bytes   pointer to sibling Frame
0x98  4 bytes   pointer to root Frame
0x9C  4 bytes   alignment / unused
0xA0  4 bytes   bone ID in LCS ped/cutscene models; unused or zero in VCS
0xA4  4 bytes   pointer to bone parameters
0xA8  4 bytes   pointer to frame name
0xAC  4 bytes   model information-node ID, mainly vehicles
```

### Matrix notes

Each Frame contains two 4x4 matrices:

```text
local matrix   transform relative to parent Frame
global matrix  display/global transform for the Frame or attached geometry
```

For static objects and vehicles, both matrices can be meaningful.

For LCS skinned peds, the second matrix is often identity or otherwise not useful as a simple bind-pose world matrix. A correct ped importer should not blindly use this matrix as the final bone transform.

The practical rule is:

```text
object/vehicle import:
    local/global frame matrices are usually enough for placement

ped/cutscene import:
    derive the displayed skeleton from the hierarchy and skin data;
    do not assume the second matrix alone is the bind pose
```

This distinction is one of the reasons some early importers showed ped meshes detached from armatures, spider-long limbs, wrong leg attachment, or pieces moving in a different space than the bones.

---

## Texture list

Known layout:

```text
0x00  4 bytes  section type
0x04  4 bytes  zero
0x08  4 bytes  one
0x0C  4 bytes  pointer to Clump:TextureList:String
0x10  4 bytes  number of textures
0x14  4 bytes  number of textures, repeated
0x18  4 bytes  pointer to inverse bone-matrix table
0x1C  4 bytes  alignment, often AAAAAAAA
```

The inverse bone-matrix table is important for skinned ped/cutscene models. Static models may not need it.

Texture indices in standalone MDL material rows usually refer into this texture list. WRLD/LVZ material rows can instead store texture IDs or hashes.

---

## Geometry header

Known layout:

```text
0x00  4 bytes float  bounding sphere X
0x04  4 bytes float  bounding sphere Y
0x08  4 bytes float  bounding sphere Z
0x0C  4 bytes float  bounding sphere radius

0x10  4 bytes        packed model size + material count
                    lower 12 bits: material count
                    upper 20 bits: model size

0x14  4 bytes        vertex-parameter flags

0x18  2 bytes        total vertex count
0x1A  2 bytes        offset to first tri-strip

0x1C  12 bytes       bounding box as 6 signed shorts:
                    MinX, MinY, MinZ, MaxX, MaxY, MaxZ

0x28  4 bytes float  ScaleFactorX
0x2C  4 bytes float  ScaleFactorY
0x30  4 bytes float  ScaleFactorZ
0x34  4 bytes float  TranslateFactorX
0x38  4 bytes float  TranslateFactorY
0x3C  4 bytes float  TranslateFactorZ
```

The packed size/material field is commonly decoded as:

```text
material_count = value & 0xFFF
model_size     = value >> 12
```

Coordinate decoding uses the scale and translation factors:

```text
decoded_x = signed_short_x / 32768.0 * ScaleFactorX + TranslateFactorX
decoded_y = signed_short_y / 32768.0 * ScaleFactorY + TranslateFactorY
decoded_z = signed_short_z / 32768.0 * ScaleFactorZ + TranslateFactorZ
```

The bounding box uses the same coordinate decoding rules as geometry vertices.

The vertex-parameter flags determine which vertex blocks are present. Known payload types include:

```text
positions
UVs
prelight / vertex colour
normals
skinning
```

---

## Atomic

Atomics bind geometry to Frames and Clumps.

```text
0x00  4 bytes  section type
0x04  4 bytes  pointer to parent Frame

Frame-Atomic cycle:
0x08  4 bytes  pointer to next Atomic's Frame-cycle node
0x0C  4 bytes  pointer to previous Atomic's Frame-cycle node

0x10  4 bytes  unknown / may contain any value
0x14  4 bytes  offset/pointer to geometry
0x18  4 bytes  offset/pointer to Clump

Clump-Atomic cycle:
0x1C  4 bytes  pointer to next Atomic's Clump-cycle node
0x20  4 bytes  pointer to previous Atomic's Clump-cycle node

0x24  4 bytes  rendering method ID
0x28  2 bytes  IDE ID, usually -1 in file and set by the engine
0x2A  2 bytes  breakable/detachable vehicle-part parameters
0x2C  4 bytes  pointer to bone parameters, used by peds/cutscene objects
0x30  4 bytes  unknown / may contain any value
```

For Frame-Atomic cycle fields:

```text
if last Atomic attached to a Frame:
    next points back to the Frame's Frame-cycle node

if first Atomic attached to a Frame:
    previous points back to the Frame's Frame-cycle node
```

For Clump-Atomic cycle fields:

```text
if last Atomic in the Clump:
    next points back to the Clump's Clump-cycle node

if first Atomic in the Clump:
    previous points back to the Clump's Clump-cycle node

if not attached to a Clump:
    fields may be zero
```

---

## Materials

### Standalone MDL material row

Known row:

```text
0x00  12 bytes  point3 X/Y/Z, unused
0x0C  4 bytes   U multiplier
0x10  4 bytes   V multiplier
0x14  4 bytes   material colour, unused
0x18  4 bytes   jump to beginning of tri-strips, relative to geometry section
0x1C  2 bytes   number of tri-strips in this material
0x1E  2 bytes   texture index from TextureList
```

The material tells the importer where the tri-strip group starts and which texture entry to use.

### WRLD/LVZ material rows

WRLD/LVZ material rows are compressed for faster reading and lower memory use. They often store texture IDs or hashes rather than full texture names.

#### PS2 WRLD material-list header

```text
0x00  2 bytes  number of materials
0x02  2 bytes  size of the material section
```

#### PSP WRLD material-list header

```text
0x00  4 bytes int    number of materials
0x04  4 bytes float  unknown; often 0 for LODs
```

#### LCS PS2 WRLD material row, 22 bytes

```text
0x00  2 bytes int          texture ID
0x02  2 bytes int          tri-strip size / vertex count with backface flag in high bit
0x04  2 bytes half-float   U multiplier
0x06  2 bytes half-float   V multiplier
0x08  2 bytes              unknown, possibly flags
0x0A  12 bytes             bounding box, 6 signed shorts
```

The strip-size field should be masked:

```text
strip_count = field & 0x7FFF
backface_culling = (field & 0x8000) != 0
```

#### VCS PS2 WRLD material row, 24 bytes

```text
0x00  4 bytes int          tri-strip size and backface flag
0x04  2 bytes int          texture ID
0x06  2 bytes half-float   U multiplier
0x08  2 bytes half-float   V multiplier
0x0A  2 bytes              unknown, possibly flags
0x0C  12 bytes             bounding box, 6 signed shorts
```

The VCS PS2 size field is interpreted differently:

```text
vertex_count = strip_size_field // 2
backface_culling = (strip_size_field % 2) == 1
```

#### LCS PSP WRLD material row, 10 or 24 bytes

The row can be 10 or 24 bytes. The float in the PSP WRLD header is used to decide whether the extended data exists.

Base 10-byte row:

```text
0x00  2 bytes int          texture ID
0x02  2 bytes int          vertex count with backface flag in high bit
0x04  2 bytes half-float   U multiplier
0x06  2 bytes half-float   V multiplier
0x08  2 bytes              unknown, possibly flags
```

Extended 24-byte row:

```text
0x00  2 bytes int          texture ID
0x02  2 bytes int          vertex count with backface flag in high bit
0x04  2 bytes half-float   U multiplier
0x06  2 bytes half-float   V multiplier
0x08  2 bytes              unknown, possibly flags
0x0A  2 bytes              unknown, possibly flags
0x0C  12 bytes             bounding box, 6 signed shorts
```

#### VCS PSP WRLD material row, 24 bytes

```text
0x00  2 bytes int          texture ID
0x02  2 bytes int          vertex count with backface flag in high bit
0x04  2 bytes half-float   U multiplier
0x06  2 bytes half-float   V multiplier
0x08  2 bytes              unknown, possibly flags
0x0A  2 bytes              unknown, possibly flags
0x0C  12 bytes             bounding box, 6 signed shorts
```

---

## PS2 geometry streams

PS2 model geometry is stored as tri-strips. Each material can own one or more strips.

A strip begins with a strip-start marker and ends with a strip-end marker.

Known start sequence:

```text
6C018000
```

After the start marker, the strip vertex count is repeated twice. A technical sector follows:

```text
40404020
```

This technical block is used by the game renderer and can normally be skipped by importers.

Known strip end marker:

```text
14000006
```

The next strip begins immediately after the end marker.

### Block 79: positions

Contains vertex positions.

Each coordinate is a signed 16-bit integer.

```text
decoded_x = raw_x / 32768.0 * ScaleFactorX + TranslateFactorX
decoded_y = raw_y / 32768.0 * ScaleFactorY + TranslateFactorY
decoded_z = raw_z / 32768.0 * ScaleFactorZ + TranslateFactorZ
```

Block size:

```text
4 bytes block header + 6 bytes * vertex_count
```

A positions block is followed by a technical block:

```text
50505020
```

This can normally be skipped by importers.

### Block 76: UV coordinates

Contains UV coordinates.

Each coordinate is an unsigned byte.

Standalone MDL and WRLD/LVZ use different divisors:

```text
standalone MDL: u = raw_u / 128.0
                v = raw_v / 128.0

WRLD/LVZ:       u = raw_u / 255.0
                v = raw_v / 255.0
```

Block size:

```text
4 bytes block header + 2 bytes * vertex_count
```

The U and V multipliers from the material row still need to be applied where appropriate.

### Block 6F: GTA Stories prelight

Contains GTA LCS/VCS vertex colour.

Format:

```text
RGBA 5551, 16 bits per vertex
```

Block size:

```text
4 bytes block header + 2 bytes * vertex_count
```

### Block 6E: Manhunt 2 prelight

Contains Manhunt 2 vertex colour.

Format:

```text
BGRA, 4 bytes per vertex
```

Block size:

```text
4 bytes block header + 4 bytes * vertex_count
```

### Block 6A: normals

Contains normal vectors.

Each component is a signed byte.

```text
normal_x = raw_x / 127.0
normal_y = raw_y / 127.0
normal_z = raw_z / 127.0
```

Block size:

```text
4 bytes block header + 3 bytes * vertex_count
```

### Block 6C: skinning

Contains skinning data for animated/skinned geometry.

Each vertex has 4 influences. Each influence is packed into 4 bytes:

```text
1 byte   bone ID data
3 bytes  weight data
```

Known rule for the bone ID byte:

```text
bone_index = raw_bone_id // 4
```

Block size:

```text
4 bytes block header + 16 bytes * vertex_count
```

A practical importer should normalize the four weights per vertex after unpacking, because malformed or platform-rounded data can otherwise produce visible deformation errors.

---

## Tri-strip conversion

Tri-strips are not independent triangles. After decoding strip vertices, build triangles with alternating winding.

Basic rule:

```text
for i in range(vertex_count - 2):
    if i is even:
        triangle = (i, i + 1, i + 2)
    else:
        triangle = (i + 1, i, i + 2)
```

Degenerate triangles should be skipped.

Backface/culling flags may flip whether faces should be treated as one-sided or double-sided. Do not “fix” missing faces by blindly duplicating every triangle unless the target export format requires it.

---

## WRLD/LVZ geometry

WRLD/LVZ geometry is MDL-like, but it is not identical to standalone MDL geometry.

The number of vertices in a WRLD/LVZ tri-strip is stored in the material row.

The first tri-strip begins immediately after the material list. Each following tri-strip begins after the previous strip’s vertex array.

Known WRLD vertex row length:

```text
10 bytes
```

Known WRLD vertex row:

```text
0x00  2 bytes  UV
0x02  2 bytes  vertex colour / prelight
0x04  2 bytes  X coordinate
0x06  2 bytes  Y coordinate
0x08  2 bytes  Z coordinate
```

Coordinates are decoded using the WRLD geometry scale values.

Prelight uses the same broad idea as PS2 Stories prelight.

UVs are decoded using the WRLD divisor rather than the standalone MDL divisor.

---

## Skinning and animation notes

This section is based on current working importer behaviour and should be treated as a practical implementation note, not a finalized file-format specification.

### Bone IDs and frame IDs

LCS ped and cutscene models use frame bone IDs. Known common LCS bone order:

```text
Root
Pelvis
Spine
Spine1
Neck
Head
Bip01 L Clavicle
L UpperArm
L Forearm
L Hand
L Finger
Bip01 R Clavicle
R UpperArm
R Forearm
R Hand
R Finger
L Thigh
L Calf
L Foot
L Toe0
R Thigh
R Calf
R Foot
R Toe0
```

Known KAM-style bone IDs observed for this order:

```text
0
1
2
3
4
5
31
32
33
34
35
21
22
23
24
25
41
42
43
2000
51
52
53
2001
```

VCS and LCS should not be assumed to use identical frame bone fields. In the known VCS frame layout, the field corresponding to the LCS bone ID can be unused or zero.

### Inverse bone matrices

The texture-list structure can point to an inverse bone-matrix table. For skinned models, this is part of the bind-pose/skinning solution.

### LCS animation handedness

Current working interpretation for LCS animation import:

```text
LCS anim quaternion handedness:
    non-root body tracks need to be conjugated into the MDL local basis

LCS compact 22-track map:
    channel-order fallback can drive body/arms/legs before hash IDs are reliable

LCS display-delta LBS:
    the mesh should skin against the same displayed animated armature seen in the viewport
```

This is mainly an importer warning: if the armature looks correct but the mesh deforms in the opposite direction, the problem is probably not just bone names. It is likely a transform-space, handedness, or inverse-bind mismatch.

### Compact animation tracks

Some LCS animation banks appear to rely on a compact track order rather than fully reliable hash/name matching. A robust importer should support a channel-order fallback for the common body skeleton before relying only on IDs.

---

## Vehicle notes

Vehicle frames use model information-node IDs. These IDs map important dummy nodes such as wheels, doors, bumpers, wings, bonnet, boot, and windscreen.

### LCS vehicle information-node IDs

```text
0   simple frame
1   wheel_rf_dummy
2   wheel_rm_dummy
3   wheel_rb_dummy
4   wheel_lf_dummy
5   wheel_lm_dummy
6   wheel_lb_dummy
7   bump_front_dummy
8   bump_rear_dummy
9   wing_rf_dummy
10  wing_rr_dummy
11  door_rf_dummy
12  door_rr_dummy
13  wing_lf_dummy
14  wing_lr_dummy
15  door_lf_dummy
16  door_lr_dummy
17  bonnet_dummy
18  boot_dummy
19  windscreen_dummy
```

### VCS vehicle information-node IDs

```text
0   simple frame
1   unknown
2   wheel_rf_dummy
3   wheel_rm_dummy
4   wheel_rb_dummy
5   wheel_lf_dummy
6   wheel_lm_dummy
7   wheel_lb_dummy
8   door_rf_dummy
9   door_rr_dummy
10  door_lf_dummy
11  door_lr_dummy
12  bump_front_dummy
13  bump_rear_dummy
14  wing_rf_dummy
15  wing_lf_dummy
16  wing_rr_dummy
17  wing_lr_dummy
18  bonnet_dummy
19  boot_dummy
20  windscreen_dummy
```

Vehicle extras are separate from the main Clump and should be parsed through the vehicle header’s extras array.

Breakable/detachable part data can appear in the Atomic at offset `0x2A`.

---

## Manhunt 2 MDL

Manhunt 2 uses a related format on multiple platforms. PS2 and PSP models may have the `.DFF` extension, but they are not normal RenderWare DFF files.

The format can contain one model or multiple sub-models.

### Main header

The main header follows the same broad Leeds-engine dump-container idea, but with a different signature depending on file/platform.

### Model-reading cycle

Known header size:

```text
8 bytes
```

Known layout:

```text
0x00  4 bytes  jump to first row of model-search cycle
0x04  4 bytes  jump to last row of model-search cycle
```

Known model-search row:

```text
0x00  4 bytes  offset to next sub-model
0x04  4 bytes  offset to previous sub-model
0x08  4 bytes  offset to current sub-model
```

The current-sub-model offset leads to another intermediate offset, which then leads to the geometry-reading cycle for that sub-model.

### Manhunt 2 PC geometry header

Known header size:

```text
180 bytes
```

Known layout:

```text
0x00  4 bytes   offset to list of used textures
0x04  4 bytes   number of textures
0x08  4 bytes   offset to bones for current model, or 0 if none
0x0C  4 bytes   unknown
0x10  4 bytes   unknown, usually 1
0x14  12 bytes  padding
0x20  4 bytes   signature, 0x45D454
0x24  4 bytes   model size
0x28  4 bytes   unknown, usually 0
0x2C  4 bytes   material count
0x30  4 bytes   polygon index count
0x34  16 bytes  bounding sphere: X, Y, Z, radius
0x44  12 bytes  usually 1.0, 1.0, 1.0
0x50  4 bytes   vertex count
0x54  12 bytes  padding
0x60  4 bytes   vertex stride
0x64  44 bytes  unknown
0x90  4 bytes   vertex parameters
0x94  32 bytes  unknown
```

### Manhunt 2 PC material row

Known row length:

```text
44 bytes
```

Known layout:

```text
0x00  24 bytes  bounding box, 6 floats
0x18  2 bytes   polygon-index count for this material
0x1A  2 bytes   texture ID
0x1C  2 bytes   number of polygon indices to skip
0x1E  14 bytes  unknown
```

Polygon count:

```text
polygon_count = polygon_index_count / 3
```

### Manhunt 2 PC vertex row

Unlike classic RenderWare DFF, vertex parameters are stored together in a single vertex row.

Approximate known order:

```text
12 bytes  position, 3 floats
20 bytes  skinning, 4 float weights + 4 byte bone IDs
8 bytes   normals, 3 signed words plus 2 bytes padding/zero
4 bytes   vertex colour, BGRA
8 bytes   UV1, 2 floats
8 bytes   UV2, 2 floats, often blood/body overlay unwrap
```

The actual row length depends on the vertex-parameter flags in the header.

---

## Open questions

The following areas still need confirmation or per-platform testing:

```text
exact PSP standalone MDL geometry layout
full meaning of all vertex-parameter flags
complete render-method ID table
full bone-parameter structure
all cutscene ped/object header variants
exact VCS skinned model bone mapping
all Manhunt 2 platform differences, especially Wii
the meaning of several unknown material/frame/atomic fields
```

Importer implementations should keep unknown fields instead of discarding them. For export/rebuild tools, preserving unknown data is safer than regenerating it.

---

## Related GTA Stories formats

Related file formats:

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

Related tools:

```text
Apache
Console Texture Explorer
GTA Stories IMG Tool
GTA Stories Texture Viewer
GTA Stories Texture Explorer
GTA Stories RAW Editor
GXT Editor
JPCSP
MDL importer
MF Audio
PCSX2
PPSSPP
Stories WRLD Tool
GTA Stories Map Converter v1.0
UMD Gen
YAIE
```

---

