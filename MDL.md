# MDL

MDL is a Rockstar Leeds model format used in **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, **Grand Theft Auto: Chinatown Wars**, and **Manhunt 2**. The data includes model parts, materials, frames, meshes and, for characters, bones and skinning.

The file layout depends on the game and platform. The documented structures are arranged below by game, with separate PS2, PSP, PC, DS and Wii information.

## Contents

- [Binary field notation](#binary-field-notation)
- [Grand Theft Auto: Liberty City Stories](#grand-theft-auto-liberty-city-stories)
  - [MDL file header](#lcs-mdl-file-header)
  - [Model classes](#lcs-model-classes)
  - [Clumps, frames and atomics](#lcs-clumps-frames-and-atomics)
  - [Materials and textures](#lcs-materials-and-textures)
  - [PS2 geometry](#lcs-ps2-geometry)
  - [PSP geometry](#lcs-psp-geometry)
  - [WRLD and LVZ](#lcs-wrld-and-lvz)
  - [Bones and vehicle nodes](#lcs-bones-and-vehicle-nodes)
  - [Skinning and animation](#lcs-skinning-and-animation)
- [Grand Theft Auto: Vice City Stories](#grand-theft-auto-vice-city-stories)
  - [LCS and VCS layout differences](#vcs-layout-differences)
  - [Model and frame structures](#vcs-model-and-frame-structures)
  - [PS2 and PSP geometry](#vcs-ps2-and-psp-geometry)
  - [WRLD and LVZ](#vcs-wrld-and-lvz)
  - [Bones and vehicle nodes](#vcs-bones-and-vehicle-nodes)
- [Grand Theft Auto: Chinatown Wars](#grand-theft-auto-chinatown-wars)
- [Manhunt 2](#manhunt-2)
  - [PS2 and PSP](#mh2-ps2-and-psp)
  - [PC file layout](#mh2-pc-file-layout)
  - [PC geometry](#mh2-pc-geometry)
  - [Wii](#mh2-wii)
- [Importing and exporting](#importing-and-exporting)
- [Related formats](#related-formats)
- [Research credits](#research-credits)

## Binary field notation

Binary offsets are hexadecimal and relative to the start of the named structure, unless the table states **file offset**. Sizes are in bytes. Multi-byte fields in the documented Stories and Manhunt 2 PC layouts are little-endian.

| Type | Description | Type | Description |
|---|---|---|---|
| `u8` | Unsigned 8-bit integer | `s8` | Signed 8-bit integer |
| `u16` | Unsigned 16-bit integer | `s16` | Signed 16-bit integer |
| `u32` | Unsigned 32-bit integer | `s32` | Signed 32-bit integer |
| `f16` | Half-precision float | `f32` | Single-precision float |
| `ptr32` | 32-bit pointer field | `bytes[n]` | Raw bytes, `n` bytes |
| `f32[n]` | Array of 32-bit floats | `s16[n]` | Array of signed 16-bit integers |

| Table column | Description |
|---|---|
| **Offset** | Byte offset from the named structure's beginning |
| **Size** | Number of bytes |
| **Type** | Stored data type |
| **Field** | Field name or function |

MDL pointers may need relocation before use. A 32-bit word such as `0x6C018000` is stored in little-endian order as `00 80 01 6C`.

## Grand Theft Auto: Liberty City Stories

### Platforms and model files

| Platform | Model data | Geometry | WRLD material size |
|---|---|---|---|
| PS2 | `.mdl`, world data in WRLD/LVZ | PS2 command blocks and triangle strips | 22 bytes |
| PSP | `.mdl`, world data in WRLD/LVZ | PSP vertex records and triangle strips | 10 or 24 bytes |
| Android / iOS | Mobile game resources | Mobile-specific data | — |

### MDL layout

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

The **clump** is the main model group. A **frame** describes the position and orientation of a part, and can have child frames. An **atomic** connects a frame to the geometry it renders.

A vehicle, for example, can contain one clump with frames for its body, wheels, doors and dummy positions, while atomics attach mesh data to those frames. A pedestrian uses frames as bones and animates skinned geometry through the bone hierarchy.

---

### LCS MDL file header

LCS and VCS MDL files begin with this 32-byte header. The signature is recorded as `ldm`.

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

#### Pointer relocation table

MDL files contain pointers that the game adjusts when loading the model into memory. The relocation table identifies **where those pointer values are stored**. Its entries are not a plain list of every mesh, frame or texture.

| Item | Size | Meaning |
|---|---:|---|
| Table location | 4 bytes in header at `0x10` | Address or offset used to find the relocation table |
| Entry count | 4 bytes in header at `0x14` | Number of pointer locations to process |
| Entry | Build-dependent | Identifies a pointer field to relocate |
| Pointer value at that location | Usually 4 bytes | Local address to adjust when loading |

The precise relocation entry format and pointer base must be established for the target game before writing new relocation tables. The header alone does not show whether every pointer value is measured from file start, the data section, or another base.

For an importer, retain each original pointer value, the byte position of that pointer, and the resolved target. When exporting a moved frame, mesh, or string, update both the pointer value and its relocation entry as needed.

#### Method table

The method table has two sections. Their counts are recorded in the file header.

| Section | Count stored at | Purpose |
|---|---|---|
| Virtual methods | `0x1C` | Methods associated with model or runtime objects, especially DTZ objects |
| Rendering methods | `0x1E` | Methods used when rendering geometry |

The rendering method for an atomic is stored at **atomic `+0x24`**. It is not a texture index. A writer should keep method values that it cannot identify.

---

### LCS model classes

The model header depends on the asset type: static object, vehicle, pedestrian or cutscene model.

#### Static object

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | `4 × N` | `ptr32[N]` | Pointers to the model's atomics |

`N` is supplied by the relevant model definition; it is not contained in this array itself. Multiple atomics can represent separate parts of a single static object.

#### Vehicle header — `0xD4` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Main clump |
| `0x04` | 4 | `u32` | Number of vehicle extras |
| `0x08` | 4 | `ptr32` | Pointer to the extra-atomic array |
| `0x0C` | 100 | `ptr32[25]` | Materials changed by primary vehicle color |
| `0x70` | 100 | `ptr32[25]` | Materials changed by secondary vehicle color |

#### Pedestrian header — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Collision data, normally embedded in a standard ped MDL |
| `0x04` | 4 | `ptr32` | Ped clump |

The clump contains the ped's frames and skinned atomics. Bone information is described in [LCS bones and vehicle nodes](#lcs-bones-and-vehicle-nodes) and [LCS skinning and animation](#lcs-skinning-and-animation).

#### Cutscene model header — `0x10` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 16 | Clump data | Embedded clump structure |

Cutscene models may use different bones and mesh parts from normal pedestrians. Treat the model's own frame list and bone table as the source of its skeleton.

---

### LCS clumps, frames and atomics

A clump contains a frame hierarchy and a list of atomics. Frames attach mesh parts; atomics link each part to geometry.

#### Clump — `0x10` bytes

The clump owns the main frame and a list of atomics attached to the model.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Clump section ID |
| `0x04` | 4 | `ptr32` | Root/main frame |
| `0x08` | 4 | `ptr32` | First atomic link in the clump list |
| `0x0C` | 4 | `ptr32` | Last atomic link in the clump list |

The atomic list is doubly linked. For an empty list, both list pointers can point back to the list head within the clump. Vehicle extras are normally reached through the vehicle header instead.

#### PS2 frame — `0xAC` bytes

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

#### PSP frame — `0xB0` bytes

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

#### Frame matrices

| Offset in frame | Size | Meaning |
|---|---:|---|
| `0x10` | 64 bytes | Transform relative to the parent frame |
| `0x50` | 64 bytes | Second/global transform stored in the model |

For a normal transform hierarchy, the accumulated frame matrix is calculated from parent and local transforms:

```text
global_matrix = parent_global_matrix × local_matrix
```

For skinned LCS models, the second matrix may be identity or may not directly represent the bind pose. Skinning also uses the inverse bone matrices; do not replace those with the frame's second matrix without checking the actual model.

#### Atomic — `0x34` bytes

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

#### Atomic lists

The atomic's frame links at `0x08` and `0x0C` are different from its clump links at `0x1C` and `0x20`. Both lists must be handled when adding, deleting or moving an atomic.

| List | List head | Next link in atomic | Previous link in atomic | Atomic base from link address |
|---|---|---|---|---|
| Frame's atomics | `frame + 0x08` | `atomic + 0x08` | `atomic + 0x0C` | `link − 0x08` |
| Clump's atomics | `clump + 0x08` | `atomic + 0x1C` | `atomic + 0x20` | `link − 0x1C` |

The final column applies when the stored pointer addresses the **embedded next-link field**, rather than the beginning of the atomic. Check the previous and next links in both directions; stop if a list loops without returning to its head.

#### LCS section IDs

| Structure | Section ID |
|---|---|
| Clump | `0x00000002` |
| Atomic | `0x01050001` or `0x01000001` |

### LCS materials and textures

#### Texture-list header — `0x20` bytes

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

#### Texture references

| Model data | Texture reference | Where the texture is found |
|---|---|---|
| Standard Stories MDL material | Index into MDL texture list | Texture name leads to the corresponding CHK/XTX/TEX resources |
| WRLD / LVZ world material | Texture ID/hash | World texture list or archive mapping |
| Manhunt 2 PC material | Material texture ID and model texture records | PC Manhunt 2 texture resources |

The texture list's count is the number of referenced textures, **not** the number of bones or inverse matrices. Do not use it to determine the size of the bone matrix table. Keep texture spelling and numeric IDs intact when rebuilding a file.

---

#### Geometry header — `0x40` bytes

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

#### MDL material row — `0x20` bytes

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

### LCS PS2 geometry

PS2 geometry is stored in triangle strips with position, UV, prelight, normal and skinning blocks. The material row identifies the strips for each material.

#### Triangle-strip commands

LCS PS2 geometry uses triangle strips. A strip contains a series of vertices that form connected triangles. Instead of storing three new vertices for every triangle, each new triangle normally reuses the last two vertices.

The documented stream includes command words for strip setup, attribute blocks and strip termination.

| Word or block | Bytes on disk | Purpose |
|---|---|---|
| `0x6C018000` | `00 80 01 6C` | Beginning of a documented strip sequence |
| Vertex count values | Depends on command | Count appears twice near the strip beginning |
| `0x40404020` | `20 40 40 40` | Technical setup word |
| `0x79` | In command word | Vertex positions |
| `0x76` | In command word | UV coordinates |
| `0x6F` | In command word | LCS/VCS vertex colors |
| `0x6A` | In command word | Normals |
| `0x6C` | In command word | Skinning |
| `0x14000006` | `06 00 00 14` | Strip end word |

These are command words and attribute IDs used in the strip stream.

#### Attribute blocks

An attribute block contains a command header and its vertex values. Each command can have its own count. Read those counts rather than assuming every strip has identical blocks.

| Attribute | Command ID | Data per vertex | Data size for `N` vertices |
|---|---|---:|---:|
| Position | `0x79` | 6 bytes | `6 × N` |
| UV | `0x76` | 2 bytes | `2 × N` |
| LCS/VCS color | `0x6F` | 2 bytes | `2 × N` |
| Normal | `0x6A` | 3 bytes | `3 × N` |
| Skinning | `0x6C` | 16 bytes | `16 × N` |

These data sizes exclude the **4-byte command header** and any padding. Attribute data is commonly aligned to a four-byte boundary:

```python
raw_size = vertex_count * attribute_stride
aligned_size = (raw_size + 3) & ~3
next_block = data_start + aligned_size
```

Do not discard technical words between commands; they are part of the PS2 stream.

#### Position block — `0x79`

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

#### UV block — `0x76`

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

#### Vertex colors — `0x6F`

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

#### Normal block — `0x6A`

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

#### Skinning block — `0x6C`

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

#### Triangle-strip winding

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

### LCS PSP geometry

PSP MDL models still use materials, triangle strips, vertex coordinates, UVs and optional normals or skinning, but their layout differs from the PS2 command-block stream.

| Part | PSP MDL |
|---|---|
| Triangle arrangement | Triangle strips |
| Position data | Quantized, decoded using the model's scale/coordinate values |
| UVs and colors | PSP-specific vertex arrays/records |
| Normals | Present where specified by the model's vertex format |
| Skinning | PSP-specific representation on skinned models |
| Material data | Associated texture and strip information |

The full PSP vertex-record layout varies by model class.

### LCS WRLD and LVZ

LCS world geometry uses material rows containing texture IDs, strip sizes and UV multipliers. The binary records differ between PS2 and PSP.

| Field | LCS PS2 | LCS PSP |
|---|---|---|
| Material-list header | 4 bytes | 8 bytes |
| Material row | 22 bytes | 10 or 24 bytes |
| Texture ID | `u16` at `+0x00` | `u16` at `+0x00` |
| Strip size/count | `u16` at `+0x02` | `u16` at `+0x02` |
| UV multipliers | Two `f16` at `+0x04` | Two `f16` at `+0x04` |
| Bounds | Six `s16` at `+0x0A` | Six `s16` at `+0x0C` in 24-byte rows |

#### PS2 WRLD material-list header — `0x04` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Number of materials |
| `0x02` | 2 | `u16` | Size of material section |

#### PS2 WRLD material row — `0x16` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip size/count with flag at bit 15 |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |
| `0x0A` | 12 | `s16[6]` | Bounding box |

Strip size/count without the high flag bit: `raw_value & 0x7FFF`.

#### PSP WRLD material-list header — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Number of materials |
| `0x04` | 4 | `f32` | Additional value, often `0.0` for LOD models; influences LCS row form |

#### PSP WRLD material row — `0x0A` bytes

This shorter row is commonly used when the extra `f32` in the PSP material-list header is zero.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Texture ID |
| `0x02` | 2 | `u16` | Triangle-strip vertex count and high-bit flag |
| `0x04` | 2 | `f16` | U multiplier |
| `0x06` | 2 | `f16` | V multiplier |
| `0x08` | 2 | `u16` | Unknown flags/value |

#### PSP WRLD material row — `0x18` bytes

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

#### WRLD vertex record — `0x0A` bytes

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

#### WRLD coordinates

World bounding-box coordinates are signed 16-bit integers. The documented scaling is:

```text
coordinate = (signed_16_bit_value / 32768.0) × model_scale
```

Some world records store translation separately from the material row. Use the matching world's coordinate transform rather than automatically applying normal MDL translations to this formula.

#### Models in DTZ

DTZ can contain model objects and references alongside model definitions, placement data and texture/resource mapping. The enclosing DTZ record determines how its pointers are resolved. A standalone MDL header should not be assumed to exist at every embedded model offset.

---

### LCS bones and vehicle nodes

#### Ped bone IDs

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

#### Vehicle information-node IDs

In LCS PS2 frames the information-node ID is at `+0xA8`; in LCS PSP frames it is at `+0xAC`.

| ID | Frame or dummy |
|---:|---|
| 0 | Simple frame |
| 1 | `wheel_rf_dummy` |
| 2 | `wheel_rm_dummy` |
| 3 | `wheel_rb_dummy` |
| 4 | `wheel_lf_dummy` |
| 5 | `wheel_lm_dummy` |
| 6 | `wheel_lb_dummy` |
| 7 | `bump_front_dummy` |
| 8 | `bump_rear_dummy` |
| 9 | `wing_rf_dummy` |
| 10 | `wing_rr_dummy` |
| 11 | `door_rf_dummy` |
| 12 | `door_rr_dummy` |
| 13 | `wing_lf_dummy` |
| 14 | `wing_lr_dummy` |
| 15 | `door_lf_dummy` |
| 16 | `door_lr_dummy` |
| 17 | `bonnet_dummy` |
| 18 | `boot_dummy` |
| 19 | `windscreen_dummy` |
| 20 | — |

### LCS skinning and animation

#### Skinned models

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

#### Animation tracks

For LCS peds, animation channels may be matched by bone ID or by the known order of a compact animation bank. Some body animations use 22 tracks and depend on a defined body-bone order. A missing explicit channel ID does not necessarily mean the animation has no matching frame.

The local frame rotation basis matters, particularly for non-root bones. Applying an animation quaternion under the wrong axis convention can make limbs twist or move in the wrong direction.

#### Bone matrices

| Data | Meaning |
|---|---|
| Local frame matrix | Position/orientation relative to the parent frame |
| Global/second frame matrix | Additional frame transform stored in the MDL |
| Inverse bone matrix | Correction used when deforming vertices with that bone |
| Vertex weight | Amount that the bone influences the vertex |

Do not substitute a frame's second matrix for the inverse bind matrix simply because it has 16 floats. On skinned LCS models, that matrix may be identity or may not carry the required bind information.

#### Model coordinates

Keep the original model coordinates separate from Blender coordinates. Convert **positions, normals, frame matrices, inverse bone matrices and animation transforms** using the same axis convention.

Using a change-of-basis matrix `C`, under a column-vector convention:

```text
position_blender = C × position_mdl
normal_blender   = normal_matrix(C) × normal_mdl
frame_blender    = C × frame_mdl × inverse(C)
```

For row-vector conventions, use the corresponding matrix order. When scale differs between axes, use the inverse-transpose of the linear part of the transform for normals and normalize the result. A reflection/handedness change can require triangle winding to be reversed.

## Grand Theft Auto: Vice City Stories

### Platforms and model files

| Platform | Model data | Geometry | WRLD material size |
|---|---|---|---|
| PS2 | `.mdl`, WRLD/LVZ model data | PS2 triangle strips | 24 bytes |
| PSP | `.mdl`, WRLD/LVZ model data | PSP triangle strips | 24 bytes |

VCS uses the Stories MDL container, clump, atomic, texture list and 64-byte geometry header. Their binary field layouts appear in the [LCS documentation](#grand-theft-auto-liberty-city-stories).

### VCS layout differences

| Binary structure | LCS PS2 | LCS PSP | VCS PS2 | VCS PSP |
|---|---:|---:|---:|---:|
| MDL container header | `0x20` | `0x20` | `0x20` | `0x20` |
| Clump | `0x10` | `0x10` | `0x10` | `0x10` |
| Frame | `0xAC` | `0xB0` | `0xB0` | `0xB0` |
| Atomic | `0x34` | `0x34` | `0x34` | `0x34` |
| Geometry header | `0x40` | `0x40` | `0x40` | `0x40` |
| Standard MDL material row | `0x20` | `0x20` | `0x20` | `0x20` |
| Vehicle primary material pointers | 25 | 25 | 30 | 30 |
| Vehicle secondary material pointers | 25 | 25 | 25 | 25 |
| WRLD material row | `0x16` | `0x0A` or `0x18` | `0x18` | `0x18` |

#### Frame field offsets

| Field | LCS PS2 | LCS PSP / VCS PS2 / VCS PSP |
|---|---|---|
| Bone ID | `0x9C` | `0xA0` |
| Bone parameters | `0xA0` | `0xA4` |
| Frame name | `0xA4` | `0xA8` |
| Vehicle information-node ID | `0xA8` | `0xAC` |

### VCS model and frame structures

#### Vehicle header — `0xE8` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Main clump |
| `0x04` | 4 | `u32` | Number of vehicle extras |
| `0x08` | 4 | `ptr32` | Pointer to the extra-atomic array |
| `0x0C` | 120 | `ptr32[30]` | Materials changed by primary vehicle color |
| `0x84` | 100 | `ptr32[25]` | Materials changed by secondary vehicle color |

#### PS2 and PSP frame — `0xB0` bytes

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

#### Model and atomic records

The static object, pedestrian, cutscene model, clump and atomic records have the [Stories layouts documented under LCS](#lcs-model-classes). The VCS clump and atomic section identifiers include:

| Structure | Section ID |
|---|---|
| Clump | `0x0000AA02` |
| Atomic | `0x0004AA01` |

### VCS PS2 and PSP geometry

The VCS geometry header and MDL material records use the Stories layout. PS2 streams contain the position, UV, color, normal and skinning block IDs listed below; the byte layouts and decoding formulas are in [LCS PS2 geometry](#lcs-ps2-geometry).

| PS2 block | Attribute | Data per vertex | Stored type |
|---|---|---:|---|
| `0x79` | Position | 6 bytes | Three `s16` |
| `0x76` | UV | 2 bytes | Two `u8` |
| `0x6F` | Prelight | 2 bytes | `RGBA5551` |
| `0x6A` | Normal | 3 bytes | Three `s8` |
| `0x6C` | Skinning | 16 bytes | Four 4-byte influences |

VCS PSP geometry uses PSP vertex arrays and strips. MDL geometry contains the same kinds of attributes, stored in the PSP layout rather than the PS2 command stream.

### VCS WRLD and LVZ

Both VCS platforms use 24-byte WRLD material rows, with different field positions.

| Field | VCS PS2 offset | VCS PSP offset |
|---|---|---|
| Strip size/count | `0x00` (`u32`) | `0x02` (`u16`) |
| Texture ID | `0x04` (`u16`) | `0x00` (`u16`) |
| U multiplier | `0x06` (`f16`) | `0x04` (`f16`) |
| V multiplier | `0x08` (`f16`) | `0x06` (`f16`) |
| Flags | `0x0A` (`u16`) | `0x08`, `0x0A` (`u16`) |
| Bounding box | `0x0C` (`s16[6]`) | `0x0C` (`s16[6]`) |

#### PS2 WRLD material-list header — `0x04` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u16` | Number of materials |
| `0x02` | 2 | `u16` | Size of material section |

#### PS2 WRLD material row — `0x18` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Triangle-strip size/count and culling flag in lowest bit |
| `0x04` | 2 | `u16` | Texture ID |
| `0x06` | 2 | `f16` | U multiplier |
| `0x08` | 2 | `f16` | V multiplier |
| `0x0A` | 2 | `u16` | Unknown flags/value |
| `0x0C` | 12 | `s16[6]` | Bounding box |

The main strip-size portion is `raw_value >> 1`; `raw_value & 1` is the culling flag. Confirm the unit of the size field from the geometry record before treating it as a vertex count.

#### PSP WRLD material-list header — `0x08` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `u32` | Number of materials |
| `0x04` | 4 | `f32` | Additional value, often `0.0` for LOD models; influences LCS row form |

#### PSP WRLD material row — `0x18` bytes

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

#### WRLD vertices

A common WRLD vertex record contains a UV pair, a prelight color and three signed 16-bit positions.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 2 | `u8[2]` | U, V |
| `0x02` | 2 | `u16` | Packed prelight |
| `0x04` | 2 | `s16` | X |
| `0x06` | 2 | `s16` | Y |
| `0x08` | 2 | `s16` | Z |

The WRLD material row supplies the strip size/count and texture ID. Sector transforms supply the world position.

### VCS bones and vehicle nodes

#### Ped bone IDs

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

#### Vehicle information-node IDs

VCS uses the `+0xAC` field in its PS2 and PSP frame layouts.

| ID | Frame or dummy |
|---:|---|
| 0 | Simple frame |
| 1 | Unknown |
| 2 | `wheel_rf_dummy` |
| 3 | `wheel_rm_dummy` |
| 4 | `wheel_rb_dummy` |
| 5 | `wheel_lf_dummy` |
| 6 | `wheel_lm_dummy` |
| 7 | `wheel_lb_dummy` |
| 8 | `door_rf_dummy` |
| 9 | `door_rr_dummy` |
| 10 | `door_lf_dummy` |
| 11 | `door_lr_dummy` |
| 12 | `bump_front_dummy` |
| 13 | `bump_rear_dummy` |
| 14 | `wing_rf_dummy` |
| 15 | `wing_lf_dummy` |
| 16 | `wing_rr_dummy` |
| 17 | `wing_lr_dummy` |
| 18 | `bonnet_dummy` |
| 19 | `boot_dummy` |
| 20 | `windscreen_dummy` |

### VCS skinning and animation

Ped and cutscene frames contain bone IDs, bone parameters and the inverse matrices used with skinned vertices. VCS PS2 geometry uses the `0x6C` skinning block. Animation is supplied by the game's animation resources.

| MDL data | Purpose |
|---|---|
| Frame hierarchy | Bone transforms and parent/child links |
| Bone IDs | Animation channel association |
| Inverse bone matrices | Bind transforms |
| Skinning block | Bone slots and weights per vertex |
| Animation data | Local movement and rotation tracks |

## Grand Theft Auto: Chinatown Wars

Chinatown Wars uses Leeds-derived model and world formats, including MDL/WBL-related data. Its PSP and Nintendo DS resources use separate geometry storage.

### Platforms and model data

| Platform | Model/world data | Geometry |
|---|---|---|
| PSP | Leeds model records and WBL world blocks | PSP-specific geometry records |
| Nintendo DS | Leeds model and world data | DS-specific geometry records |

### Model and world records

| Data | PSP | Nintendo DS |
|---|---|---|
| Model objects | Leeds-derived model structures | DS model structures |
| World geometry | WBL/world records | DS world data |
| Texture references | Platform-specific | Platform-specific |
| Vertex positions | PSP vertex packing | DS vertex packing |
| Materials | PSP material layout | DS material layout |

### Binary layout

The available CTW research identifies the model and world data families, but does not yet supply verified field offsets for the PSP or Nintendo DS model headers, material rows, vertex records or WBL blocks.

## Manhunt 2

Manhunt 2 uses Leeds-related model data with platform-specific file layouts. PS2 and PSP models are commonly stored as `.dff`, while the documented PC models use an `.mdl` container.

### Platforms and extensions

| Platform | Model form | Geometry |
|---|---|---|
| PS2 | Leeds `.dff` model files | PS2 geometry blocks |
| PSP | Leeds `.dff` model files | PSP vertex records |
| PC | `.mdl` | Indexed triangle geometry |
| Wii | Leeds model data | Wii geometry records |

### MH2 PS2 and PSP

The PS2 and PSP versions use Leeds model structures with geometry stored for their respective renderers.

| Data | PS2 | PSP |
|---|---|---|
| Common model extension | `.dff` | `.dff` |
| Geometry | PS2 command/attribute blocks | PSP vertex records |
| Prelight/color | BGRA in the documented PS2 `0x6E` block | PSP-specific records |
| Bone data | Skeleton and skinning | Skeleton and skinning |

#### PS2 vertex color block — `0x6E`

The documented Manhunt 2 color block uses **4 bytes per vertex**, in BGRA order.

| Offset within vertex | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 1 | `u8` | Blue |
| `0x01` | 1 | `u8` | Green |
| `0x02` | 1 | `u8` | Red |
| `0x03` | 1 | `u8` | Alpha |

### MH2 PC file layout

#### Outer file header — `0x20` bytes

A documented PC MDL sample begins with the bytes `4D 44 4C 00`, which spell `MDL` followed by a zero byte. The remaining outer-header fields have not all been identified.

| File offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `bytes[4]` | Signature, `MDL\0` in documented PC samples |
| `0x04` | 28 | `bytes[28]` | Other header fields; not fully identified |

#### Entry-list head — file offset `0x20`

The entry-list head begins immediately after the 32-byte outer header.

| File offset | Size | Type | Field |
|---|---:|---|---|
| `0x20` | 4 | `ptr32` | First entry-index offset / linked-list head in the documented PC layout |

The model-entry list starts from this location. Its links can return to a list head rather than ending with a null pointer. Validate the returned address and stop when the known head is reached.

#### Model-entry index — `0x0C` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Next entry-index record |
| `0x04` | 4 | `u32` | Reserved or undocumented value |
| `0x08` | 4 | `ptr32` | Current model entry |

The documented index traversal uses `0x20` as its head/end marker. Treat this as the rule for that PC layout, not as a universal null-termination rule for other MDL files.

#### Model-entry record — `0x24` bytes

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 4 | `ptr32` | Root bone |
| `0x04` | 16 | `bytes[16]` | Other fields, not fully identified |
| `0x14` | 4 | `ptr32` | Object-list head/index |
| `0x18` | 4 | `ptr32` | First object information record |
| `0x1C` | 4 | `ptr32` | Last object information record |
| `0x20` | 4 | `u32` | Other field, not fully identified |

The root bone starts a named hierarchy of bones and attached objects. In this PC layout, a root bone's name can be reached from `root_bone + 0x18`. This is not the same structure as a Stories frame.

### MH2 PC geometry

#### Geometry header — `0xB4` bytes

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

#### Material row — `0x2C` bytes

Each material row describes a range of triangle indices, the assigned texture and the bounds for that material's geometry.

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 24 | `f32[6]` | Bounding box, six values |
| `0x18` | 2 | `u16` | Number of indices used by this material |
| `0x1A` | 2 | `u16` | Texture ID |
| `0x1C` | 2 | `u16` | Index start/number of indices to skip; verify units for target model |
| `0x1E` | 14 | `bytes[14]` | Other material data, not fully identified |

The 44-byte Manhunt 2 PC material row is unrelated to the 32-byte Stories MDL strip descriptor. One describes **indexed triangles**; the other describes **triangle strips**.

#### Triangle index array

The material list is followed by triangle indices in the documented geometry arrangement. Each index is a 16-bit unsigned integer.

| Entry | Size | Type | Meaning |
|---|---:|---|---|
| Index `0` | 2 | `u16` | Vertex used at triangle corner 0 |
| Index `1` | 2 | `u16` | Vertex used at triangle corner 1 |
| Index `2` | 2 | `u16` | Vertex used at triangle corner 2 |
| Further entries | 2 each | `u16` | More triangle corners |

Every index must be smaller than the model's vertex count. Material index ranges must also remain inside the full index array.

#### Vertex attributes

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

#### Vertex layout — no skinning

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 12 | `f32[3]` | Position |
| `0x0C` | 8 | Packed normal | Normal X, Y, Z and two extra bytes |
| `0x14` | 4 | BGRA | Vertex color |
| `0x18` | 8 | `f32[2]` | UV1 |
| `0x20` | 8 | `f32[2]` | UV2, when present |

A record ending at UV1 occupies **32 bytes** by this field order; one with UV2 occupies **40 bytes**. Check the stored stride rather than assuming those sizes for every mesh.

#### Vertex layout — skinning

| Offset | Size | Type | Field |
|---|---:|---|---|
| `0x00` | 12 | `f32[3]` | Position |
| `0x0C` | 16 | `f32[4]` | Four skin weights |
| `0x1C` | 4 | `u8[4]` | Four bone IDs |
| `0x20` | 8 | Packed normal | Normal X, Y, Z and two extra bytes |
| `0x28` | 4 | BGRA | Vertex color |
| `0x2C` | 8 | `f32[2]` | UV1 |
| `0x34` | 8 | `f32[2]` | UV2, when present |

This field order occupies **52 bytes** through UV1 or **60 bytes** through UV2. The geometry header stores the vertex stride.

#### Vertex-format IDs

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

#### Packed normals — `0x08` bytes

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

#### UV layers

Some Manhunt 2 PC models carry a second UV layer for additional effects, including blood or body overlays. Keep UV1 and UV2 separate when importing. If the geometry is edited and exported, both sets must continue to match the same vertex indices and material ranges.

---

### MH2 Wii

The Wii version stores geometry in Wii-specific records. Its model geometry uses a separate reader from the PS2, PSP and PC layouts.

## Importing and exporting

### Import order

1. Identify the **game and platform**. Confirm the file header before applying any structure offsets.
2. Read the model header appropriate for the **model type**: static object, vehicle, ped or cutscene object.
3. Resolve the model's pointers and read its **clump, frames and atomics**. Watch for links that point to fields inside another structure rather than the structure's start.
4. Read the **geometry header**. Use the correct material size and geometry format for that game and platform.
5. Decode the **vertex positions, UVs, colors, normals and bone influences** that the geometry actually contains.
6. Find the correct **texture resources**. A texture name or ID is not itself the image pixels.
7. Build the **frame hierarchy and skinning**, using the stored bone IDs and inverse matrices.
8. Validate face winding, UV placement, materials, dummy positions, rest pose and animation playback.

### Writing an MDL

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

### Model checks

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

### Common import and export problems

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

### Stories MDL header reader (Python)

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

## Related formats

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

## Research credits

- **AK-73 (Alex)** — PS2 LCS/VCS MDL research and 3ds Max importer.
- **Daniil Sayanov** — assistance with Leeds model-format research.

### References

- [AK-73 PS2 Stories MDL importer source](https://github.com/spicybung/MDL_importer)
- [AK-73's 3ds Max importer release](https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html)
- [Manhunt 2 PC MDL format](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html)
- [MDL Viewer (PSP Stories)](https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html)
