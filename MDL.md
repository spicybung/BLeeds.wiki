# MDL

**MDL** is a model format used by Rockstar Leeds in **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, and related Leeds engine games. It stores meshes, materials, textures, model parts, frame hierarchies, and, for characters, bones and skinning information.

This page documents the known **PS2 and PSP Stories MDL layouts**, the related **WRLD/LVZ model records**, and **Manhunt 2 PC models**. Chinatown Wars and the console versions of Manhunt 2 are included where their format relationships are known.

The file extension alone does not identify the layout. For example, Manhunt 2 PS2/PSP models can have the `.dff` extension without being ordinary RenderWare DFF files. PC Manhunt 2 also uses a different MDL layout from LCS and VCS.

## Contents

1. [Games and file types](#1-games-and-file-types)
2. [How the file is arranged](#2-how-the-file-is-arranged)
3. [Stories MDL file header](#3-stories-mdl-file-header)
4. [Model headers](#4-model-headers)
5. [Clumps, frames and atomics](#5-clumps-frames-and-atomics)
6. [Bone IDs and vehicle frame IDs](#6-bone-ids-and-vehicle-frame-ids)
7. [Textures](#7-textures)
8. [Geometry headers and materials](#8-geometry-headers-and-materials)
9. [PS2 geometry](#9-ps2-geometry)
10. [PSP and WRLD geometry](#10-psp-and-wrld-geometry)
11. [Skinning, animation and coordinates](#11-skinning-animation-and-coordinates)
12. [Manhunt 2 models](#12-manhunt-2-models)
13. [Importing and exporting](#13-importing-and-exporting)
14. [Related formats and research](#14-related-formats-and-research)

---

## 1. Games and file types

### Game and platform differences

The same model parts appear across several Leeds games, but the binary layout is not always identical. The platform determines how the vertices, UVs, materials, and other data are stored.

| Game | Platform | Model data | Important differences |
|---|---|---|---|
| **Liberty City Stories** | PS2 | `.mdl`, WRLD/LVZ model data | PS2 geometry blocks; LCS PS2 frame layout; 22-byte world material rows |
| **Liberty City Stories** | PSP | `.mdl`, WRLD/LVZ model data | PSP geometry arrays; different frame offsets; 10- or 24-byte world material rows |
| **Liberty City Stories** | Android/iOS | Mobile assets | Console MDL records must not be assumed to match mobile model data |
| **Vice City Stories** | PS2 | `.mdl`, WRLD/LVZ model data | PS2 geometry blocks; 30 primary-color material pointers in vehicle headers; 24-byte world material rows |
| **Vice City Stories** | PSP | `.mdl`, WRLD/LVZ model data | PSP geometry arrays; same documented frame offsets as VCS PS2; 24-byte world material rows |
| **Chinatown Wars** | PSP | Leeds model and WBL world data | Its own model and world layouts |
| **Chinatown Wars** | Nintendo DS | Leeds model and world data | DS-specific geometry and storage |
| **Manhunt 2** | PS2 | Leeds models using `.dff` | PS2 geometry; not an ordinary RenderWare DFF |
| **Manhunt 2** | PSP | Leeds models using `.dff` | PSP geometry; not an ordinary RenderWare DFF |
| **Manhunt 2** | PC | MDL model data | Indexed triangles, 180-byte geometry header, 44-byte material rows |
| **Manhunt 2** | Wii | Leeds models | Wii-specific geometry and packing |

### Differences between MDL, WRLD and Manhunt 2 PC

| Part | Stories MDL (PS2) | Stories MDL (PSP) | WRLD / LVZ | Manhunt 2 PC |
|---|---|---|---|---|
| Geometry | PS2 command blocks and triangle strips | PSP geometry arrays and strips | Compact vertex records and strip counts | Triangle index array and per-vertex records |
| Material records | Standard MDL material entries | Platform-specific MDL material entries | Compact rows selected by game/platform | 44-byte material records |
| Texture references | Index into MDL texture list | Index into MDL texture list | Texture ID/hash | Model texture/material reference |
| Positions | Quantized signed integers with scale/translation | Quantized platform-specific data | Usually signed 16-bit coordinates | 32-bit floating-point coordinates |
| Skinning | Bone frames and packed influences | PSP-specific influences | Generally world geometry | Interleaved weights and bone IDs |

**Do not use a PS2 vertex reader to import PSP models.** Even when the frame and material structure looks similar, the vertex stream differs.

### Binary field notation

Every binary layout in this page uses the same four columns:

| Column | Meaning |
|---|---|
| **Offset** | Hexadecimal byte position from the start of the named structure |
| **Size** | Number of bytes occupied by the field |
| **Type** | How to read the stored bytes |
| **Field** | What the value represents |

| Type | Meaning | Type | Meaning |
|---|---|---|---|
| `u8` | Unsigned 8-bit integer | `s8` | Signed 8-bit integer |
| `u16` | Unsigned 16-bit integer | `s16` | Signed 16-bit integer |
| `u32` | Unsigned 32-bit integer | `s32` | Signed 32-bit integer |
| `f16` | Half-precision float | `f32` | 32-bit floating-point number |
| `ptr32` | 32-bit pointer value | `bytes` | Raw bytes or padding |
| `f32[3]` | Three 32-bit floats | `s16[6]` | Six signed 16-bit integers |

Known LCS/VCS and Manhunt 2 PC fields use **little-endian** storage unless a specific section says otherwise. All field offsets are relative to the named structure. A **file offset** is relative to the beginning of the file, while a **pointer** may require relocation before it can be followed.

For example, the word `0x6C018000` is stored on disk as `00 80 01 6C`. Hexadecimal words and the byte sequence seen in a hex editor must not be confused.

---

## 2. How the file is arranged

### Stories MDL structure

A normal LCS/VCS MDL contains a file header, relocation and method tables, and one or more linked model objects. Its mesh data is reached through the model's atomics and geometry pointers.

```text
MDL file
│
├── File header (0x20 bytes)
├── Pointer relocation table
├── Method table
│
└── Model header
    ├── Static object: atomic pointers
    ├── Vehicle: clump, extras, color materials
    ├── Ped: collision pointer, clump
    └── Cutscene model: clump data
         │
         └── Clump
             ├── Root frame
             │   ├── Child/sibling frames
             │   └── Attached atomics
             ├── Atomic list
             │   └── Geometry
             │       ├── Geometry header
             │       ├── Material records
             │       └── Vertex/triangle-strip data
             └── Texture and bone data
```

The order and location of the objects vary between files. The pointers tell the reader where the individual structures are stored; the diagram does not represent their physical order in every file.

### Main structures and sizes

| Structure | Size | Used for |
|---|---:|---|
| Stories MDL file header | `0x20` (32 bytes) | File size, relocation information, method-table information |
| Clump | `0x10` (16 bytes) | Main model frame and atomic list |
| Atomic | `0x34` (52 bytes) | Links a frame to renderable geometry |
| LCS PS2 frame | `0xAC` (172 bytes) | Frame position, hierarchy, name and bone information |
| LCS PSP / VCS PSP / VCS PS2 frame | `0xB0` (176 bytes) | Frame structure with a reserved word at `0x9C` |
| Texture-list header | `0x20` (32 bytes) | Texture names and inverse bone-matrix pointer |
| Stories geometry header | `0x40` (64 bytes) | Bounding volume, counts and coordinate scaling |
| Stories MDL material descriptor | `0x20` (32 bytes) | Texture index and triangle-strip location |
| LCS PS2 WRLD material row | `0x16` (22 bytes) | Texture, strip length, UV scaling, bounds |
| VCS PS2 / VCS PSP WRLD row | `0x18` (24 bytes) | Compact world material record |
| LCS PSP WRLD row | `0x0A` or `0x18` | Short or full world material record |
| Manhunt 2 PC geometry header | `0xB4` (180 bytes) | PC mesh and vertex format information |
| Manhunt 2 PC material row | `0x2C` (44 bytes) | Triangle range, texture and bounds |

### Clumps, frames and atomics

The **clump** is the main model group. A **frame** describes the position and orientation of a part, and can have child frames. An **atomic** connects a frame to the geometry it renders.

A vehicle, for example, can contain one clump with frames for its body, wheels, doors and dummy positions, while atomics attach mesh data to those frames. A pedestrian uses frames as bones and animates skinned geometry through the bone hierarchy.

---

## 3. Stories MDL file header

### File header — `0x20` bytes

LCS and VCS MDL files begin with a 32-byte header. The reported signature is `ldm`; inspect the four actual bytes when identifying the file.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `bytes[4]` | File signature (`ldm` identifier) |
| `0x04` | 4 | `u32` | Reserved, normally zero |
| `0x08` | 4 | `u32` | MDL file/dump size |
| `0x0C` | 4 | `u32` | Size of the data inside the container |
| `0x10` | 4 | `ptr32` | Relocation-table pointer |
| `0x14` | 4 | `u32` | Number of relocation entries |
| `0x18` | 4 | `ptr32` | Method-table pointer |
| `0x1C` | 2 | `u16` | Number of virtual-method entries |
| `0x1E` | 2 | `u16` | Number of rendering-method entries |

### Relocation table

MDL files contain pointers that the game adjusts when loading the model into memory. The relocation table identifies **where those pointer values are stored**. Its entries are not a plain list of every mesh, frame or texture.

| Item | Size | Meaning |
|---|---:|---|
| Table location | 4 bytes in header at `0x10` | Address or offset used to find the relocation table |
| Entry count | 4 bytes in header at `0x14` | Number of pointer locations to process |
| Entry | Build-dependent | Identifies a pointer field to relocate |
| Pointer value at that location | Usually 4 bytes | Local address to adjust when loading |

The precise relocation entry format and pointer base must be established for the target game before writing new relocation tables. The header alone does not show whether every pointer value is measured from file start, the data section, or another base.

For an importer, retain each original pointer value, the byte position of that pointer, and the resolved target. When exporting a moved frame, mesh, or string, update both the pointer value and its relocation entry as needed.

### Method table

The method table has two sections. Their counts are recorded in the file header.

| Section | Count stored at | Purpose |
|---|---|---|
| Virtual methods | `0x1C` | Methods associated with model or runtime objects, especially DTZ objects |
| Rendering methods | `0x1E` | Methods used when rendering geometry |

The rendering method for an atomic is stored at **atomic `+0x24`**. It is not a texture index. A writer should keep method values that it cannot identify.

---

## 4. Model headers

The model header depends on whether the asset is a static object, vehicle, ped or cutscene model. For Stories files, the model's IDE entry can provide the object type and, for static models, the number of atomics.

### Static object — atomic pointer array

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | `4 × N` | `ptr32[N]` | Pointers to the model's atomics |

`N` is supplied by the relevant model definition; it is not contained in this array itself. Multiple atomics can represent separate parts of a single static object.

### Liberty City Stories — vehicle header (`0xD4` documented bytes)

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Main clump |
| `0x04` | 4 | `u32` | Number of vehicle extras |
| `0x08` | 4 | `ptr32` | Pointer to the extra-atomic array |
| `0x0C` | 100 | `ptr32[25]` | Materials changed by primary vehicle color |
| `0x70` | 100 | `ptr32[25]` | Materials changed by secondary vehicle color |

### Vice City Stories — vehicle header (`0xE8` documented bytes)

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Main clump |
| `0x04` | 4 | `u32` | Number of vehicle extras |
| `0x08` | 4 | `ptr32` | Pointer to the extra-atomic array |
| `0x0C` | 120 | `ptr32[30]` | Materials changed by primary vehicle color |
| `0x84` | 100 | `ptr32[25]` | Materials changed by secondary vehicle color |

### Vehicle header differences

| Field | LCS | VCS |
|---|---|---|
| Clump pointer | `0x00` | `0x00` |
| Extra count | `0x04` | `0x04` |
| Extras pointer | `0x08` | `0x08` |
| Primary-color material pointers | 25 entries, `0x0C–0x6F` | 30 entries, `0x0C–0x83` |
| Secondary-color material pointers | 25 entries, `0x70–0xD3` | 25 entries, `0x84–0xE7` |
| Total documented header area | `0xD4` | `0xE8` |

The color arrays store **pointers to materials**, not color values. Extras are separate atomics outside the usual main-clump atomic list. Keep unused material slots and the original extra order when exporting.

### Pedestrian — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Collision data, normally embedded in a standard ped MDL |
| `0x04` | 4 | `ptr32` | Ped clump |

The clump contains the ped's frames and skinned atomics. Bone information is described in [Bone IDs and vehicle frame IDs](#6-bone-ids-and-vehicle-frame-ids) and [Skinning, animation and coordinates](#11-skinning-animation-and-coordinates).

### Cutscene pedestrian and object — `0x10` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 16 | Clump data | Embedded clump structure |

Cutscene models may use different bones and mesh parts from normal pedestrians. Treat the model's own frame list and bone table as the source of its skeleton.

---

## 5. Clumps, frames and atomics

### Clump — `0x10` bytes

The clump owns the main frame and a list of atomics attached to the model.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Clump section ID |
| `0x04` | 4 | `ptr32` | Root/main frame |
| `0x08` | 4 | `ptr32` | First atomic link in the clump list |
| `0x0C` | 4 | `ptr32` | Last atomic link in the clump list |

The atomic list is doubly linked. For an empty list, both list pointers can point back to the list head within the clump. Vehicle extras are normally reached through the vehicle header instead.

### Frame layout differences

Frames contain both matrices and a hierarchy of parents, children and siblings. The lower portion of the frame changes between LCS PS2 and the other documented Stories layouts.

| Field | LCS PS2 offset | LCS PSP / VCS PSP / VCS PS2 offset |
|---|---|---|
| Section ID | `0x00` | `0x00` |
| Parent frame | `0x04` | `0x04` |
| First/last atomic links | `0x08`, `0x0C` | `0x08`, `0x0C` |
| Local matrix | `0x10` | `0x10` |
| Global/second matrix | `0x50` | `0x50` |
| Child frame | `0x90` | `0x90` |
| Sibling frame | `0x94` | `0x94` |
| Root frame | `0x98` | `0x98` |
| Reserved | — | `0x9C` |
| Bone ID | `0x9C` | `0xA0` |
| Bone parameters | `0xA0` | `0xA4` |
| Frame name | `0xA4` | `0xA8` |
| Vehicle frame ID | `0xA8` | `0xAC` |
| **Frame size** | **`0xAC`** | **`0xB0`** |

### Liberty City Stories PS2 frame — `0xAC` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Frame section ID |
| `0x04` | 4 | `ptr32` | Parent frame |
| `0x08` | 4 | `ptr32` | First atomic link attached to this frame |
| `0x0C` | 4 | `ptr32` | Last atomic link attached to this frame |
| `0x10` | 64 | Matrix | Local frame matrix |
| `0x50` | 64 | Matrix | Global/second frame matrix |
| `0x90` | 4 | `ptr32` | First child frame |
| `0x94` | 4 | `ptr32` | Next sibling frame |
| `0x98` | 4 | `ptr32` | Root frame |
| `0x9C` | 4 | `s32` | Bone ID |
| `0xA0` | 4 | `ptr32` | Bone parameters |
| `0xA4` | 4 | `ptr32` | Frame name |
| `0xA8` | 4 | `u32` | Vehicle information-node ID |

### Liberty City Stories PSP / Vice City Stories PS2 and PSP frame — `0xB0` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Frame section ID |
| `0x04` | 4 | `ptr32` | Parent frame |
| `0x08` | 4 | `ptr32` | First atomic link attached to this frame |
| `0x0C` | 4 | `ptr32` | Last atomic link attached to this frame |
| `0x10` | 64 | Matrix | Local frame matrix |
| `0x50` | 64 | Matrix | Global/second frame matrix |
| `0x90` | 4 | `ptr32` | First child frame |
| `0x94` | 4 | `ptr32` | Next sibling frame |
| `0x98` | 4 | `ptr32` | Root frame |
| `0x9C` | 4 | `u32` | Reserved/alignment |
| `0xA0` | 4 | `s32` | Bone ID |
| `0xA4` | 4 | `ptr32` | Bone parameters |
| `0xA8` | 4 | `ptr32` | Frame name |
| `0xAC` | 4 | `u32` | Vehicle information-node ID |

Frames use child and sibling links to describe a hierarchy. Attached atomics are reached through the frame's own atomic list, not just by following clump links.

### Local and global frame matrices

| Offset in frame | Size | Meaning |
|---|---:|---|
| `0x10` | 64 bytes | Transform relative to the parent frame |
| `0x50` | 64 bytes | Second/global transform stored in the model |

For a normal transform hierarchy, the accumulated frame matrix is calculated from parent and local transforms:

```text
global_matrix = parent_global_matrix × local_matrix
```

For skinned LCS models, the second matrix may be identity or may not directly represent the bind pose. Skinning also uses the inverse bone matrices; do not replace those with the frame's second matrix without checking the actual model.

### Atomic — `0x34` bytes

An atomic connects the model's geometry to a frame. It belongs to a **frame list** and, in ordinary clump models, a separate **clump list**.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Atomic section ID |
| `0x04` | 4 | `ptr32` | Parent frame |
| `0x08` | 4 | `ptr32` | Next atomic link in the frame list |
| `0x0C` | 4 | `ptr32` | Previous atomic link in the frame list |
| `0x10` | 4 | `u32` | Unknown/runtime value |
| `0x14` | 4 | `ptr32` | Geometry |
| `0x18` | 4 | `ptr32` | Clump |
| `0x1C` | 4 | `ptr32` | Next atomic link in the clump list |
| `0x20` | 4 | `ptr32` | Previous atomic link in the clump list |
| `0x24` | 4 | `u32` | Rendering method ID |
| `0x28` | 2 | `s16` | IDE/model ID, often `-1` before the game assigns it |
| `0x2A` | 2 | `u16` | Vehicle detachable-part/breakable settings |
| `0x2C` | 4 | `ptr32` | Bone parameters on skinned/cutscene models |
| `0x30` | 4 | `u32` | Unknown/runtime value |

### Frame and clump atomic lists

The atomic's frame links at `0x08` and `0x0C` are different from its clump links at `0x1C` and `0x20`. Both lists must be handled when adding, deleting or moving an atomic.

| List | List head | Next link in atomic | Previous link in atomic | Atomic base from link address |
|---|---|---|---|---|
| Frame's atomics | `frame + 0x08` | `atomic + 0x08` | `atomic + 0x0C` | `link − 0x08` |
| Clump's atomics | `clump + 0x08` | `atomic + 0x1C` | `atomic + 0x20` | `link − 0x1C` |

The final column applies when the stored pointer addresses the **embedded next-link field**, rather than the beginning of the atomic. Check the previous and next links in both directions; stop if a list loops without returning to its head.

**Section identifiers seen in Stories models:**

| Structure | LCS | VCS |
|---|---|---|
| Clump | `0x00000002` | `0x0000AA02` |
| Atomic | `0x01050001`, `0x01000001` | `0x0004AA01` |

These are known values, not a complete list of all valid section identifiers.

---
## 6. Bone IDs and vehicle frame IDs

### Character bones

A ped's frame has a **bone ID** for animation and skinning. The ID is not necessarily the bone's position in the file or its position in the skinning table. An MDL can also contain extra face, jaw, hand or cutscene bones.

### Liberty City Stories — common ped bone IDs

| Frame index | Frame name | Bone ID |
|---:|---|---:|
| 0 | Root | 0 |
| 1 | Pelvis | 1 |
| 2 | Spine | 2 |
| 3 | Spine1 | 3 |
| 4 | Neck | 4 |
| 5 | Head | 5 |
| 6 | Bip01 L Clavicle | 31 |
| 7 | L UpperArm | 32 |
| 8 | L Forearm | 33 |
| 9 | L Hand | 34 |
| 10 | L Finger | 35 |
| 11 | Bip01 R Clavicle | 21 |
| 12 | R UpperArm | 22 |
| 13 | R Forearm | 23 |
| 14 | R Hand | 24 |
| 15 | R Finger | 25 |
| 16 | L Thigh | 41 |
| 17 | L Calf | 42 |
| 18 | L Foot | 43 |
| 19 | L Toe0 | 2000 |
| 20 | R Thigh | 51 |
| 21 | R Calf | 52 |
| 22 | R Foot | 53 |
| 23 | R Toe0 | 2001 |

### Vice City Stories — common ped bone IDs

This body layout includes a jaw bone. Individual ped and cutscene models may use additional frames or a different order.

| Frame index | Frame name | Bone ID |
|---:|---|---:|
| 0 | Root | 0 |
| 1 | Pelvis | 1 |
| 2 | Spine | 2 |
| 3 | Spine1 | 3 |
| 4 | Neck | 4 |
| 5 | Head | 5 |
| 6 | Jaw | 8 |
| 7 | Bip01 L Clavicle | 31 |
| 8 | L UpperArm | 32 |
| 9 | L Forearm | 33 |
| 10 | L Hand | 34 |
| 11 | L Finger | 35 |
| 12 | Bip01 R Clavicle | 21 |
| 13 | R UpperArm | 22 |
| 14 | R Forearm | 23 |
| 15 | R Hand | 24 |
| 16 | R Finger | 25 |
| 17 | L Thigh | 41 |
| 18 | L Calf | 42 |
| 19 | L Foot | 43 |
| 20 | L Toe0 | 2000 |
| 21 | R Thigh | 51 |
| 22 | R Calf | 52 |
| 23 | R Foot | 53 |
| 24 | R Toe0 | 2001 |

Bone IDs are best read from the actual frame records. A character's skinning indices must also match its bone-matrix table; the numbers in these reference tables should not be assigned blindly to a custom skeleton.

### Vehicle information-node IDs

Vehicle frames can describe meshes and dummy positions for wheels, doors, bumpers, wings and other movable parts. The corresponding number is stored in the frame's **vehicle information-node ID** field, at `0xA8` in LCS PS2 or `0xAC` in the other documented Stories frame layout.

| ID | Liberty City Stories | Vice City Stories |
|---:|---|---|
| 0 | Simple frame | Simple frame |
| 1 | `wheel_rf_dummy` | Unknown |
| 2 | `wheel_rm_dummy` | `wheel_rf_dummy` |
| 3 | `wheel_rb_dummy` | `wheel_rm_dummy` |
| 4 | `wheel_lf_dummy` | `wheel_rb_dummy` |
| 5 | `wheel_lm_dummy` | `wheel_lf_dummy` |
| 6 | `wheel_lb_dummy` | `wheel_lm_dummy` |
| 7 | `bump_front_dummy` | `wheel_lb_dummy` |
| 8 | `bump_rear_dummy` | `door_rf_dummy` |
| 9 | `wing_rf_dummy` | `door_rr_dummy` |
| 10 | `wing_rr_dummy` | `door_lf_dummy` |
| 11 | `door_rf_dummy` | `door_lr_dummy` |
| 12 | `door_rr_dummy` | `bump_front_dummy` |
| 13 | `wing_lf_dummy` | `bump_rear_dummy` |
| 14 | `wing_lr_dummy` | `wing_rf_dummy` |
| 15 | `door_lf_dummy` | `wing_lf_dummy` |
| 16 | `door_lr_dummy` | `wing_rr_dummy` |
| 17 | `bonnet_dummy` | `wing_lr_dummy` |
| 18 | `boot_dummy` | `bonnet_dummy` |
| 19 | `windscreen_dummy` | `boot_dummy` |
| 20 | — | `windscreen_dummy` |

The same ID can identify a different part between LCS and VCS. Read the ID using the correct game's table; keep any unknown frame name and ID when exporting.

---

## 7. Textures

### Texture-list header — `0x20` bytes

This structure stores texture-name references and a pointer to the inverse bone matrices used by skinned models. The actual texture images normally come from separate game resources.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Section ID |
| `0x04` | 4 | `u32` | Reserved, normally zero |
| `0x08` | 4 | `u32` | Usually `1` |
| `0x0C` | 4 | `ptr32` | Texture string-list pointer |
| `0x10` | 4 | `u32` | Texture count |
| `0x14` | 4 | `u32` | Texture count, repeated |
| `0x18` | 4 | `ptr32` | Inverse bone-matrix table |
| `0x1C` | 4 | `u32` | Padding/alignment; often `0xAAAAAAAA` |

### How textures are referenced

| Model data | Texture reference | Where the texture is found |
|---|---|---|
| Standard Stories MDL material | Index into MDL texture list | Texture name leads to the corresponding CHK/XTX/TEX resources |
| WRLD / LVZ world material | Texture ID/hash | World texture list or archive mapping |
| Manhunt 2 PC material | Material texture ID and model texture records | PC Manhunt 2 texture resources |

The texture list's count is the number of referenced textures, **not** the number of bones or inverse matrices. Do not use it to determine the size of the bone matrix table. Keep texture spelling and numeric IDs intact when rebuilding a file.

---

## 8. Geometry headers and materials

### Stories geometry header — `0x40` bytes

Every geometry object describes its bounds, vertex data and materials. The scale and translation fields decode the packed vertex coordinates.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `f32` | Bounding sphere center X |
| `0x04` | 4 | `f32` | Bounding sphere center Y |
| `0x08` | 4 | `f32` | Bounding sphere center Z |
| `0x0C` | 4 | `f32` | Bounding sphere radius |
| `0x10` | 4 | `u32` | Material count (low 12 bits) and model size (high 20 bits) |
| `0x14` | 4 | `u32` | Vertex attributes/flags |
| `0x18` | 2 | `u16` | Total vertex count |
| `0x1A` | 2 | `u16` | Offset to first triangle strip |
| `0x1C` | 12 | `s16[6]` | Minimum/maximum bounding-box coordinates |
| `0x28` | 4 | `f32` | X scale |
| `0x2C` | 4 | `f32` | Y scale |
| `0x30` | 4 | `f32` | Z scale |
| `0x34` | 4 | `f32` | X translation |
| `0x38` | 4 | `f32` | Y translation |
| `0x3C` | 4 | `f32` | Z translation |

The combined value at `0x10` is decoded as:

```python
material_count = packed_value & 0xFFF
model_size = packed_value >> 12
```

Positions and bounding-box values use the corresponding scale and translation values:

```text
position = (stored_signed_16_bit_value / 32768.0) × scale + translation
```

The vertex flags indicate which geometry attributes are present, including positions, UVs, vertex colors, normals and skinning. Not every flag is documented for every model type.

### Standard Stories MDL material — `0x20` bytes

A standard MDL material descriptor assigns a texture and a set of triangle strips to a section of geometry.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 12 | 3 values | XYZ / point data; exact purpose not fully established |
| `0x0C` | 4 | Numeric | U texture-coordinate multiplier |
| `0x10` | 4 | Numeric | V texture-coordinate multiplier |
| `0x14` | 4 | `u32` | Material color or unused value |
| `0x18` | 4 | `u32` | Offset to the material's first triangle strip, relative to geometry data |
| `0x1C` | 2 | `u16` | Number of triangle strips |
| `0x1E` | 2 | `u16` | Texture index from the texture list |

The final field occupies bytes `0x1E–0x1F`, making the complete descriptor **32 bytes**. The strip offset is relative to its geometry section, rather than necessarily being a file offset.

A separate rendering material object can also exist in the Leeds object structures. Do not parse that object as this triangle-strip descriptor.

### WRLD and LVZ material differences

World geometry uses shorter material records than normal MDL geometry. Fields and sizes change between platforms.

| Game / platform | Material-list header | Material row | Texture ID | Strip count or size | Bounding box |
|---|---:|---:|---|---|---|
| LCS PS2 | 4 bytes | 22 bytes | `u16` at `0x00` | `u16` at `0x02`, highest bit used as flag | Six `s16` at `0x0A` |
| VCS PS2 | 4 bytes | 24 bytes | `u16` at `0x04` | `u32` at `0x00`, lowest bit used as flag | Six `s16` at `0x0C` |
| LCS PSP | 8 bytes | 10 or 24 bytes | `u16` at `0x00` | `u16` at `0x02`, highest bit used as flag | Only in 24-byte row at `0x0C` |
| VCS PSP | 8 bytes | 24 bytes | `u16` at `0x00` | `u16` at `0x02`, highest bit used as flag | Six `s16` at `0x0C` |

### PS2 WRLD material-list header — `0x04` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Number of materials |
| `0x02` | 2 | `u16` | Size of material section |

### PSP WRLD material-list header — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Number of materials |
| `0x04` | 4 | `f32` | Additional value, often `0.0` for LOD models; influences LCS row form |

### Liberty City Stories PS2 WRLD material — `0x16` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip size/count with flag at bit 15 |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |
| `0x0A` | 12 | `s16[6]` | Bounding box |

Strip size/count without the high flag bit: `raw_value & 0x7FFF`.

### Vice City Stories PS2 WRLD material — `0x18` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Triangle-strip size/count and culling flag in lowest bit |
| `0x04` | 2 | `u16` | Texture ID |
| `0x06` | 2 | `f16` | U multiplier |
| `0x08` | 2 | `f16` | V multiplier |
| `0x0A` | 2 | `u16` | Unknown flags/value |
| `0x0C` | 12 | `s16[6]` | Bounding box |

The main strip-size portion is `raw_value >> 1`; `raw_value & 1` is the culling flag. Confirm the unit of the size field from the geometry record before treating it as a vertex count.

### Liberty City Stories PSP WRLD material — `0x0A` bytes

This shorter row is commonly used when the extra `f32` in the PSP material-list header is zero.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip vertex count and high-bit flag |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |

### Liberty City Stories PSP WRLD material — `0x18` bytes

The longer LCS PSP row is associated with other material-list header values and includes a bounding box.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip vertex count and high-bit flag |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |
| `0x0A` | 2 | `u16` | Additional unknown flags/value |
| `0x0C` | 12 | `s16[6]` | Bounding box |

### Vice City Stories PSP WRLD material — `0x18` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip vertex count and high-bit flag |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |
| `0x0A` | 2 | `u16` | Additional unknown flags/value |
| `0x0C` | 12 | `s16[6]` | Bounding box |

For PSP material rows, the strip count without the high flag bit is `raw_value & 0x7FFF`.

### World geometry bounding boxes

World bounding-box coordinates are signed 16-bit integers. The documented scaling is:

```text
coordinate = (signed_16_bit_value / 32768.0) × model_scale
```

Some world records store translation separately from the material row. Use the matching world's coordinate transform rather than automatically applying normal MDL translations to this formula.

### MDL inside DTZ

DTZ can contain model objects and references alongside model definitions, placement data and texture/resource mapping. The enclosing DTZ record determines how its pointers are resolved. A standalone MDL header should not be assumed to exist at every embedded model offset.

---
## 9. PS2 geometry

### Triangle-strip structure

LCS and VCS PS2 geometry uses triangle strips. A strip contains a series of vertices that form connected triangles. Instead of storing three new vertices for every triangle, each new triangle normally reuses the last two vertices.

The documented stream includes command words for strip setup, attribute blocks and strip termination.

| Word or block | Bytes on disk | Purpose |
|---|---|---|
| `0x6C018000` | `00 80 01 6C` | Beginning of a documented strip sequence |
| Vertex count values | Depends on command | Count appears twice near the strip beginning |
| `0x40404020` | `20 40 40 40` | Technical setup word |
| `0x79` | In command word | Vertex positions |
| `0x76` | In command word | UV coordinates |
| `0x6F` | In command word | LCS/VCS vertex colors |
| `0x6E` | In command word | Manhunt 2 PS2 vertex colors |
| `0x6A` | In command word | Normals |
| `0x6C` | In command word | Skinning |
| `0x14000006` | `06 00 00 14` | Strip end word |

The values above describe 32-bit words and command IDs, **not** an instruction to search the whole file for those byte sequences. The same bytes may occur inside normal vertex data.

### Attribute blocks and alignment

An attribute block contains a command header and its vertex values. Each command can have its own count. Read those counts rather than assuming every strip has identical blocks.

| Attribute | Command ID | Data per vertex | Data size for `N` vertices |
|---|---|---:|---:|
| Position | `0x79` | 6 bytes | `6 × N` |
| UV | `0x76` | 2 bytes | `2 × N` |
| LCS/VCS color | `0x6F` | 2 bytes | `2 × N` |
| Manhunt 2 color | `0x6E` | 4 bytes | `4 × N` |
| Normal | `0x6A` | 3 bytes | `3 × N` |
| Skinning | `0x6C` | 16 bytes | `16 × N` |

These data sizes exclude the **4-byte command header** and any padding. Attribute data is commonly aligned to a four-byte boundary:

```python
raw_size = vertex_count * attribute_stride
aligned_size = (raw_size + 3) & ~3
next_block = data_start + aligned_size
```

Do not discard technical words between commands; they are part of the PS2 stream.

### Position block — `0x79`

Each position is three signed 16-bit coordinates, totaling **6 bytes per vertex**.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `s16` | X |
| `0x02` | 2 | `s16` | Y |
| `0x04` | 2 | `s16` | Z |

Each coordinate is decoded with the matching value from the 64-byte geometry header:

```text
X = (stored_X / 32768.0) × ScaleX + TranslateX
Y = (stored_Y / 32768.0) × ScaleY + TranslateY
Z = (stored_Z / 32768.0) × ScaleZ + TranslateZ
```

The documented position block is followed by technical word `0x50505020` in the common PS2 strip sequence. Read any alignment bytes before advancing to the following command.

### UV block — `0x76`

Each UV coordinate uses **2 bytes per vertex**.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 1 | `u8` | U |
| `0x01` | 1 | `u8` | V |

The common MDL UV scaling is:

```text
U = (stored_U / 128.0) × material_U_multiplier
V = (stored_V / 128.0) × material_V_multiplier
```

Some importer paths use `(value / 255.0) × 2.0` as a near-equivalent mapping. The two formulas are not numerically identical; verify the target model and keep the original integer UVs when possible. WRLD/LVZ commonly uses division by `255.0` instead.

### Liberty City Stories / Vice City Stories vertex colors — `0x6F`

Each prelight color uses **2 bytes per vertex** in RGBA5551 format. It contains five bits for each color channel and one alpha bit.

| Bits | Size | Channel | Range |
|---|---:|---|---|
| `0–4` | 5 bits | Red | `0–31` |
| `5–9` | 5 bits | Green | `0–31` |
| `10–14` | 5 bits | Blue | `0–31` |
| `15` | 1 bit | Alpha | `0` or `1` |

```python
red = (packed_color & 0x001F) * 255 / 31
green = ((packed_color >> 5) & 0x001F) * 255 / 31
blue = ((packed_color >> 10) & 0x001F) * 255 / 31
alpha = 255 if packed_color & 0x8000 else 0
```

The single alpha bit must be preserved on export. Do not write four ordinary 8-bit RGBA bytes in place of the two-byte value.

### Manhunt 2 PS2 vertex colors — `0x6E`

The documented Manhunt 2 color block uses **4 bytes per vertex**, in BGRA order.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 1 | `u8` | Blue |
| `0x01` | 1 | `u8` | Green |
| `0x02` | 1 | `u8` | Red |
| `0x03` | 1 | `u8` | Alpha |

### Normal block — `0x6A`

Each normal uses **3 signed bytes per vertex**.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 1 | `s8` | X |
| `0x01` | 1 | `s8` | Y |
| `0x02` | 1 | `s8` | Z |

```python
normal_component = max(-1.0, stored_signed_byte / 127.0)
```

The minimum signed byte is `-128`; clamping avoids values below `-1.0`. Apply model-axis changes to normals as well as vertex positions. Normals must not receive position translation.

### Skinning block — `0x6C`

Skinned peds and cutscene models store **four bone influences per vertex**, each four bytes. A complete vertex skinning record occupies **16 bytes**.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | Influence | Bone influence 0 |
| `0x04` | 4 | Influence | Bone influence 1 |
| `0x08` | 4 | Influence | Bone influence 2 |
| `0x0C` | 4 | Influence | Bone influence 3 |

**One 4-byte influence:**

| Offset within influence | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 1 | `u8` | Packed bone slot |
| `0x01` | 1 | `u8` | Reserved/unknown |
| `0x02` | 2 | `u16` | Packed weight |

The documented PS2 importer reads the bone slot as:

```python
bone_slot = packed_bone_byte // 4
```

The weight is stored as the **upper 16 bits of a 32-bit floating-point bit pattern**. This is not the same encoding as an IEEE half-precision float. A decoding function for that packed form is:

```python
import struct


def decode_ps2_weight(stored_word):
    float_bits = stored_word << 16
    return struct.unpack("<f", struct.pack("<I", float_bits))[0]
```

For example, a stored weight of `0x3F80` decodes to `1.0` with this representation. Keep the unknown byte, use the model's actual bone list, and check that the four final weights are valid for the target mesh. The exact treatment of special float values and every game revision is not completely documented.

### Triangle-strip winding

A strip with `N` vertices can form up to `N − 2` triangles. The order of two reused vertices alternates for each face, as illustrated below.

| Triangle | Vertex indices |
|---:|---|
| 0 | `(0, 1, 2)` |
| 1 | `(2, 1, 3)` |
| 2 | `(2, 3, 4)` |
| 3 | `(4, 3, 5)` |

```python
def triangle_strip_faces(vertex_count):
    faces = []
    for vertex_index in range(2, vertex_count):
        if vertex_index % 2 == 0:
            face = (vertex_index - 2, vertex_index - 1, vertex_index)
        else:
            face = (vertex_index - 1, vertex_index - 2, vertex_index)
        faces.append(face)
    return faces
```

Repeated vertices can form invisible, zero-area triangles. These are useful for connecting strips or changing strip parity and should not automatically be removed from data intended for export. When creating a Blender mesh, a face can have different UVs, vertex colors and normals at shared corners, so keep each corner's attributes intact.

---

## 10. PSP and WRLD geometry

### PSP MDL geometry

PSP MDL models still use materials, triangle strips, vertex coordinates, UVs and optional normals or skinning, but their layout differs from the PS2 command-block stream.

| Part | PSP MDL |
|---|---|
| Triangle arrangement | Triangle strips |
| Position data | Quantized, decoded using the model's scale/coordinate values |
| UVs and colors | PSP-specific vertex arrays/records |
| Normals | Present where specified by the model's vertex format |
| Skinning | PSP-specific representation on skinned models |
| Material data | Associated texture and strip information |

A complete byte-level layout for **every PSP model class** is not established by the information collected here. Do not invent missing field offsets or decode a PSP stream as PS2 commands just because both contain triangle strips.

### WRLD/LVZ world geometry

WRLD geometry is more compact. The material row supplies the strip size or vertex count, and the geometry is usually stored as tightly packed vertex records. The exact meaning of the length/count field depends on the game and platform.

A common world vertex record is **10 bytes**:

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u8[2]` | U and V coordinates |
| `0x02` | 2 | `u16` | Packed vertex color/prelight |
| `0x04` | 2 | `s16` | X coordinate |
| `0x06` | 2 | `s16` | Y coordinate |
| `0x08` | 2 | `s16` | Z coordinate |

The vertex-data length for this record is:

```text
strip_bytes = vertex_count × 10
```

For other records, use the actual vertex size specified by that platform's stream. A world strip can start immediately after the material list and the following strip can begin at the end of the previous strip, subject to any platform-specific padding.

### Texture and coordinate differences

| Value | Standard MDL | WRLD/LVZ |
|---|---|---|
| Texture reference | Texture-list index | Texture ID/hash |
| Typical PS2 UV scale | `value / 128.0` and material multiplier | `value / 255.0` and material multiplier |
| Position scaling | `s16 / 32768 × scale + translation` | `s16 / 32768 × world/model scale` (plus applicable world transform) |
| Material row | Standard 32-byte descriptor | Platform-specific 10-, 22-, or 24-byte row |
| Strip length | Material strip reference/count and PS2 packet | Material row's count/size field |

World models can also depend on their sector placement and surrounding level data. Preserve the source model's position, material IDs and any world-level transforms when editing or exporting.

---

## 11. Skinning, animation and coordinates

### How skinned models work

A skinned MDL is animated using several related pieces of data:

| Model part | Purpose |
|---|---|
| Frames | The bone hierarchy and each bone's transform |
| Bone IDs | Connect named frames with animation channels |
| Bone parameters | Extra information for particular bones |
| Inverse bone matrices | Restore the relationship between the original mesh and its bones |
| Vertex skinning | Up to four bone influences and weights for each vertex in the documented PS2 record |
| Animation resources | Store the animation tracks applied to the bones |

Animation clips are normally stored separately, including in `.anim` or other game-specific animation banks. The MDL supplies the skeleton and skinning information that makes the animation affect the mesh.

### Animation track matching

For LCS peds, animation channels may be matched by bone ID or by the known order of a compact animation bank. Some body animations use 22 tracks and depend on a defined body-bone order. A missing explicit channel ID does not necessarily mean the animation has no matching frame.

The local frame rotation basis matters, particularly for non-root bones. Applying an animation quaternion under the wrong axis convention can make limbs twist or move in the wrong direction.

### Frame matrices and bind pose

| Data | Meaning |
|---|---|
| Local frame matrix | Position/orientation relative to the parent frame |
| Global/second frame matrix | Additional frame transform stored in the MDL |
| Inverse bone matrix | Correction used when deforming vertices with that bone |
| Vertex weight | Amount that the bone influences the vertex |

Do not substitute a frame's second matrix for the inverse bind matrix simply because it has 16 floats. On skinned LCS models, that matrix may be identity or may not carry the required bind information.

### Coordinate conversion for Blender

Keep the original model coordinates separate from Blender coordinates. Convert **positions, normals, frame matrices, inverse bone matrices and animation transforms** using the same axis convention.

Using a change-of-basis matrix `C`, under a column-vector convention:

```text
position_blender = C × position_mdl
normal_blender   = normal_matrix(C) × normal_mdl
frame_blender    = C × frame_mdl × inverse(C)
```

For row-vector conventions, use the corresponding matrix order. When scale differs between axes, use the inverse-transpose of the linear part of the transform for normals and normalize the result. A reflection/handedness change can require triangle winding to be reversed.

### Common skeleton problems

| Problem | Check |
|---|---|
| Mesh appears in the wrong rest pose | Local transforms, inverse matrices and whether a transform was applied twice |
| Arms or legs twist | Bone order, animation quaternion basis, parent hierarchy |
| Some vertices follow the wrong bone | Packed bone slot versus frame bone ID versus bone table position |
| Toes, jaw or face do not move | Missing bone IDs, missing frames or incorrectly shortened bone list |
| Mesh looks correct until animation plays | Animation track mapping and source coordinate system |
| Skinning works in Blender but not in the game | Packed weights, bone palette and exported inverse matrices |

Keep helper, toe, jaw and face bones when they exist in the source. If the hierarchy changes, update every affected skinning and animation reference.

---
## 12. Manhunt 2 models

### Platforms and extensions

Manhunt 2 uses Leeds-related model structures, but each platform has its own geometry storage. PS2 and PSP models are commonly given the `.dff` extension despite using Leeds model data rather than ordinary RenderWare DFF. The PC version uses its own `.mdl` file structure.

| Platform | Model storage | Geometry arrangement |
|---|---|---|
| PS2 | Leeds model data, commonly `.dff` | PS2-oriented geometry |
| PSP | Leeds model data, commonly `.dff` | PSP-oriented geometry |
| PC | MDL container | Indexed triangles and vertex records |
| Wii | Leeds model data | Wii-specific geometry |

The following binary tables are for **Manhunt 2 PC**, not the console models.

### PC outer file header — `0x20` bytes

A documented PC MDL sample begins with the bytes `4D 44 4C 00`, which spell `MDL` followed by a zero byte. The remaining outer-header fields have not all been identified.

| File offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `bytes[4]` | Signature, `MDL\0` in documented PC samples |
| `0x04` | 28 | `bytes[28]` | Other header fields; not fully identified |

### PC entry-list head — file offset `0x20`

The entry-list head begins immediately after the 32-byte outer header.

| File offset | Size | Type | Field |
|---|---:|---|---|
| `0x20` | 4 | `ptr32` | First entry-index offset / linked-list head in the documented PC layout |

The model-entry list starts from this location. Its links can return to a list head rather than ending with a null pointer. Validate the returned address and stop when the known head is reached.

### PC model-entry index — `0x0C` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Next entry-index record |
| `0x04` | 4 | `u32` | Reserved or undocumented value |
| `0x08` | 4 | `ptr32` | Current model entry |

The documented index traversal uses `0x20` as its head/end marker. Treat this as the rule for that PC layout, not as a universal null-termination rule for other MDL files.

### PC model-entry record — `0x24` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Root bone |
| `0x04` | 16 | `bytes[16]` | Other fields, not fully identified |
| `0x14` | 4 | `ptr32` | Object-list head/index |
| `0x18` | 4 | `ptr32` | First object information record |
| `0x1C` | 4 | `ptr32` | Last object information record |
| `0x20` | 4 | `u32` | Other field, not fully identified |

The root bone starts a named hierarchy of bones and attached objects. In this PC layout, a root bone's name can be reached from `root_bone + 0x18`. This is not the same structure as a Stories frame.

### PC geometry header — `0xB4` (180) bytes

Each geometry object has its own header, material list, triangle indices and vertex records.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Used-texture list |
| `0x04` | 4 | `u32` | Number of textures used |
| `0x08` | 4 | `ptr32` | Bone data; zero if unused |
| `0x0C` | 4 | `u32` | Unknown value |
| `0x10` | 4 | `u32` | Usually `1` |
| `0x14` | 12 | `bytes[12]` | Reserved/padding |
| `0x20` | 4 | `u32` | Geometry signature, `0x0045D454` |
| `0x24` | 4 | `u32` | Model/geometry size |
| `0x28` | 4 | `u32` | Usually zero |
| `0x2C` | 4 | `u32` | Number of material rows |
| `0x30` | 4 | `u32` | Number of triangle indices |
| `0x34` | 16 | `f32[4]` | Bounding sphere X, Y, Z and radius |
| `0x44` | 12 | `f32[3]` | Three values, commonly `1.0`, `1.0`, `1.0` |
| `0x50` | 4 | `u32` | Number of vertices |
| `0x54` | 12 | `bytes[12]` | Reserved/padding |
| `0x60` | 4 | `u32` | Size in bytes of one vertex record (**stride**) |
| `0x64` | 44 | `bytes[44]` | Other geometry values, not fully identified |
| `0x90` | 4 | `u32` | Vertex-format ID / attribute flags |
| `0x94` | 32 | `bytes[32]` | Other values, not fully identified |

The **vertex stride at `0x60`** determines how far to advance from one vertex to the next. Use the format ID at `0x90` to decide which attributes to read, and ensure that every attribute fits inside that stride.

The triangle index count is at `0x30`, not the triangle count. For ordinary triangle lists, every group of three indices forms one face:

```python
triangle_count = index_count // 3
```

A valid ordinary triangle list has an index count divisible by three.

### PC material row — `0x2C` (44) bytes

Each material row describes a range of triangle indices, the assigned texture and the bounds for that material's geometry.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 24 | `f32[6]` | Bounding box, six values |
| `0x18` | 2 | `u16` | Number of indices used by this material |
| `0x1A` | 2 | `u16` | Texture ID |
| `0x1C` | 2 | `u16` | Index start/number of indices to skip; verify units for target model |
| `0x1E` | 14 | `bytes[14]` | Other material data, not fully identified |

The 44-byte Manhunt 2 PC material row is unrelated to the 32-byte Stories MDL strip descriptor. One describes **indexed triangles**; the other describes **triangle strips**.

### PC triangle index array

The material list is followed by triangle indices in the documented geometry arrangement. Each index is a 16-bit unsigned integer.

| Entry | Size | Type | Meaning |
|---|---:|---|---|
| Index `0` | 2 | `u16` | Vertex used at triangle corner 0 |
| Index `1` | 2 | `u16` | Vertex used at triangle corner 1 |
| Index `2` | 2 | `u16` | Vertex used at triangle corner 2 |
| Further entries | 2 each | `u16` | More triangle corners |

Every index must be smaller than the model's vertex count. Material index ranges must also remain inside the full index array.

### PC vertex attributes

PC Manhunt 2 usually stores the attributes for one vertex together, instead of using the PS2 Stories attribute-block layout. The record can contain these fields, in this order:

| Attribute | Size | Type | Meaning |
|---|---:|---|---|
| Position | 12 | `f32[3]` | X, Y, Z |
| Skinning, if used | 20 | Four `f32` and four `u8` | Four weights and four bone IDs |
| Normal | 8 | Three `s16` and 2 bytes | Packed X, Y, Z and extra bytes |
| Vertex color | 4 | `u8[4]` | BGRA color |
| First UV layer | 8 | `f32[2]` | U and V |
| Second UV layer, if used | 8 | `f32[2]` | Additional UV coordinates for overlays or extra textures |

Not every record contains every attribute. The field positions below show how the documented order fits together.

### PC vertex without skinning — example with first UV layer

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 12 | `f32[3]` | Position |
| `0x0C` | 8 | Packed normal | Normal X, Y, Z and two extra bytes |
| `0x14` | 4 | BGRA | Vertex color |
| `0x18` | 8 | `f32[2]` | UV1 |
| `0x20` | 8 | `f32[2]` | UV2, when present |

A record ending at UV1 occupies **32 bytes** by this field order; one with UV2 occupies **40 bytes**. Check the stored stride rather than assuming those sizes for every mesh.

### PC vertex with skinning — example with first UV layer

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 12 | `f32[3]` | Position |
| `0x0C` | 16 | `f32[4]` | Four skin weights |
| `0x1C` | 4 | `u8[4]` | Four bone IDs |
| `0x20` | 8 | Packed normal | Normal X, Y, Z and two extra bytes |
| `0x28` | 4 | BGRA | Vertex color |
| `0x2C` | 8 | `f32[2]` | UV1 |
| `0x34` | 8 | `f32[2]` | UV2, when present |

This field order requires **52 bytes** through UV1, or **60 bytes** through UV2. Use the geometry header's stride to confirm each model's actual record length.

### PC vertex-format IDs

The following IDs identify common sets of vertex attributes. They are useful when interpreting the vertex-format field at geometry `+0x90`.

| Format ID | Attributes | Bytes occupied by the field layouts above |
|---|---|---:|
| `0x52` | Position, normal, BGRA | 24 |
| `0x152` | Position, normal, BGRA, UV1 | 32 |
| `0x252` | Position, normal, BGRA, UV1, UV2 | 40 |
| `0x115E` | Position, skin weights/IDs, normal, BGRA, UV1 | 52 |
| `0x125E` | Position, skin weights/IDs, normal, BGRA, UV1, UV2 | 60 |

These numbers describe the span occupied by the field layouts shown here; the actual vertex stride remains the value written at `+0x60`. Keep any additional bytes in the stored records.

The documented IDs can also be examined through:

```python
format_group = vertex_format_id >> 8
uv_layer_hint = format_group & 0x0F
has_skinning_hint = (format_group & 0x10) != 0
```

Those bits are useful for the listed IDs, but they do not completely describe unknown PC vertex formats.

### PC normal record — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `s16` | X |
| `0x02` | 2 | `s16` | Y |
| `0x04` | 2 | `s16` | Z |
| `0x06` | 2 | `bytes[2]` | Reserved/extra value |

```text
normal = (stored_X, stored_Y, stored_Z) / 32768.0
```

The PC normal record uses signed 16-bit components, unlike Stories PS2 normals, which use signed 8-bit components. Normalize the resulting vector for display where needed, but preserve the original packed values for export.

### Second UV layer and overlays

Some Manhunt 2 PC models carry a second UV layer for additional effects, including blood or body overlays. Keep UV1 and UV2 separate when importing. If the geometry is edited and exported, both sets must continue to match the same vertex indices and material ranges.

---

## 13. Importing and exporting

### Importing an MDL

1. Identify the **game and platform**. Confirm the file header before applying any structure offsets.
2. Read the model header appropriate for the **model type**: static object, vehicle, ped or cutscene object.
3. Resolve the model's pointers and read its **clump, frames and atomics**. Watch for links that point to fields inside another structure rather than the structure's start.
4. Read the **geometry header**. Use the correct material size and geometry format for that game and platform.
5. Decode the **vertex positions, UVs, colors, normals and bone influences** that the geometry actually contains.
6. Find the correct **texture resources**. A texture name or ID is not itself the image pixels.
7. Build the **frame hierarchy and skinning**, using the stored bone IDs and inverse matrices.
8. Validate face winding, UV placement, materials, dummy positions, rest pose and animation playback.

### Exporting an MDL

An exporter must rebuild the file's binary structures, not just save the visible mesh. The following data must remain connected:

| Data | What must be written correctly |
|---|---|
| File header | Sizes, counts and table locations |
| Relocation table | Every pointer field that needs relocation |
| Model header | Correct class and its pointers |
| Clump and frames | Root, parent, child and sibling links |
| Atomics | Frame links, clump links, geometry and rendering method |
| Materials | Correct row size, texture IDs, strip counts or index ranges |
| Vertex data | Correct packing, scaling, stride and alignment |
| Vehicle data | Extras, part IDs and color-material pointers |
| Ped data | Bone IDs, matrices, skin weights and bone references |
| Unidentified fields | Original values when they are not being intentionally changed |

For quantized PS2 positions, invert the original coordinate equation to produce signed 16-bit values:

```python
stored = round((position - translation) * 32768.0 / scale)
stored = max(-32768, min(32767, stored))
```

A zero scale requires special handling; do not divide by zero. After packing, decode the stored value again and check whether its rounding error is acceptable.

For packed normals, apply the target game's normal encoding after converting back to the game's coordinate system. For colors, use RGBA5551 or BGRA as required. For skinning, keep bone slots and influence weights matched to the exported bone table.

### Checking the exported model

| Check | What to verify |
|---|---|
| **Header** | Declared sizes do not exceed the file |
| **Pointers** | All required references lead to valid structures |
| **Lists** | Forward and backward atomic links agree; no unintended loops |
| **Geometry** | Every buffer and material range fits in the file |
| **Faces** | Triangle-strip winding and triangle indices are valid |
| **Textures** | All intended material textures resolve correctly |
| **Vehicle parts** | Wheels, doors, extras and color materials remain assigned |
| **Ped bones** | Full skeleton, skin table and inverse matrices remain consistent |
| **Unchanged data** | Fields outside an edit remain intact where possible |
| **Game loading** | Asset works in the target game, including rendering and animation |

A matching file size alone does not prove that a rebuilt model is correct. Likewise, a different file size is not automatically a problem if the binary structures and resources are complete. Check the actual contents and model behavior.

### Problems and their causes

| Problem | Likely place to check |
|---|---|
| Model is missing an entire mesh part | Atomic list, geometry pointer or model header |
| Model appears enormous or broken apart | Vertex signedness, scale/translation or wrong vertex count |
| Faces disappear depending on viewing angle | Triangle-strip winding or culling flag |
| UVs are stretched or shifted | Byte scale and material UV multipliers |
| Model has wrong vertex colors | RGBA5551 versus BGRA or channel order |
| Textures do not appear | Texture index versus texture ID/hash; missing CHK/XTX/TEX resource |
| Vehicle extras do not appear | Extra-atomic pointer array |
| Door, wheel or bumper is misplaced | Wrong game's vehicle node-ID table or frame transform |
| Ped has additional or missing bones | Frame hierarchy, model-specific bones and bone palette |
| Ped is twisted in an animation | Coordinate conversion, bind matrices or animation channel order |
| Manhunt 2 PC model has broken geometry | Vertex stride, format ID, index buffer or material index ranges |
| Model imports but does not load in game | File header, pointer relocations, rendering methods or missing data |

### Reading a Stories MDL header with Python

The following standalone script reads the 32-byte Stories header and prints the stored values. It only reads the input file; it does not modify it, and it does not assume that every pointer is a plain file offset.

```python
import argparse
import struct
from pathlib import Path


def read_u16(data, offset):
    if offset < 0 or offset + 2 > len(data):
        raise ValueError(f"16-bit field outside file at 0x{offset:X}")
    return struct.unpack_from("<H", data, offset)[0]


def read_u32(data, offset):
    if offset < 0 or offset + 4 > len(data):
        raise ValueError(f"32-bit field outside file at 0x{offset:X}")
    return struct.unpack_from("<I", data, offset)[0]


def inspect_mdl_header(file_path):
    data = file_path.read_bytes()
    if len(data) < 0x20:
        raise ValueError("File is smaller than the 32-byte MDL header")

    signature = data[0x00:0x04]
    fields = [
        ("Reserved", 0x04, read_u32),
        ("Dump size", 0x08, read_u32),
        ("Data size", 0x0C, read_u32),
        ("Relocation table", 0x10, read_u32),
        ("Relocation count", 0x14, read_u32),
        ("Method table", 0x18, read_u32),
        ("Virtual method count", 0x1C, read_u16),
        ("Rendering method count", 0x1E, read_u16),
    ]

    print(f"File: {file_path.name}")
    print(f"Actual file size: {len(data)} bytes")
    print(f"Signature bytes: {signature.hex(' ').upper()}")

    for field_name, offset, reader in fields:
        value = reader(data, offset)
        print(f"0x{offset:02X}  {field_name}: {value} (0x{value:X})")

    declared_size = read_u32(data, 0x08)
    if declared_size != len(data):
        print("Declared file size differs from the extracted file length")


def main():
    parser = argparse.ArgumentParser(description="Read an LCS/VCS MDL file header")
    parser.add_argument("mdl_file", type=Path, help="Path to an extracted MDL file")
    arguments = parser.parse_args()
    inspect_mdl_header(arguments.mdl_file)


if __name__ == "__main__":
    main()
```

Save it as `mdl_header.py` and run:

```text
python mdl_header.py example.mdl
```

---

## 14. Related formats and research

### Files used alongside MDL

| Extension | Purpose |
|---|---|
| `.mdl` | LCS/VCS models and some other Leeds model records |
| `.dff` | Manhunt 2 PS2/PSP model files; not ordinary RenderWare DFF in this case |
| `.wrld` | Streamed world geometry |
| `.lvz` | World/level resource archive |
| `.img`, `.dir` | Archive files and indexes |
| `.dtz` | Resource definitions, embedded objects and related model information |
| `.chk`, `.xtx`, `.tex` | Texture resource formats; varies by game/platform |
| `.anim`, `.ifp` | Animation data |
| `.col2` | Collision data |
| `.wbl` | Chinatown Wars world/block records |
| `.bsp` | World/scene data in supported games |

### MDL research still to be documented

The following parts need more original game files, byte comparisons, or loader information before complete field layouts can be given.

| Area | Missing information |
|---|---|
| PSP MDL geometry | Complete per-model vertex and strip records |
| Stories pointer relocation | Full entry format and pointer-base rules for each build |
| Stories method tables | Every rendering method and its stored entry structure |
| Geometry attribute flags | Meaning of all individual bits on every supported platform |
| PS2 commands | All command words, unusual packet orders and alignment cases |
| PS2 skinning | Full bone palette rules and remaining packed-influence byte |
| Bone parameters | Complete fields and their connection to inverse bind matrices |
| Cutscene models | Additional per-model bone and rendering settings |
| Chinatown Wars | Full PSP and DS model/WBL layouts |
| Manhunt 2 PS2/PSP/Wii | Complete platform-specific model and geometry layouts |
| WRLD/LVZ | Every row variant, count unit and culling behavior |
| DTZ | All embedded model records and resource links |

When documenting a new field, include the **game, platform, model type, structure offset, field size, example bytes, decoded value and the file used for verification**. Keep unrecognized bytes unchanged when rebuilding models.

### Research credits

- **J-Fox** — early PSP MDL research, including a model viewer that could read geometry, UVs and texture information.
- **AK-73 (Alex)** — PS2 LCS/VCS MDL research and the 3ds Max importer, including frame, strip and skinning decoding.
- GTA Stories, Manhunt and Leeds engine modders who have shared documentation, extracted assets and tools.

### Technical references

- [AK-73 PS2 Stories MDL importer source](https://github.com/spicybung/MDL_importer)
- [AK-73's 3ds Max importer release](https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html)
- [Grand Theft Wiki — Leeds Engine](https://www.grandtheftwiki.com/Leeds_Engine)
- [Manhunt 2 PC MDL format](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html)
- [Manhunt Wiki — MDL](https://manhuntgame.fandom.com/wiki/MDL)
- [MDL Viewer (PSP Stories)](https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html)
