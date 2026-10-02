# MDL

**MDL** is an internal Rockstar Leeds model format used by **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, **Grand Theft Auto: Chinatown Wars**, and **Manhunt 2**. It is a relocated runtime-style model object containing clumps, frames, atomics, materials, texture references, geometry streams, and optional skeleton/skinning data. Static objects, vehicles, peds, and cutscene models use the same core object types but differ in class headers, frame usage, material data, and geometry payloads.

The name should not be confused with very loosely related MDL formats used by Quake, GoldSrc, Source, or other games. Rockstar Leeds MDL is its own binary object format. It borrows some broad ideas from RenderWare-style scene organization, such as clumps, frames, atomics, materials, geometry, and skinned hierarchies, but the on-disk layout is platform-specific and is not the same as a normal RenderWare DFF.

MDL is tightly bound to the target platform. PSP, PS2, PC, and Wii versions are not interchangeable. Even when two platforms describe the same model, the geometry packing, material rows, vertex payloads, pointers, and animation-related data differs.

## Contents

1. [Platform and game coverage](#platform-and-game-coverage)
2. [Binary layout conventions](#binary-layout-conventions)
3. [Binary breakdown](#binary-breakdown)
4. [Per-game notes](#per-game-notes)
5. [General information](#general-information)
6. [High-level structure](#high-level-structure)
7. [Dump-container header](#dump-container-header)
8. [Pointer relocation and method tables](#pointer-relocation-and-method-tables)
9. [Model-class headers](#model-class-headers)
   1. [Simple object header](#simple-object-header)
   2. [Vehicle header](#vehicle-header)
   3. [Ped header](#ped-header)
   4. [Cutscene ped and cutscene object header](#cutscene-ped-and-cutscene-object-header)
10. [Clump structure](#clump-structure)
11. [Frame structure](#frame-structure)
   1. [Frame hierarchy](#frame-hierarchy)
   2. [Frame matrices](#frame-matrices)
   3. [Bone IDs and bone parameters](#bone-ids-and-bone-parameters)
   4. [Vehicle information-node IDs](#vehicle-information-node-ids)
12. [Atomic structure](#atomic-structure)
13. [Texture list structure](#texture-list-structure)
14. [Geometry header](#geometry-header)
15. [Material list](#material-list)
    1. [MDL material rows](#mdl-material-rows)
    2. [WRLD and LVZ material rows](#wrld-and-lvz-material-rows)
    3. [DTZ-embedded MDL](#dtz-embedded-mdl)
16. [Geometry layout](#geometry-layout)
    1. [PS2 tri-strip stream](#ps2-tri-strip-stream)
    2. [PS2 block 79: geometry](#ps2-block-79-geometry)
    3. [PS2 block 76: UV](#ps2-block-76-uv)
    4. [PS2 block 6F: Stories prelight](#ps2-block-6f-stories-prelight)
    5. [PS2 block 6E: Manhunt 2 prelight](#ps2-block-6e-manhunt-2-prelight)
    6. [PS2 block 6A: normals](#ps2-block-6a-normals)
    7. [PS2 block 6C: skinning](#ps2-block-6c-skinning)
    8. [PSP geometry](#psp-geometry)
    9. [WRLD geometry](#wrld-geometry)
17. [Skinning and animation-related data](#skinning-and-animation-related-data)
18. [Coordinate and matrix notes](#coordinate-and-matrix-notes)
19. [Manhunt 2 MDL version](#manhunt-2-mdl-version)
20. [Related Leeds formats](#related-gta-stories-formats)
21. [Undocumented fields](#undocumented-fields)

## Platform and game coverage

The Leeds model family is not one single byte-for-byte format. The same object concepts recur across games, but the surrounding container, frame layout, material rows, geometry payloads, texture references, and animation/skinning data vary by game and platform.

| Game | Platform | Model/container forms covered here | Main differences |
|---|---|---|---|
| Grand Theft Auto: Liberty City Stories | PSP | MDL, WRLD/LVZ-related model data | PSP geometry arrays, compact material rows, PSP-specific frame layout |
| Grand Theft Auto: Liberty City Stories | PS2 | MDL, WRLD/LVZ-related model data | PS2 VIF-like tri-strip blocks, LCS-specific frame field positions, 22-byte WRLD material rows |
| Grand Theft Auto: Liberty City Stories | Android/iOS | Runtime-converted Leeds geometry | Mobile releases retain Leeds-derived data but convert console-oriented geometry for the mobile renderer at runtime; do not treat mobile assets as raw PSP/PS2 MDL files |
| Grand Theft Auto: Vice City Stories | PSP | MDL, WRLD/LVZ-related model data | PSP geometry arrays, VCS frame layout, 24-byte WRLD rows |
| Grand Theft Auto: Vice City Stories | PS2 | MDL, WRLD/LVZ-related model data | PS2 VIF-like tri-strip blocks, VCS vehicle header and frame layout, 24-byte WRLD material rows |
| Grand Theft Auto: Chinatown Wars | PSP | Leeds-derived MDL/WBL model data | Uses Leeds-derived object and world formats; platform-specific structures must be parsed separately from Stories |
| Grand Theft Auto: Chinatown Wars | Nintendo DS | Leeds-derived model/world data | DS data is not layout-compatible with PSP Stories MDL; WBL/world and model data use DS-specific storage |
| Manhunt 2 | PS2 | Leeds-derived model data stored with `.DFF` extension | Leeds object model with PS2-specific geometry; not a normal RenderWare DFF |
| Manhunt 2 | PSP | Leeds-derived model data stored with `.DFF` extension | Leeds object model with PSP-specific geometry; not a normal RenderWare DFF |
| Manhunt 2 | PC | MDL-style Leeds model data | Explicit indexed geometry, per-vertex packed attributes, PC-specific header and material records |
| Manhunt 2 | Wii | Leeds-derived model data | Wii-specific geometry and platform packing; do not reuse PC/PS2/PSP vertex readers |

The extension alone is not enough to identify the binary layout. Game and platform must be known before parsing geometry.

## Binary layout conventions

Unless a section states otherwise, offsets are relative to the start of the structure being described.

```text
1b   = 1 byte
2b   = 2 bytes
4b   = 4 bytes
8b   = 8 bytes
12b  = 12 bytes
16b  = 16 bytes
Xb   = variable-size field

u8   = unsigned 8-bit integer
s8   = signed 8-bit integer
u16  = unsigned 16-bit integer
s16  = signed 16-bit integer
u32  = unsigned 32-bit integer
s32  = signed 32-bit integer
f16  = IEEE-754 half-precision float
f32  = IEEE-754 single-precision float
ptr  = 32-bit local/relocated pointer value
```

Stories and the documented Manhunt 2 PC structures use little-endian multi-byte values. Stories MDL files are relocatable dumps: pointer-bearing fields are listed in the relocation table and fixed by the loader after the dump is placed in memory.

## Binary breakdown

```text
Stories MDL dump
|
+-- 0x00  Dump header                          0x20 bytes
|   +-- 0x00  signature
|   +-- 0x04  zero/reserved
|   +-- 0x08  dump size
|   +-- 0x0C  contained data size
|   +-- 0x10  relocation-table pointer
|   +-- 0x14  relocation entry count
|   +-- 0x18  methods-table pointer
|   +-- 0x1C  method counts
|
+-- relocation table                           variable
+-- methods table                              variable
+-- model-class header                         class dependent
|   +-- simple object
|   +-- vehicle
|   +-- ped
|   +-- cutscene ped/object
|
+-- clump                                      0x10 bytes
|   +-- root frame pointer
|   +-- clump/atomic linked-list anchors
|
+-- frame                                      platform dependent
|   +-- parent pointer
|   +-- frame/atomic linked-list anchors
|   +-- local matrix                           0x40 bytes
|   +-- global matrix                          0x40 bytes
|   +-- child/sibling/root pointers
|   +-- bone fields
|   +-- name pointer
|   +-- vehicle information-node ID
|
+-- atomic                                     0x34 bytes
|   +-- parent frame pointer
|   +-- frame-list links
|   +-- geometry pointer
|   +-- clump pointer
|   +-- clump-list links
|   +-- rendering method
|   +-- IDE / detachable-part fields
|   +-- bone-parameter pointer
|
+-- texture list                               0x20 bytes
|   +-- string-list pointer
|   +-- texture count
|   +-- inverse-bone-matrix pointer
|
+-- geometry header                            0x40 bytes
|   +-- bounding sphere
|   +-- packed model-size/material-count
|   +-- vertex flags
|   +-- vertex count
|   +-- first-strip offset
|   +-- quantized bounding box
|   +-- scale XYZ
|   +-- translate XYZ
|
+-- material list                              row format varies
+-- geometry payload                           platform dependent
+-- optional collision
+-- optional skeleton/skinning data
```

### Platform-specific geometry summary

```text
LCS/VCS PS2
    material rows
    -> 6C018000 strip marker
    -> repeated vertex count
    -> 40404020 technical block
    -> VIF-like attribute blocks
       79 = position
       76 = UV
       6F = Stories prelight
       6A = normal
       6C = skinning
    -> 14000006 strip end

LCS/VCS PSP
    material rows
    -> packed/array-based strip data
    -> PSP-specific position/UV/color/normal payloads
    -> no direct reuse of the PS2 VIF-block reader

WRLD/LVZ
    compact material row
    -> strip vertex count/size from material metadata
    -> tightly packed vertex rows
    -> texture ID/hash rather than normal MDL texture-name reference

Manhunt 2 PC
    180-byte geometry header
    -> 44-byte material rows
    -> u16 triangle index table
    -> interleaved vertex rows
       position
       skin weights + bone IDs
       normal
       BGRA color
       UV1
       optional UV2
```

## Per-game notes

### Liberty City Stories

LCS PSP and PS2 share the same high-level Leeds object model but use different geometry layouts. Do not pass PSP geometry through the PS2 block parser.

The LCS PS2 frame layout places the bone ID at `0x9C`, bone-parameter pointer at `0xA0`, frame-name pointer at `0xA4`, and vehicle information-node ID at `0xA8`.

The LCS PSP layout uses the later frame arrangement shared with VCS: `0x9C` alignment/reserved, bone ID at `0xA0`, bone-parameter pointer at `0xA4`, frame-name pointer at `0xA8`, and vehicle information-node ID at `0xAC`.

LCS PS2 WRLD material rows are 22 bytes. LCS PSP WRLD rows are 10 or 24 bytes depending on the WRLD material-list header.

### Vice City Stories

VCS PSP and PS2 use the later frame arrangement described above. VCS vehicle headers also differ from LCS: the primary recolor-material pointer array has 30 entries instead of 25.

VCS PS2 WRLD material rows are 24 bytes. The first 32-bit value contains strip size/count information and its low bit carries the current strip's backface-culling state.

VCS PSP WRLD rows are 24 bytes.

### Chinatown Wars

Chinatown Wars uses Leeds-derived model and world data, including MDL/WBL-related structures, but it must not be parsed as LCS or VCS solely because names and high-level object concepts overlap.

The PSP version and Nintendo DS version require separate platform handlers. Their world/model geometry storage is platform-specific. Shared names such as frames, materials, model records, or world blocks do not imply matching field offsets or vertex payloads.

Where a Chinatown Wars field is not documented here, the parser should preserve the raw bytes and identify the game/platform rather than forcing a Stories structure over the data.

### Manhunt 2

Manhunt 2 keeps the Leeds-style high-level object model but changes the model container and geometry storage by platform.

The PS2 and PSP versions use the `.DFF` extension for model files, but those files are not ordinary RenderWare DFFs. They belong to the Leeds-derived model family.

The PC version uses an indexed geometry layout with a 180-byte geometry header, 44-byte material rows, a 16-bit polygon-index table, and interleaved vertex records controlled by stride and vertex-parameter flags.

The Wii version has its own platform geometry and packing. Do not reuse the PC, PS2, or PSP vertex reader for Wii files.


## General information

The PSP version of the format was researched by J-Fox, who wrote a private program capable of reading MDL structure and displaying geometry, UV coordinates, and textures from `*.chk` files.

The PS2 version was researched by AK-73, also known as Alex, who wrote a 3D Studio Max script capable of importing PS2 `*.mdl` files.

MDL is a compact engine object dump rather than a simple mesh container. It stores linked objects, relocated pointers, clumps, frames, atomics, materials, geometry streams, texture references, and, for characters, skeleton and skinning data.

## High-level structure

A normal MDL file is built from these major parts:

```text
MDL dump-container header
Pointer relocation table
Method table
Model-class header
Clump / Frame / Atomic structures
Texture list
Geometry header
Material list
Geometry stream or geometry arrays
Optional collision data
Optional skinning and bone-related data
Optional platform-specific sections
```

The exact order depends on platform and model class, but the same object concepts repeat:

```text
Clump
  Frame hierarchy
  Atomic list
    Atomic
      Parent Frame
      Geometry
      Material list
      Tri-strip data
```

Static-object models contain one or more atomics and their geometry. For vehicles, the MDL also contains dummy frames, detachable parts, extra atomics, and material pointers for primary and secondary recoloring. For peds and cutscene models, the MDL contains frame/bone information, inverse bone matrices, and vertex skinning data.

## Dump-container header

Stories MDL files begin with a dump-container header. The stored signature is `ldm`, corresponding to the MDL identifier in little-endian byte order.

```text
0x00  4b: signature "ldm"
0x04  4b: zero
0x08  4b: size of the MDL dump-container
0x0C  4b: size of the data inside the MDL container
0x10  4b: pointer to the pointer relocation table
0x14  4b: number of pointers in the pointer relocation table
0x18  4b: pointer to the methods table
0x1C  2b: number of pointers in the first methods-table section
0x1E  2b: number of pointers in the second methods-table section
```

Many fields in the dump are local pointer values rather than ordinary standalone file offsets. The loader fixes those pointer fields through the relocation table after the dump is loaded.

## Pointer relocation and method tables

The pointer relocation table stores the locations of pointer fields inside the file. When the game loads the MDL, these fields are adjusted from file-local pointer values into global memory addresses.

The methods table is split into two sections:

```text
Section 1: virtual methods
Section 2: rendering methods
```

Virtual methods are mostly associated with DTZ data. Rendering methods are present in MDL and DTZ data and are connected to the rendering method field inside `Atomic`.

The second methods-table section is especially relevant to atomics. Each atomic has a rendering method ID at offset `0x24`. That value controls how the engine interprets and renders the atomic's geometry.

## Model-class headers

The structure immediately after the container/relocation setup depends on the model class. The model class is also tied to the IDE entry that references the MDL. A file containing a simple object is not arranged the same way as a vehicle, ped, or cutscene model.

### Simple object header

Simple-object MDLs contain an array of pointers to model atomics. The count is not stored directly in this small header; it is defined by the model's IDE data.

```text
0x00  Xb: array of pointers to model atomics
```

A simple object contains one or more atomics. Multiple atomics represent separate mesh parts under the same model definition.

### Vehicle header

Vehicle MDLs contain a pointer to the main clump, a list of extras, and material pointer arrays used for car recoloring.

#### Liberty City Stories vehicle header

```text
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  100b: 25 pointers to materials recolored by the primary color
0x70  100b: 25 pointers to materials recolored by the secondary color
```

#### Vice City Stories vehicle header

```text
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  120b: 30 pointers to materials recolored by the primary color
0x84  100b: 25 pointers to materials recolored by the secondary color
```

The VCS header has a larger primary-color material array. Vehicle extras are separate atomics and do not belong to the main clump's normal atomic cycle.

### Ped header

Ped MDLs contain a collision pointer and a clump pointer.

```text
0x00  4b: pointer to collision data, embedded in the MDL on standard ped files
0x04  4b: pointer to Clump
```

Peds use the clump frame hierarchy as a skeleton. Geometry is attached through atomics and animated through the skinning data in the geometry stream. Bone IDs, bone parameters, inverse bind matrices, and skin blocks must be interpreted together.

### Cutscene ped and cutscene object header

Cutscene peds and cutscene objects use a compact header that directly stores or points into clump data.

```text
0x00  16b: Clump data
```

Cutscene models use the same frame, bone, and skinning concepts as normal peds, with model-specific structure and bone sets.

## Clump structure

The clump is the top-level scene object for a model. It owns the root frame and the list of atomics attached to the clump.

```text
0x00  4b: section ID
0x04  4b: pointer or jump to the main frame / root frame

Clump-Atomic cycle:
0x08  4b: pointer to the Clump-Atomic link of the first Atomic
0x0C  4b: pointer to the Clump-Atomic link of the last Atomic
```

The clump-atomic cycle is a double-linked list. If no atomics are attached, the first and last atomic pointers point back to the cycle structure itself.

An equivalent clump-atomic link exists inside each atomic. This allows the engine to walk from the clump to each atomic and from each atomic back through the clump-owned list.

Vehicle extras are an exception. They are loaded separately and do not participate in the main model clump's clump-atomic cycle.

## Frame structure

Frames form the hierarchy of a model. Static objects uses frames as simple transforms. Vehicles use frames for mesh parts and dummy nodes. Peds and cutscene models use frames as bones.

### Frame hierarchy

Each frame stores links to its parent, child, sibling, root, and attached atomics.

#### Liberty City Stories PS2 frame

```text
0x00  4b: section type
0x04  4b: offset to parent frame / Parent Frame

Frame-Atomic cycle:
0x08  4b: pointer to the Frame-Atomic link of the first Atomic attached to this Frame
0x0C  4b: pointer to the Frame-Atomic link of the last Atomic attached to this Frame

0x10  64b: local matrix, relative to the parent frame
0x50  64b: global matrix, model/world-space result for this frame
0x90  4b: pointer to child frame
0x94  4b: pointer to sibling frame
0x98  4b: pointer to root frame
0x9C  4b: bone ID
0xA0  4b: pointer to bone parameters
0xA4  4b: pointer to frame name
0xA8  4b: model information-node ID, used by vehicles
```

#### Liberty City Stories PSP, Vice City Stories PSP, and Vice City Stories PS2 frame

```text
0x00  4b: section type
0x04  4b: offset to parent frame / Parent Frame

Frame-Atomic cycle:
0x08  4b: pointer to the Frame-Atomic link of the first Atomic attached to this Frame
0x0C  4b: pointer to the Frame-Atomic link of the last Atomic attached to this Frame

0x10  64b: local matrix, relative to the parent frame
0x50  64b: global matrix, model/world-space result for this frame
0x90  4b: pointer to child frame
0x94  4b: pointer to sibling frame
0x98  4b: pointer to root frame
0x9C  4b: alignment / unused field
0xA0  4b: bone ID
0xA4  4b: pointer to bone parameters
0xA8  4b: pointer to frame name
0xAC  4b: model information-node ID, used by vehicles
```

The frame-atomic cycle is a double-linked list. If no atomics are attached to a frame, the first and last links point back to the frame's own cycle structure.

### Frame matrices

Each frame contains two matrices:

```text
0x10: local matrix
0x50: global matrix
```

The local matrix transforms the frame relative to its parent. The global matrix is the accumulated transform after applying the parent hierarchy.

For ordinary static models and vehicle parts, both matrices can be meaningful. For skinned LCS models, the second matrix is often identity or not useful as a direct bind-pose matrix. This is one of the reasons ped MDL files cannot be interpreted only by reading the visible frame transforms. The frame hierarchy, bone IDs, inverse bone matrices, and skin block have to be considered together.

The general hierarchy rule is:

```text
global_frame_matrix = parent_global_matrix * local_frame_matrix
```

Depending on the platform and the coordinate convention used by the file, matrix rows/columns and handedness must be interpreted consistently with the vertex stream and animation data.

### Bone IDs and bone parameters

For simple objects and most vehicle frames, the bone ID field is unused and is usually `-1` or `0`, depending on game/platform.

For ped and cutscene models, the bone ID field connects a frame to animation channels and skinning influences. LCS commonly uses named body-frame order and numeric bone IDs. A common LCS body order is:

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

The documented LCS bone-ID mapping for that body order is:

```text
0, 1, 2, 3, 4, 5,
31, 32, 33, 34, 35,
21, 22, 23, 24, 25,
41, 42, 43, 2000,
51, 52, 53, 2001
```

The special toe IDs `2000` and `2001` appear in the common foot/toe chain. Some models contains extra or different bones, including face or jaw-related frames.

The bone-parameter pointer links to additional per-bone data used by the engine for skinned models. The exact structure is tied to the inverse bone matrix table and animation system.

### Vehicle information-node IDs

Vehicle frames use information-node IDs to identify wheels, doors, bumpers, wings, bonnet, boot, windscreen, and other dummy nodes.

#### Liberty City Stories vehicle information-node IDs

```text
0  - simple frame
1  - wheel_rf_dummy
2  - wheel_rm_dummy
3  - wheel_rb_dummy
4  - wheel_lf_dummy
5  - wheel_lm_dummy
6  - wheel_lb_dummy
7  - bump_front_dummy
8  - bump_rear_dummy
9  - wing_rf_dummy
10 - wing_rr_dummy
11 - door_rf_dummy
12 - door_rr_dummy
13 - wing_lf_dummy
14 - wing_lr_dummy
15 - door_lf_dummy
16 - door_lr_dummy
17 - bonnet_dummy
18 - boot_dummy
19 - windscreen_dummy
```

#### Vice City Stories vehicle information-node IDs

```text
0  - simple frame
1  - unknown
2  - wheel_rf_dummy
3  - wheel_rm_dummy
4  - wheel_rb_dummy
5  - wheel_lf_dummy
6  - wheel_lm_dummy
7  - wheel_lb_dummy
8  - door_rf_dummy
9  - door_rr_dummy
10 - door_lf_dummy
11 - door_lr_dummy
12 - bump_front_dummy
13 - bump_rear_dummy
14 - wing_rf_dummy
15 - wing_lf_dummy
16 - wing_rr_dummy
17 - wing_lr_dummy
18 - bonnet_dummy
19 - boot_dummy
20 - windscreen_dummy
```

## Atomic structure

An atomic binds geometry to a frame and to a clump. It is the renderable object unit of the MDL.

```text
0x00  4b: section type
0x04  4b: pointer to parent Frame

Frame-Atomic cycle:
0x08  4b: pointer to the next Atomic in the parent Frame's atomic cycle
0x0C  4b: pointer to the previous Atomic in the parent Frame's atomic cycle

0x10  4b: unknown / unconstrained / runtime data
0x14  4b: offset or pointer to geometry
0x18  4b: offset or pointer to Clump

Clump-Atomic cycle:
0x1C  4b: pointer to the next Atomic in the Clump's atomic cycle
0x20  4b: pointer to the previous Atomic in the Clump's atomic cycle

0x24  4b: rendering method ID
0x28  2b: IDE ID, usually -1 in the file and set by the engine
0x2A  2b: breakable/detachable vehicle-part parameters
0x2C  4b: pointer to bone parameters, used by peds and cutscene objects
0x30  4b: unknown / unconstrained / runtime data
```

The atomic participates in two separate double-linked lists:

```text
Frame-Atomic cycle: links an atomic to the frame that owns it
Clump-Atomic cycle: links an atomic to the clump that owns it
```

These are related but not identical. A model can have several atomics attached to different frames while still belonging to the same clump.

The rendering method ID is part of the runtime rendering setup. It should not be treated as a material index or geometry flag. It selects a render path or render method known to the engine.

## Texture list structure

The texture list stores texture names and, for skinned models, points to the inverse bone matrix table.

```text
0x00  4b: section type
0x04  4b: zero
0x08  4b: normally 1
0x0C  4b: pointer to Clump:TextureList:String
0x10  4b: number of textures
0x14  4b: number of textures, repeated
0x18  4b: pointer to inverse bone-matrix table
0x1C  4b: alignment, often AAAAAAAA
```

For static models, the inverse bone-matrix pointer is zero/unused. For peds and cutscene models, this pointer is important because the inverse matrices define the bind relationship between the skeleton and skinned vertices.

Texture references in material rows are indexes into this texture list for normal MDL. WRLD/LVZ versions uses texture IDs or hashes instead of direct texture names.

## Geometry header

The geometry header describes the bounds, material count, model size, vertex count, flags, tri-strip offset, and coordinate decode parameters.

```text
0x00  4b float: bounding sphere X
0x04  4b float: bounding sphere Y
0x08  4b float: bounding sphere Z
0x0C  4b float: bounding sphere radius
0x10  4b: packed model size and material count
           lower 12 bits: material count
           upper 20 bits: model size
0x14  4b: vertex-parameter flags
0x18  2b: total vertex count
0x1A  2b: offset to the first tri-strip
0x1C  12b: bounding box as 6 signed shorts
0x28  4b float: ScaleFactorX
0x2C  4b float: ScaleFactorY
0x30  4b float: ScaleFactorZ
0x34  4b float: TranslateFactorX
0x38  4b float: TranslateFactorY
0x3C  4b float: TranslateFactorZ
```

The packed value at `0x10` combines size and material count:

```text
material_count = packed_value & 0xFFF
model_size     = packed_value >> 12
```

The vertex-parameter flags describe which vertex sections are present, such as positions, UVs, normals, prelight, and skinning. The exact meaning of every bit varies by game and platform, but the flags should be interpreted as the geometry stream's declaration.

The bounding box uses the same coordinate decode method as vertex positions:

```text
coord = signed_short / 32768.0 * scale + translate
```

## Material list

### MDL material rows

A normal MDL material row is 28 bytes.

```text
0x00  12b: point3 X, Y, Z, unused
0x0C  4b: U multiplier
0x10  4b: V multiplier
0x14  4b: material color, unused on normal files
0x18  4b: jump to the beginning of the tri-strips, relative to the geometry section
0x1C  2b: number of tri-strips in the material
0x1E  2b: texture number from TextureList
```

The material row links a texture to one or more tri-strips. The tri-strip jump is relative to the geometry section, not necessarily to the beginning of the file.

### WRLD and LVZ material rows

WRLD/LVZ material rows are more compact than normal MDL material rows and store texture IDs or hashes instead of texture names.

#### PS2 WRLD material-list header

```text
0x00  2b int: number of materials
0x02  2b int: size of the material section
```

#### PSP WRLD material-list header

```text
0x00  4b int: number of materials
0x04  4b float: unknown, usually 0 for LODs
```

#### LCS PS2 WRLD material row, 22 bytes

```text
0x00  2b int: texture ID
0x02  2b int: tri-strip size
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  12b: bounding box, 6 signed shorts
```

#### VCS PS2 WRLD material row, 24 bytes

```text
0x00  4b int: tri-strip size
           integer divide by 2 to obtain size/count information
           odd remainder indicates backface culling for the current tri-strip
0x04  2b int: texture ID
0x06  2b half float: U multiplier
0x08  2b half float: V multiplier
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
```

#### LCS PSP WRLD material row, 10 or 24 bytes

The row size depends on the float in the PSP WRLD material-list header.

If the float is zero, the row is normally 10 bytes. If the float is non-zero, the row is usually 24 bytes.

```text
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown, only present in the longer row
0x0C  12b: bounding box, only present in the longer row
```

#### VCS PSP WRLD material row, 24 bytes

```text
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
```

The bounding-box coordinates are decoded the same way as tri-strip coordinates:

```text
coord = signed_short / 32768.0 * model_scale
```

The U and V multipliers are half-precision floating-point values in WRLD/LVZ rows.

### DTZ-embedded MDL

DTZ contains embedded MDL data. The model format itself does not fundamentally change just because the data is inside a DTZ container. The surrounding DTZ data supplies model metadata, IDE-like definitions, and resource mapping.

## Geometry layout

MDL geometry is divided into tri-strips. A tri-strip is a connected sequence of vertices used to generate triangles. This is different from a plain triangle list.

For each material, one or more tri-strips are read. Each tri-strip contains blocks for vertex positions, UV coordinates, vertex color/prelight, normals, skinning, and technical engine data. The block order is platform and flag dependent.

### PS2 tri-strip stream

On PS2, the first tri-strip begins immediately after the material list. A tri-strip begins with this marker:

```text
6C018000
```

After the marker, the vertex count is repeated twice. Then a technical block appears:

```text
40404020
```

This technical block is required by the engine, but does not describe visible mesh data directly.

The stream then contains the actual vertex-parameter blocks. The next tri-strip begins after the tri-strip end flag:

```text
14000006
```

The total number of tri-strips is also represented through the material list and geometry/clump data.

### PS2 block 79: geometry

Block `0x79` stores vertex positions.

Each coordinate is a signed short:

```text
X: 2b signed short
Y: 2b signed short
Z: 2b signed short
```

The decoded coordinate is:

```text
X = signed_short_X / 32768.0 * ScaleFactorX + TranslateFactorX
Y = signed_short_Y / 32768.0 * ScaleFactorY + TranslateFactorY
Z = signed_short_Z / 32768.0 * ScaleFactorZ + TranslateFactorZ
```

Block size:

```text
4 bytes block header + 6 bytes * vertex_count
```

The block ends with technical block `50505020`.

### PS2 block 76: UV

Block `0x76` stores UV coordinates.

Each UV component is usually an unsigned byte:

```text
U: 1b unsigned byte
V: 1b unsigned byte
```

For MDL data, UVs are commonly decoded by dividing by `128.0` and then applying the material UV multipliers.

For WRLD/LVZ data, UVs are commonly decoded by dividing by `255.0` and then applying the material UV multipliers.

Block size:

```text
4 bytes block header + 2 bytes * vertex_count
```

### PS2 block 6F: Stories prelight

Block `0x6F` stores vertex prelight data for GTA LCS and GTA VCS.

The color is stored as 16-bit RGBA 5551.

```text
R: 5 bits
G: 5 bits
B: 5 bits
A: 1 bit
```

Block size:

```text
4 bytes block header + 2 bytes * vertex_count
```

### PS2 block 6E: Manhunt 2 prelight

Block `0x6E` stores vertex prelight data for Manhunt 2.

Each channel is one byte and should be read as BGRA.

```text
B: 1b
G: 1b
R: 1b
A: 1b
```

Block size:

```text
4 bytes block header + 4 bytes * vertex_count
```

### PS2 block 6A: normals

Block `0x6A` stores normal vectors.

Each normal component is a signed byte:

```text
X: 1b signed byte
Y: 1b signed byte
Z: 1b signed byte
```

The decoded normal component is:

```text
component = signed_byte / 127.0
```

Block size:

```text
4 bytes block header + 3 bytes * vertex_count
```

Normals should be interpreted in the same coordinate convention as positions. If the model space is converted, normals must be converted consistently with vertices.

### PS2 block 6C: skinning

Block `0x6C` stores skinning data. It is present on skinned peds and cutscene models.

Each vertex contains four bone influences. Each influence is packed into four bytes:

```text
bone ID byte: 1b
weight data: 3b
```

The bone index is derived from the bone ID byte by integer division by 4:

```text
bone_index = bone_id_byte // 4
```

Each vertex contains four 4-byte influence slots. The first byte of each slot contains the packed bone identifier. The remaining three bytes contain packed weight data. Their exact PS2 runtime interpretation is not fully documented.

Block size:

```text
4 bytes block header + 16 bytes * vertex_count
```

The skinning block does not stand alone. Its bone indices refer to the model's bone/frame data and must be used with the inverse bone matrix table.

### PSP geometry

The PSP version stores geometry as arrays of tri-strips, UV coordinates, prelight, normals, and platform-specific vertex payloads. It is not identical to the PS2 VIF-like block stream.

The documented PSP geometry rules are:

```text
Geometry is still organized by tri-strip.
Material rows provide texture and tri-strip information.
Coordinates are still quantized and require scale/decode values.
WRLD/LVZ versions uses compact 10-byte or 24-byte rows.
```

### WRLD geometry

WRLD geometry is a compact stream. The number of vertices in a tri-strip is stored in the material row. The first tri-strip begins immediately after the material list.

```text
tri_strip_size = vertex_count * vertex_row_size
```

For WRLD, one common vertex row is 10 bytes:

```text
0x00  2b: UV
0x02  2b: vertex color / prelight
0x04  2b: X coordinate
0x06  2b: Y coordinate
0x08  2b: Z coordinate
```

Coordinates are decoded with the WRLD scale values. UV and prelight are decoded similarly to the PS2 MDL/WRLD rules.

Each next tri-strip begins after the end of the previous one. Unlike the PS2 MDL stream, WRLD geometry is often more tightly packed and depends heavily on material-row sizes and counts.

## Skinning and animation-related data

Skinned MDL files store the bind relationship between vertices and bones. The important pieces are:

```text
Frame hierarchy
Bone IDs on frames
Bone parameter pointers
Inverse bone matrix table from the texture-list structure
Skinning block in the geometry stream
Animation track IDs and/or compact channel order from ANIM data
```

The MDL itself does not contain full animation clips. Animation clips are stored separately in `.anim` files. However, MDL stores the skeleton, bind-pose data, and skinning data needed for those animations to affect the mesh.

For LCS peds, animation channels can be resolved through bone IDs and, in compact animation banks, through fixed channel order. A compact 22-track body animation can drive body, arms, and legs by order even when hash or explicit IDs are incomplete.

In tested LCS ped files, non-root body animation tracks require quaternion handedness to be interpreted in the MDL local basis. The skeleton frame basis therefore affects how ANIM rotations deform the mesh.

In structural terms:

```text
MDL frame hierarchy = skeleton definition
MDL inverse matrices = bind correction / inverse bind pose
MDL skin block = vertex-to-bone influence table
ANIM tracks = animated local transforms applied to matching bones
```

For a skinned vertex, the conceptual deformation path is:

```text
bind-space vertex
  -> influenced by up to four bones
  -> each bone uses frame transform and inverse bind matrix
  -> weighted result gives displayed vertex position
```

The exact runtime math is engine-specific, but all of these data pieces are part of the format relationship.

## Coordinate and matrix notes

MDL stores quantized geometry and matrix-based frame transforms. The main coordinate rules are:

```text
Vertex positions are signed shorts decoded using scale and translate values.
WRLD/LVZ bounding boxes are decoded with the same scale logic as positions.
Normals are signed bytes divided by 127.
UVs use byte-sized packed values and material UV multipliers.
```

For frame transforms, a model contains both local and global matrices. These should not be blindly treated as two interchangeable bind poses. Static objects and vehicle models often make direct use of both. LCS skinned models commonly have identity or otherwise unhelpful second matrices, so the real bind relationship must also use the inverse bone matrix table and skinning data.

Because the file is platform-specific, coordinate conversion must be done consistently across:

```text
vertices
normals
frame matrices
inverse bone matrices
animation rotations
```

A mismatch between any of these spaces produces the usual visible failures: limbs attached to the wrong place, twisted skeletons, mirrored animation, broken legs, or mesh parts not following bones.

## Manhunt 2 MDL version

The Manhunt 2 MDL version has a similar high-level object structure, but its geometry storage differs by platform. The PS2 and PSP versions use the `.DFF` extension even though the internal format is related to Leeds MDL rather than ordinary RenderWare DFF.

Manhunt 2 platform variants retain the higher-level model structure while changing geometry storage.

### File structure

The main header uses the same general engine-file idea as other Leeds formats, with a different signature.

After the main header, the file contains a model-reading cycle. An MDL contains one model or several sub-models.

Header size: 8 bytes.

```text
0x00  4b: jump to the first row of the model-search cycle
0x04  4b: jump to the last row of the model-search cycle
```

Model-search cycle row:

```text
0x00  4b: offset to the next sub-model
0x04  4b: offset to the previous sub-model
0x08  4b: offset to the current sub-model
```

When the engine jumps to the current sub-model offset, it reads another intermediate offset that leads to the geometry-reading cycle for that sub-model.

### PC version geometry

#### Header

Header size: 180 bytes.

```text
0x00  4b: offset to the list of used textures
0x04  4b: number of textures used in the model
0x08  4b: offset to bones for the current model, zero if no bones are attached
0x0C  4b: unknown
0x10  4b: unknown, normally 1
0x14  12b: padding
0x20  4b: signature, 0x45D454
0x24  4b: model size
0x28  4b: unknown, usually 0
0x2C  4b: number of materials in the model
0x30  4b: number of polygon indices
           polygon_count = polygon_index_count / 3
0x34  16b: bounding sphere, X Y Z radius
0x44  12b: three floats, normally 1.0, 1.0, 1.0
0x50  4b: number of vertices in the model
0x54  12b: padding
0x60  4b: stride for one vertex
0x64  44b: unknown data
0x90  4b: vertex parameters
0x94  32b: unknown data
```

#### Material list

The material list follows the header. Each material row is 44 bytes.

```text
0x00  24b: bounding box, 6 floats
0x18  2b: number of polygon indices for the current material
           polygon_count_for_material = index_count / 3
0x1A  2b: texture ID
0x1C  2b: number of polygon indices to skip before this material starts
0x1E  14b: unknown
```

#### Polygon indices

The polygon-index table follows the material list. Each index is 2 bytes. The index count is stored in the header.

#### Vertex structure and attached parameters

Unlike DFF, where vertex parameters are usually stored in separate tables, PC Manhunt 2 MDL stores vertex parameters directly after the vertex coordinates in each vertex row.

The vertex-row size is controlled by the vertex-parameter flags and stride in the header.

Vertex parameter order:

```text
12b: position, 3 floats X Y Z
20b: skinning, 4 float weights and 4 byte bone IDs
8b: normals, 3 words X Y Z and 2 bytes zero/padding
4b: vertex color, BGRA
8b: UV1, 2 floats
8b: UV2, 2 floats, often used for bloodstain/body overlay unwraps
```

## Related Leeds formats

The surrounding file set changes by game and platform. Common Leeds-family extensions include:

| Extension | Use |
|---|---|
| `.mdl` | Stories/Chinatown Wars model data and Leeds-derived model records |
| `.dff` | Manhunt 2 PS2/PSP model files; Leeds-derived, not ordinary RenderWare DFF |
| `.wrld` | Stories streamed world/model geometry |
| `.lvz` | Stories streamed world/level archive data |
| `.wbl` | Chinatown Wars world/block data |
| `.bsp` | Leeds-family world/scene data on supported titles/platforms |
| `.chk`, `.xtx`, `.tex` | Leeds texture containers, game/platform dependent |
| `.anim` | Leeds animation clips |
| `.col2` | Collision data |
| `.dtz` | Stories runtime-data archive containing model/resource metadata and embedded objects |
| `.img`, `.dir` | Archive/index pair used by GTA titles |
| `.scm` | GTA mission/script bytecode |
| `.gxt` | Text/localization database |


```text
.anim
.at3
.cam
.chk / .xtx
.col2
.cut
.dtz
.ifp
.img / .dir
.irx
.gxt
.lvz
.mdl
.pss
.raw / .sdt
.scm
.vb
.wrld
```

Related tools and research programs include:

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

## Undocumented fields

The following fields and platform variants are not fully documented, yet(you could help):

```text
Complete PSP geometry layout for all model classes
Exact meaning of every geometry-header vertex-parameter flag
Exact structure of every bone-parameter block
Exact runtime interpretation of the packed PS2 skinning weights
All rendering method IDs
All vehicle and cutscene-only frame fields
All platform differences for Chinatown Wars MDL/WBL-related model data
```
