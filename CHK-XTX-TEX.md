# CHK / XTX / TEX

`*.chk`, `*.xtx`, and `*.tex` are Rockstar Leeds texture-resource formats used by:

```text
Grand Theft Auto: Liberty City Stories
Grand Theft Auto: Vice City Stories
Grand Theft Auto: Chinatown Wars
Manhunt 2
```

They store one or more texture resources inside Leeds resource containers.

The outer resource/container structures are shared across platforms. The raster payload is platform-specific.

Platform raster targets include:

```text
PSP
PS2
Wii
PC / Windows
```

The texture container therefore has to be parsed in two stages:

```text
resource/container layout
    -> texture metadata
    -> platform raster
```

For GTA LCS/VCS, a commonly used texture tool is **GTA Stories Texture Viewer** by Aru.

For Manhunt 2, a commonly used texture tool is **Manhunt 2 TEX Workshop** by Majestic.

## Contents

1. [Format roles](#format-roles)
2. [Game and platform coverage](#game-and-platform-coverage)
3. [Binary conventions](#binary-conventions)
4. [High-level layout](#high-level-layout)
5. [Resource collection header](#resource-collection-header)
6. [Container chain](#container-chain)
7. [Resource container header](#resource-container-header)
8. [Texture names](#texture-names)
9. [LCS/VCS container fields](#lcsvcs-container-fields)
10. [Manhunt 2 container fields](#manhunt-2-container-fields)
11. [PSP LCS texture header](#psp-lcs-texture-header)
   1. [CHK header](#psp-lcs-chk-header)
   2. [WRLD texture header](#psp-lcs-wrld-texture-header)
12. [PS2 LCS/VCS texture header](#ps2-lcsvcs-texture-header)
13. [PSP VCS](#psp-vcs)
14. [PS2 VCS](#ps2-vcs)
15. [Manhunt 2 PC](#manhunt-2-pc)
16. [Manhunt 2 PS2](#manhunt-2-ps2)
17. [Mipmaps](#mipmaps)
18. [Bit depth](#bit-depth)
19. [Swizzling](#swizzling)
20. [Raster dimensions](#raster-dimensions)
21. [Palette data](#palette-data)
22. [CHK, XTX, and WRLD texture resources](#chk-xtx-and-wrld-texture-resources)
23. [Related formats](#related-formats)
24. [Undocumented fields](#undocumented-fields)

---

## Format roles

The three extensions are used in related Leeds texture pipelines.

```text
CHK
    texture resource collection used by GTA Stories

XTX
    Leeds texture resource/data used by GTA Stories

TEX
    texture resource collection used by Manhunt 2
```

The resource collection can contain multiple texture containers.

Each texture container contains:

```text
linked-list fields
texture name
platform texture metadata
raster pointer
palette pointer, where required
mipmap information
```

The exact raster representation depends on the target platform.

---

## Game and platform coverage

| Game | Platform | Texture/resource format | Raster layout |
|---|---|---|---|
| Liberty City Stories | PSP | CHK / XTX / WRLD texture resources | PSP indexed/packed raster |
| Liberty City Stories | PS2 | CHK / XTX / WRLD texture resources | PS2 swizzled or linear raster |
| Vice City Stories | PSP | CHK / XTX / WRLD texture resources | PSP platform raster |
| Vice City Stories | PS2 | CHK / XTX / WRLD texture resources | PS2 swizzled or linear raster |
| Manhunt 2 | PSP | TEX | PSP platform raster |
| Manhunt 2 | PS2 | TEX | PS2 raster + palette pointers |
| Manhunt 2 | Wii | TEX | Wii platform raster |
| Manhunt 2 | PC | TEX | PC texture header points to DDS-style texture data |

The container format and raster format are separate layers.

---

## Binary conventions

Unless a section states otherwise:

```text
1b   = 1 byte
2b   = 2 bytes
3b   = 3 bytes
4b   = 4 bytes
8b   = 8 bytes
16b  = 16 bytes
64b  = 64 bytes

u8   = unsigned 8-bit integer
u16  = unsigned 16-bit integer
u32  = unsigned 32-bit integer
ptr  = 32-bit local offset before relocation
```

Bit-field notation:

```text
8bit   = 8-bit field
6bit   = 6-bit field
4bit   = 4-bit field
2bit   = 2-bit field
```

LCS/VCS and the documented Manhunt 2 structures use little-endian multi-byte values.

---

## High-level layout

A texture collection is arranged as:

```text
Resource collection
|
+-- collection header
|
+-- container linked list
|   |
|   +-- texture container 0
|   |   +-- linked-list fields
|   |   +-- texture name
|   |   +-- platform metadata
|   |   +-- texture header or raster pointer
|   |   +-- palette pointer, platform dependent
|   |
|   +-- texture container 1
|   +-- texture container 2
|   +-- ...
|
+-- texture headers
|
+-- raster data
|
+-- palette data, where present
|
+-- relocation/global section
```

The resource collection header points to the container chain and relocation data.

---

## Resource collection header

The collection header begins at file offset `0x00`.

```text
0x00  4b  signature

            LCS/VCS:
                "xet"

            Manhunt 2:
                "TCDT"

0x04  4b  collection type/version

            LCS/VCS:
                0

            Manhunt 2:
                1

0x08  4b  collection size

0x0C  4b  global-section offset
            relocation/address table

0x10  4b  global-section offset, repeated

0x14  4b  number of offsets in global section

0x18  8b  format-specific / unused fields

0x20  1b  LCS/VCS:
            6

            Manhunt 2:
            number of containers

0x21  3b  texture collection flags

0x24  4b  LCS/VCS:
            0

            Manhunt 2:
            offset to the field that points to the first container

0x28  4b  LCS/VCS:
            offset to the field that points to the first container

            Manhunt 2:
            offset to the field that points to the last container

0x2C  4b  LCS/VCS:
            offset to the field that points to the last container
```

The fields at `0x0C`, `0x10`, and `0x14` describe the global relocation section.

---

## Container chain

Texture containers are linked through previous/next pointer fields.

Conceptually:

```text
collection
    -> first container
        -> next container
            -> next container
                -> ...
                    -> last container
```

Each container stores references to:

```text
previous container
next container
texture name
texture metadata
texture header or raster
```

The collection header stores the first/last container references indirectly through pointer fields.

---

## Resource container header

The container header is split into:

```text
LCS/VCS prefix
common linked-list/name block
Manhunt 2 suffix
```

### LCS/VCS-only prefix

```text
0x00  4b  offset to texture header
0x04  4b  offset to resource collection header
```

The common block follows.

### Common block

```text
0x00  4b  offset to the field pointing to the previous container
0x04  4b  offset to the field pointing to the next container
0x08  64b texture name
```

When the LCS/VCS prefix is present, these common fields occur after that prefix.

The texture name is NUL-terminated within the 64-byte field.

Bytes after the first NUL are not part of the name.

### Manhunt 2-only suffix

After the common container fields, Manhunt 2 stores:

```text
4b  texture length
4b  texture width
4b  texture bit depth
4b  undocumented
4b  value 8
2b  mipmap level count
2b  undocumented

4b  PC:
        offset to texture header

    PS2:
        offset to texture raster

4b  PC:
        undocumented

    PS2:
        offset to texture palette
```

---

## Texture names

Texture names occupy a fixed 64-byte field.

Example:

```text
63 73 5F 61 72 6D 5F 74 61 74 74 6F 6F 00 ...
```

ASCII:

```text
cs_arm_tattoo
```

Only bytes before the first `00` belong to the name.

The remaining bytes can contain old buffer contents or padding.

Texture lookup in game data can reference these names directly or use a separate resource ID, depending on the containing format.

---

## LCS/VCS container fields

LCS/VCS containers contain two fields before the common container block:

```text
texture-header offset
collection-header offset
```

Container layout:

```text
+0x00  4b  texture-header offset
+0x04  4b  collection-header offset

+0x08  4b  previous-container link field
+0x0C  4b  next-container link field
+0x10  64b texture name
```

The exact final size depends on the game/platform texture metadata following the common portion.

---

## Manhunt 2 container fields

Manhunt 2 carries dimensions and texture properties in the container.

Fields include:

```text
texture length
texture width
bit depth
mipmap count
texture-header/raster offset
palette offset on PS2
```

The PC and PS2 variants diverge at the final pointer fields:

```text
PC
    texture-header pointer
    second undocumented field

PS2
    raster pointer
    palette pointer
```

---

## PSP LCS texture header

LCS PSP uses different headers for ordinary CHK resources and compact WRLD texture resources.

## PSP LCS CHK header

Header size:

```text
16 bytes
```

Layout:

```text
0x00  4b  undocumented
            value 0

0x04  4b  raster offset

0x08  2b  raster width used by the swizzle layout

            for 4bpp:
                stored swizzle width = raster width / 2

0x0A  1b  width exponent

0x0B  1b  height exponent

0x0C  1b  BPP

0x0D  1b  mipmap count
            includes base level

0x0E  2b  value 0x4504
```

Dimensions:

```text
width  = 1 << width_exponent
height = 1 << height_exponent
```

For a 4bpp raster, the swizzle-width field stores half the visible raster width.

---

## PSP LCS WRLD texture header

Header size:

```text
8 bytes
```

Layout:

```text
0x00  2b  padding
            0xAAAA

0x02  2b  packed fields:

            bits 0-3:
                width exponent

            bits 4-7:
                height exponent

            bits 8-11:
                mipmap count excluding base level

            bits 12-15:
                BPP

0x04  4b  raster offset
```

Dimensions:

```text
width  = 1 << width_exponent
height = 1 << height_exponent
```

Total mip levels:

```text
total_mipmaps = stored_mipmap_count + 1
```

---

## PS2 LCS/VCS texture header

PS2 Stories textures use a packed header.

VCS adds an 8-byte prefix.

### VCS-only prefix

```text
0x00  4b  undocumented
            value 0

0x04  4b  undocumented
```

The common PS2 header follows.

### Common PS2 header

```text
4b  raster offset

packed fields:

8bit   swizzle usage flag

4bit   mipmap count
        includes base level

2bit   undocumented

6bit   BPP

6bit   width exponent

6bit   height exponent
```

Dimensions:

```text
width  = 1 << width_exponent
height = 1 << height_exponent
```

Swizzling:

```text
swizzle_flag > 0
    swizzled raster

swizzle_flag == 0
    linear/non-swizzled raster
```

Mipmap count includes the base image.

---

## PSP VCS

The supplied format notes do not contain a complete PSP VCS texture-header layout.

The PSP VCS raster uses the PSP texture path, but its exact header fields are not defined in the current material.

Known surrounding structures remain:

```text
resource collection header
container chain
texture name
texture metadata
raster data
relocation section
```

---

## PS2 VCS

VCS PS2 uses the common PS2 Stories texture header with an additional 8-byte VCS prefix.

Known prefix:

```text
4b  0
4b  undocumented
```

Known common fields:

```text
raster offset
swizzle flag
mipmap count
BPP
width exponent
height exponent
```

No additional PS2 VCS-only texture-header fields are defined in the supplied material.

---

## Manhunt 2 PC

Manhunt 2 PC stores a pointer to a PC texture header in the container.

The raster format is based on DirectDraw Surface data.

Container fields provide:

```text
texture length
texture width
bit depth
mipmap count
texture-header offset
```

The detailed raster/header interpretation follows the DDS format used by the game.

---

## Manhunt 2 PS2

Manhunt 2 PS2 stores direct offsets to:

```text
texture raster
texture palette
```

The Manhunt 2 container also records:

```text
texture length
texture width
bit depth
mipmap count
```

This separates palette and raster storage at the container level.

---

## Mipmaps

Mipmaps are stored differently between headers.

### PSP LCS CHK

Stored field:

```text
mipmap count including base texture
```

Example:

```text
1 = base texture only
2 = base + mip 1
3 = base + mip 1 + mip 2
```

### PSP LCS WRLD

Stored field:

```text
mipmap count excluding base texture
```

Total levels:

```text
stored + 1
```

### PS2 LCS/VCS

Stored field:

```text
4-bit mipmap count including base texture
```

### Manhunt 2

Container field:

```text
2-byte mipmap level count
```

---

## Bit depth

Bit depth is stored in the texture metadata.

Documented fields include:

```text
PSP LCS CHK
    1-byte BPP field

PSP LCS WRLD
    4-bit BPP field

PS2 LCS/VCS
    6-bit BPP field

Manhunt 2
    4-byte bit-depth field
```

Common indexed texture depths in these pipelines include:

```text
4bpp
8bpp
```

The raster size and palette layout depend on bit depth.

---

## Swizzling

Swizzling changes the raster byte order used by the target GPU.

The visual image dimensions do not change.

### PSP LCS CHK

The header stores a separate width used by the swizzle layout.

For 4bpp textures:

```text
swizzle_width = raster_width / 2
```

because two 4-bit pixels occupy one byte.

### PS2 LCS/VCS

The texture header stores an 8-bit swizzle flag.

```text
flag > 0
    raster is swizzled

flag == 0
    raster is not swizzled
```

The actual unswizzle operation depends on the platform raster format.

---

## Raster dimensions

Where dimensions are stored as powers of two:

```text
width  = 1 << width_power
height = 1 << height_power
```

Example:

```text
width_power  = 8
height_power = 7

width  = 256
height = 128
```

Do not interpret these fields as literal pixel counts.

Manhunt 2 containers store width/length as full 32-bit fields instead.

---

## Palette data

Indexed textures use palette data.

Manhunt 2 PS2 explicitly stores:

```text
raster offset
palette offset
```

Stories texture layouts also use platform palette data for indexed raster formats, but the supplied source does not define every palette header or palette-storage variant.

Palette size depends on BPP.

Typical indexed counts:

```text
4bpp
    16 palette entries

8bpp
    256 palette entries
```

The palette channel layout and swizzle/CLUT layout depend on the target platform.

---

## CHK, XTX, and WRLD texture resources

CHK/XTX texture resources can also appear through the world-streaming system.

WRLD texture records use compact headers compared with ordinary CHK texture records.

For LCS PSP:

```text
CHK header
    16 bytes

WRLD texture header
    8 bytes
```

The resource still resolves to:

```text
texture metadata
raster data
palette data where required
```

The surrounding WRLD/LVZ resource table supplies the resource identity and placement in the streamed world system.

---

## Related formats

```text
.anim     animation data
.at3      ATRAC audio
.cam      camera data
.chk      texture collection/resource
.xtx      texture data/resource
.tex      Manhunt 2 texture collection
.col2     collision
.cut      cutscene data
.dtz      game-data container
.ifp      animation package
.img      resource archive
.dir      archive directory
.irx      PS2 module
.gxt      text database
.lvz      Master WRLD
.mdl      model data
.pss      video
.raw      audio data
.sdt      audio directory/data
.scm      game script
.vb       audio data
.wrld     subordinate world data
```

---

## Undocumented fields

The supplied format notes leave the following fields incomplete:

```text
resource collection fields at 0x18-0x1F
texture collection flag bits at 0x21-0x23

Manhunt 2 container:
    undocumented field after bit depth
    undocumented 2-byte field after mipmap count
    second PC pointer/value field

PSP LCS CHK:
    field at +0x00

PS2 VCS prefix:
    second 4-byte field

PS2 Stories packed header:
    2-bit undocumented field

complete PSP VCS texture header
complete Wii Manhunt 2 texture header
complete PSP Manhunt 2 texture header
complete palette layouts for every platform/BPP combination
complete raster swizzle layouts for every platform/BPP combination
