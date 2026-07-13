# BSP

## Introduction

This document describes the structure of the BSP file format used by the Leeds engine in *Manhunt 2*.

The `.BSP` extension is also used by several unrelated engines, including GoldSrc and Source. These formats share the same general name, but they do not share one universal binary layout. A Source or GoldSrc BSP parser cannot be applied directly to a Manhunt 2 BSP.

The Manhunt 2 format should therefore be documented from the game's own files and executable. Information about Source and GoldSrc is retained later in this article as a comparison, since those formats use many of the same general BSP terms and help explain how BSP level formats are commonly organized.

A certain familiarity with C/C++, binary file structures, geometry, and level formats is assumed. Structure definitions shown in this article are written in a C-like form for readability.

## Manhunt 2 BSP overview

Manhunt 2 uses `.BSP` files as part of the Leeds engine level format. They store world-level data used to reconstruct an environment rather than ordinary character or prop models.

The format is part of the same broader Leeds engine resource family as `.MDL` and `.WRLD`, but a Manhunt 2 BSP is its own file type. It must not be parsed as a Source, GoldSrc, Quake, or RenderWare BSP simply because it uses the same extension.

Known Manhunt 2 BSP files use a relocatable memory-image style layout. Instead of every field being stored as a simple file-relative offset, the unpacked data contains pointer-like values together with a relocation table. A loader or importer must unpack the resource, apply or interpret those relocations, and then follow the resulting structures.

Some files are wrapped and compressed before the BSP data can be read. In the samples examined so far, the unpacked resource begins with the four-byte magic:

```text
DLRW
```

`DLRW` is `WRLD` written in little-endian byte order. This identifies the unpacked data as a Leeds world-level resource rather than a Valve BSP.

A typical loading sequence is therefore:

1. Read the outer file wrapper.
2. Decompress the packed payload when required.
3. Verify the unpacked `DLRW` magic.
4. Read the world header and version.
5. Read the relocation table.
6. Resolve the root structure.
7. Parse materials, textures, render data, or collision data according to the structures referenced by the root.

The relocation count and root offset vary by file. They should always be read from the file rather than hard-coded.

### Render data

Renderable BSP data is stored in compact render blocks.

The render blocks examined so far do not use a separate world-placement table comparable to a GTA `CEntity` pool. Instead, the geometry block itself contains the values required to rebuild its position in the level.

Vertex positions are stored as signed 16-bit integers. They are not IEEE half-floats. Each render block also carries a scale and position used to reconstruct the final coordinates.

The reconstruction used by the current importer is:

```text
position = rawVertex / 32768.0 * scale + blockPosition
```

Applied per component:

```cpp
float x = rawX / 32768.0f * scaleX + positionX;
float y = rawY / 32768.0f * scaleY + positionY;
float z = rawZ / 32768.0f * scaleZ + positionZ;
```

This means the decoded vertices are already placed in the BSP's world space after the block scale and position are applied.

An importer may create the resulting Blender objects with object origins at `(0, 0, 0)`. That does not mean a placement record was lost. In this case, the placement has already been baked into the reconstructed vertex coordinates.

A parser should preserve all three stages while debugging:

- Raw signed 16-bit vertex values
- Block scale and position
- Final reconstructed world coordinates

Treating the stored positions as float16 values produces incorrect geometry. Treating the block position as an additional object transform after reconstructing the vertices places the geometry twice.

### Materials and textures

The world header can reference a material table even when the file contains no renderable geometry.

Materials and textures must therefore be handled independently from render-block discovery. A BSP may contain valid material or texture records while having no render blocks.

Texture references in Leeds world resources may be hashes or compact identifiers rather than plain filenames. The exact lookup method depends on the platform and the surrounding resource set.

A useful importer report should list at least:

- Material count
- Texture count
- Render-block count
- Collision-block count
- Root offset
- Relocation count
- World version
- Whether the file was compressed
- Whether the file contains render data, collision data, or both

### Collision-only BSP data

Not every Manhunt 2 BSP contains renderable level geometry.

Some BSP resources are collision-only. A collision-only file may still contain a valid `DLRW` header, relocations, materials, and textures while exposing no render blocks. Importing such a file as though it were a render BSP correctly produces no visible mesh.

This distinction is important because an empty Blender collection does not automatically mean the parser failed. The importer must determine whether the root references render structures, collision structures, or both.

Collision should be imported separately from visible geometry. It may use different structures, different vertex groupings, and different material information.

### Platform differences

Manhunt 2 BSP data exists in platform-specific forms.

The PlayStation 2, PSP, and PC versions should not be assumed to use identical headers, packing, alignment, or geometry records. Community conversion tools exist because some level data requires structural conversion rather than a simple file copy.

Known differences can include:

- Outer compression or wrapping
- Header layout
- Pointer and relocation handling
- Structure alignment
- Compact vertex layout
- Material and texture references
- Render-data organization
- Collision-data organization

A parser should identify the platform before interpreting the body of the file.

### Relationship to other Leeds world formats

The Leeds engine also uses `.WRLD` resources for world-level data in Liberty City Stories, Vice City Stories, and Manhunt 2.

Both `.BSP` and `.WRLD` can represent world or level resources, but the extension and internal layout depend on the game, platform, and resource pipeline. They should be treated as related Leeds world formats rather than assumed to be byte-for-byte identical.

Related Leeds world resources can contain:

- Geometry
- Materials
- Texture references
- World-space placement
- Collision
- Area-specific data
- Relocatable pointers
- Resource tables

The exact combination varies by file. A loader should follow the root structures present in the resource instead of assuming that every world file contains every category.

### Validation

A Manhunt 2 BSP importer should validate the file before creating geometry.

Recommended checks include:

```text
unpacked magic is DLRW
root offset is inside the unpacked data
relocation table is inside the unpacked data
every relocated pointer resolves inside a valid range
material count is reasonable
texture count is reasonable
render-block count is reasonable
vertex and index ranges remain inside their blocks
scale and position values are finite
collision-only files are not reported as missing render geometry
```

The importer should also log the original source offset for each parsed structure. This makes it possible to compare Blender output with the binary data and distinguish a bad pointer from a bad coordinate conversion.

### Current understanding

The following points are established from the files and import work completed so far:

- Manhunt 2 BSP is a Leeds engine world-level format.
- The unpacked world resource uses the `DLRW` magic.
- The format can use an outer compressed wrapper.
- The unpacked data uses relocatable pointer-style references.
- Render blocks store signed 16-bit vertex positions.
- Render-block scale and position reconstruct the final world coordinates.
- A separate entity-style placement pass is not required for the compact render blocks examined so far.
- Some BSP resources contain collision without render blocks.
- Materials and textures may still be present in collision-only resources.
- Platform-specific BSP data may require conversion rather than direct copying.
- Source and GoldSrc BSP structures are useful only as comparisons and are not valid layouts for Manhunt 2.

Unknown fields should remain explicitly marked as unknown until their behavior is confirmed across more than one file.

## Source and GoldSrc comparison

The following sections preserve information about Source and GoldSrc BSP files for comparison. They describe Valve's formats, not the binary structure used by Manhunt 2.

Source BSP is derived more closely from the Quake II BSP format than from GoldSrc. GoldSrc is itself derived from the earlier Quake BSP family. Source expanded the format considerably by storing map data in a directory of sections known as lumps.

## Source BSP overview

This section describes Valve Source BSP files and is retained as a comparison with the Leeds engine format used by Manhunt 2.

The BSP file contains the vast majority of the information needed by the Source engine to render and play a map. This includes the geometry of all the polygons in the level; references to the names and orientation of the textures to be drawn on those polygons; the data used to simulate the physical behaviour of the player and other items during the game; the location and properties of all brush-based, model (prop) based, and non-visible (logical) entities in the map; and the BSP tree and visibility table used to locate the player location in the map geometry and to render the visible map as efficiently as possible. Optionally, the map file can also contain any custom textures and models used on the level, embedded inside the map's Pakfile lump (see below).

Information not stored in the BSP file includes the map description text displayed by multiplayer games (such as 4 or Half-Life 2: Deathmatch) after loading the map (stored in the file *mapname*.txt) and the AI navigation file used by non-player characters (NPCs) which need to navigate the map (stored in the file *mapname*.nav). Because of the way the Source engine file system works, these external files may also be embedded in the BSP file's Pakfile lump, though usually they are not.

Historically, map files were stored in the game's corresponding Steam Game Cache File (GCF), but these are no longer used since 2013. In current versions of all of Valve's games, maps are stored directly in the OS file system. Rarely, such as in some third-party games or mods (especially 4 and most 3/3 games that have been updated with SteamPipe), maps may be stored in VPK files; these can be extracted using GCFScape or the newer VPKEdit.

The data in the BSP file is stored according to the default endianness of the CPU it is intended to be loaded on: PC (x86) and Nintendo Switch (ARM) use little-endian, while PlayStation 3 and Xbox 360 (both PowerPC) use big-endian. Byte-swapping is required when loading a little-endian file on a big-endian format platform such as Java and vice versa.

> **Warning:** There are many conflicting versions of BSP! Their compatibility isn't clear as even BSPs with the same Version Number can have underlying differences that will render them incompatible with games other than their source. Therefore it is a good rule of thumb to always try and stick with the intended game and its compile tools when messing around with BSPs.

## Source BSP file header

The BSP file starts with a header. This structure identifies the file as a Valve Source Engine BSP file, identifies the version of the format, and is then followed by a directory listing of the location, length, and version of up to 64 subsections of the file, known as *lumps*, that store different parts of the map data. Finally, the map revision is given.

The structure of the header is given in the SDK's *public/bspfile.h* header file, a file which will be referencing extensively throughout this document. The header is 1036 bytes long in total:

> **Note:** 1=This struct has been renamed to `BSPHeader_t` in 4 .

```cpp struct dheader_t {

`   int     ident;                  // BSP file identifier`
`   int     version;                // BSP file version`
`   lump_t  lumps[HEADER_LUMPS];    // lump directory array`
`   int     mapRevision;            // the map's revision (iteration, version) number`

}; ```

Where `ident` is a 4-byte magic number defined as:

```cpp // little-endian "VBSP" 0x50534256

1.  define IDBSPHEADER (('P'\ **TODO:** Some BSPs (tested in p2 ) have lumps without data (zero length) but still with offsets/versions set. Expand on this.

Lump offsets (and their corresponding data lumps) are always rounded up to the nearest 4-byte boundary, though the lump length may not be.

### Lump types

The type of data pointed to by the `lump_t` array is defined by its position in the array; for example, the first lump in the array **(Lump 0)** is always the BSP file's entity data (see below). The actual location of the data in the BSP file is defined by the offset and length entries for that lump, and does not need to be in any particular order in the file; for example, the entity data is usually stored towards the end of the BSP file despite being first in the lump array. The array of lump_t headers is therefore a directory of the actual lump data, which may be located anywhere else in the file.

> **Warning:** Although the format does not require the lumps in a specific order, game lumps within `LUMP_GAME_LUMP` are denoted by their offset relative to the beginning of the BSP (except on console versions of Portal 2

The order of the lumps in the array is defined as:

> **TODO:** 4 's Compile Tools produce BSPs with LUMP_FACES with 346 surfaces, figure out where to put that in this table.

| Index | Engine                                                                                                                                                     | Name                                | Purpose                                                                                                                       |
|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| 0     | 2004                                                                                                                                                       | LUMP_ENTITIES                       | Map entities                                                                                                                  |
| 1     | 2004                                                                                                                                                       | LUMP_PLANES                         | Plane array                                                                                                                   |
| 2     | 2004                                                                                                                                                       | LUMP_TEXDATA                        | Index to texture names                                                                                                        |
| 3     | 2004                                                                                                                                                       | LUMP_VERTEXES                       | Vertex array                                                                                                                  |
| 4     | 2004                                                                                                                                                       | LUMP_VISIBILITY                     | Compressed visibility bit arrays                                                                                              |
| 5     | 2004                                                                                                                                                       | LUMP_NODES                          | BSP tree nodes                                                                                                                |
| 6     | 2004                                                                                                                                                       | LUMP_TEXINFO                        | Face texture array                                                                                                            |
| 7     | 2004                                                                                                                                                       | LUMP_FACES                          | Face array                                                                                                                    |
| 8     | 2004                                                                                                                                                       | LUMP_LIGHTING                       | Lightmap samples                                                                                                              |
| 9     | 2004                                                                                                                                                       | LUMP_OCCLUSION                      | Occlusion polygons and vertices                                                                                               |
| 10    | 2004                                                                                                                                                       | LUMP_LEAFS                          | BSP tree leaf nodes                                                                                                           |
| 11    | 2007                                                                                                                                                       | LUMP_FACEIDS                        | Correlates between dfaces and Hammer face IDs. Also used as random seed for detail prop placement. |
| 12    | 2004                                                                                                                                                       | LUMP_EDGES                          | Edge array                                                                                                                    |
| 13    | 2004                                                                                                                                                       | LUMP_SURFEDGES                      | Index of edges                                                                                                                |
| 14    | 2004                                                                                                                                                       | LUMP_MODELS                         | Brush models (geometry of brush entities)                                                                                     |
| 15    | 2004                                                                                                                                                       | LUMP_WORLDLIGHTS                    | Internal world lights converted from the entity lump                                                                          |
| 16    | 2004                                                                                                                                                       | LUMP_LEAFFACES                      | Index to faces in each leaf                                                                                                   |
| 17    | 2004                                                                                                                                                       | LUMP_LEAFBRUSHES                    | Index to brushes in each leaf                                                                                                 |
| 18    | 2004                                                                                                                                                       | LUMP_BRUSHES                        | Brush array                                                                                                                   |
| 19    | 2004                                                                                                                                                       | LUMP_BRUSHSIDES                     | Brushside array                                                                                                               |
| 20    | 2004                                                                                                                                                       | LUMP_AREAS                          | Area array                                                                                                                    |
| 21    | 2004                                                                                                                                                       | LUMP_AREAPORTALS                    | Portals between areas                                                                                                         |
| 22    | 2004                                                                                                                                                       | LUMP_PORTALS                        | > **Needs confirmation:** Polygons defining the boundary between adjacent leaves?                                        |
|       | 2007                                                                                                                                                       | LUMP_UNUSED0                        | Unused                                                                                                                        |
|       | l4d2                                                                                                                                                       | LUMP_PROPCOLLISION                  | Static props convex hull lists                                                                                                |
| 23    | 2004                                                                                                                                                       | LUMP_CLUSTERS                       | Leaves that are enterable by the player                                                                                       |
|       | 2007                                                                                                                                                       | LUMP_UNUSED1                        | Unused                                                                                                                        |
|       | l4d2                                                                                                                                                       | LUMP_PROPHULLS                      | Static prop convex hulls                                                                                                      |
| 24    | 2004                                                                                                                                                       | LUMP_PORTALVERTS                    | Vertices of portal polygons                                                                                                   |
|       | 2007                                                                                                                                                       | LUMP_UNUSED2                        | Unused                                                                                                                        |
|       |  Source (TacInt branch) | LUMP_FAKEENTITIES                   | Used to store client side entities ( Similar to Lump \#0 )                                                                    |
|       | l4d2                                                                                                                                                       | LUMP_PROPHULLVERTS                  | Static prop collision vertices                                                                                                |
| 25    | 2004                                                                                                                                                       | LUMP_CLUSTERPORTALS                 | > **Needs confirmation:** Polygons defining the boundary between adjacent clusters?                                      |
|       | 2007                                                                                                                                                       | LUMP_UNUSED3                        | Unused                                                                                                                        |
|       | l4d2                                                                                                                                                       | LUMP_PROPTRIS                       | Static prop per hull triangle index start/count                                                                               |
| 26    | 2004                                                                                                                                                       | LUMP_DISPINFO                       | Displacement surface array                                                                                                    |
| 27    | 2004                                                                                                                                                       | LUMP_ORIGINALFACES                  | Brush faces array before splitting                                                                                            |
| 28    | 2007                                                                                                                                                       | LUMP_PHYSDISP                       | Displacement physics collision data                                                                                           |
| 29    | 2004                                                                                                                                                       | LUMP_PHYSCOLLIDE                    | Physics collision data                                                                                                        |
| 30    | 2004                                                                                                                                                       | LUMP_VERTNORMALS                    | Face plane normals                                                                                                            |
| 31    | 2004                                                                                                                                                       | LUMP_VERTNORMALINDICES              | Face plane normal index array                                                                                                 |
| 32    | 2004                                                                                                                                                       | LUMP_DISP_LIGHTMAP_ALPHAS           | Displacement lightmap alphas (unused/empty since Source 2006)                                                                 |
| 33    | 2004                                                                                                                                                       | LUMP_DISP_VERTS                     | Vertices of displacement surface meshes                                                                                       |
| 34    | 2004                                                                                                                                                       | LUMP_DISP_LIGHTMAP_SAMPLE_POSITIONS | Displacement lightmap sample positions                                                                                        |
| 35    | 2004                                                                                                                                                       | LUMP_GAME_LUMP                      | Game-specific data lump                                                                                                       |
| 36    | 2004                                                                                                                                                       | LUMP_LEAFWATERDATA                  | Data for leaf nodes that are inside water                                                                                     |
| 37    | 2004                                                                                                                                                       | LUMP_PRIMITIVES                     | Water polygon data                                                                                                            |
| 38    | 2004                                                                                                                                                       | LUMP_PRIMVERTS                      | Water polygon vertices                                                                                                        |
| 39    | 2004                                                                                                                                                       | LUMP_PRIMINDICES                    | Water polygon vertex index array                                                                                              |
| 40    | 2004                                                                                                                                                       | LUMP_PAKFILE                        | Embedded uncompressed or LZMA-compressed Zip-format file                                                                      |
| 41    | 2004                                                                                                                                                       | LUMP_CLIPPORTALVERTS                | Clipped portal polygon vertices                                                                                               |
| 42    | 2004                                                                                                                                                       | LUMP_CUBEMAPS                       | env_cubemap location array                                                                                                    |
| 43    | 2004                                                                                                                                                       | LUMP_TEXDATA_STRING_DATA            | Texture name data                                                                                                             |
| 44    | 2004                                                                                                                                                       | LUMP_TEXDATA_STRING_TABLE           | Index array into texdata string data                                                                                          |
| 45    | 2004                                                                                                                                                       | LUMP_OVERLAYS                       | info_overlay data array                                                                                                       |
| 46    | 2004                                                                                                                                                       | LUMP_LEAFMINDISTTOWATER             | Distance from leaves to water                                                                                                 |
| 47    | 2004                                                                                                                                                       | LUMP_FACE_MACRO_TEXTURE_INFO        | Macro texture info for faces                                                                                                  |
| 48    | 2004                                                                                                                                                       | LUMP_DISP_TRIS                      | Displacement surface triangles                                                                                                |
| 49    | 2004                                                                                                                                                       | LUMP_PHYSCOLLIDESURFACE             | Compressed win32-specific Havok terrain surface collision data. Deprecated and no longer used.                                |
|       | l4d2                                                                                                                                                       | LUMP_PROP_BLOB                      | Static prop triangle and string data                                                                                          |
| 50    | 2006                                                                                                                                                       | LUMP_WATEROVERLAYS                  | Tied to any entity that uses the info_overlay_transition helper in FGD                  |
| 51    | 2006                                                                                                                                                       | LUMP_LIGHTMAPPAGES                  | Alternate lightdata implementation for Xbox                                                                                   |
|       | 2007                                                                                                                                                       | LUMP_LEAF_AMBIENT_INDEX_HDR         | Index of LUMP_LEAF_AMBIENT_LIGHTING_HDR                                                                                       |
| 52    | 2006                                                                                                                                                       | LUMP_LIGHTMAPPAGEINFOS              | Alternate lightdata indices for Xbox                                                                                          |
|       | 2007                                                                                                                                                       | LUMP_LEAF_AMBIENT_INDEX             | Index of LUMP_LEAF_AMBIENT_LIGHTING                                                                                           |
| 53    | 2004-v22006                                                                                                                                           | LUMP_LIGHTING_HDR                   | HDR lightmap samples                                                                                                          |
| 54    | 2004-v22006                                                                                                                                           | LUMP_WORLDLIGHTS_HDR                | Internal HDR world lights converted from the entity lump                                                                      |
| 55    | 2004-v22006                                                                                                                                           | LUMP_LEAF_AMBIENT_LIGHTING_HDR      | Per-leaf ambient light samples (HDR)                                                                                          |
| 56    | 2004-v22006                                                                                                                                           | LUMP_LEAF_AMBIENT_LIGHTING          | Per-leaf ambient light samples (LDR)                                                                                          |
| 57    | 2006                                                                                                                                                       | LUMP_XZIPPAKFILE                    | XZip version of pak file for Xbox. Deprecated.                                                                                |
| 58    | 2006                                                                                                                                                       | LUMP_FACES_HDR                      | *HDR maps may have different face data*                                                                                       |
| 59    | 2006                                                                                                                                                       | LUMP_MAP_FLAGS                      | Extended level-wide flags. Not present in all levels.                                                                         |
| 60    | 2007                                                                                                                                                       | LUMP_OVERLAY_FADES                  | Fade distances for overlays                                                                                                   |
| 61    | l4d                                                                                                                                                        | LUMP_OVERLAY_SYSTEM_LEVELS          | System level settings (min/max CPU & GPU to render this overlay)                                                              |
| 62    | l4d2                                                                                                                                                       | LUMP_PHYSLEVEL                      | PhysX model of the World Brush. > **Needs confirmation:** The code that generates this only present within Left 4 Dead 2 |
| 63    | 2010                                                                                                                                                       | LUMP_DISP_MULTIBLEND                | Displacement multiblend info                                                                                                  |

Lumps 53-56 are only used in version 20+ BSP files. Lumps 22-25 are unused in version 20.

The structure of the data lumps for the known entries is described below. Many of the lumps are simple arrays of structures; however some are of variable length depending on their content. The maximum size or number of entries in each lump is also defined in the *bspfile.h* file, as MAX_MAP_*.

Finally, the header ends with an integer containing the map revision number. This number is based on the revision number of the map's vmf file (`mapversion`), which is increased each time the map is saved in the Hammer editor.

Immediately following the header is the first data lump. This can be any lump in the preceding list (pointed to using the offset field of that lump), though in practice the first data lump is Lump 1, the plane data array.

### Lump compression

BSP files for console platforms such as PlayStation 3 and Xbox 360, as well as newer Team Fortress 2 maps, usually have their lumps compressed with LZMA. In this case, the lump data starts with the following header (from *public/tier1/lzmaDecoder.h*), which is used in place of the standard 13-byte LZMA header:

```cpp struct lzma_header_t {

`   unsigned int    id;`
`   unsigned int    actualSize;         // always little endian`
`   unsigned int    lzmaSize;           // always little endian`
`   unsigned char   properties[5];`

}; ```

Where `id` is defined as:

```cpp // little-endian "LZMA"

1.  define LZMA_ID (('A'\0), and behind the plane (F\

Animated x-ray view of Half-Life 2 map reference#d1_trainstation_01 with the three types of geometry data. View in full size here.

`Firstedge` is an index into the Surfedge array; this and the following `numedges` entries in the surfedge array define the edges of the face. As mentioned above, whether the value in the surfedge array is positive or negative indicates whether the corresponding pair of vertices listed in the Edge array should be traced from the first vertex to the second, or vice versa. The vertices which make up the face are thus referenced in clockwise order; when looking towards the face, each edge is traced in a clockwise direction. This makes rendering the faces easier, and allows quick culling of faces that face away from the viewpoint.

`Texinfo` is an index into the Texinfo array (see below), and represents the texture to be drawn on the face. `Dispinfo` is an index into the Dispinfo array is the face is a displacement surface (in which case, the face defines the boundaries of the surface); otherwise, it is -1. `SurfaceFogVolumeID` appears to be related to drawing fogging when the player's viewpoint is underwater or looking through water.

`OrigFace` is the index of the original face which was split to produce this face. `NumPrims` and `firstPrimID` are related to the drawing of "Non-polygonal primitives" (see below). The other members of the structure are used to reference face-lighting info (see the Lighting lump, below).

The face array is limited to 65536 (MAX_MAP_FACES) entries.

The original face lump **(Lump 27)** has the same structure as the face lump, but contains the array of faces before the BSP splitting process is done. These faces are therefore closer to the original brush faces present in the precompile map than the face array, and there are less of them. The `origFace` entry for all original faces is zero. The maximum size of the original face array is also 65536 entries.

Both the face and original face arrays are culled; that is, many faces present before compilation of the map (primarily those that face towards the "void" outside the map) are removed from the array.

### Source brush and brushside lumps

The brush lump **(Lump 18)** contains all brushes that were present in the original VMF file before compiling. Unlike faces, brushes are constructive solid geometry (CSG) defined by planes instead of edges and vertices. It is the presence of the brush and brushside lumps in Source BSP files that makes decompiling them a much easier job than for GoldSrc files, which lacked this info. The lump is an array of 12-byte `dbrush_t` structures:

```cpp struct dbrush_t {

`   int    firstside;     // first brushside`
`   int    numsides;      // number of brushsides`
`   int    contents;      // contents flags`

}; ```

The first integer `firstside `is an index into the brushside array lump, this and the following `numsides` brushsides make up all the sides in this brush. The `contents` entry contains the contents flags, as defined in *bspflags.h*).

The brush array is limited to 8192 entries (MAX_MAP_BRUSHES).

The brushside lump **(Lump 19)** is an array of 8-byte structures:

```cpp struct dbrushside_t {

`   unsigned short  planenum;     // facing out of the leaf`
`   short           texinfo;      // texture info`
`   short           dispinfo;     // displacement info`

#if BSPVERSION >= 21

`   unsigned char   bevel;        // is the side a bevel plane?`
`   unsigned char   thin;         // is any edge less than step size?`

#else
`   short           bevel;        // is the side a bevel plane?`

#endif
}; ```

`Planenum` is an index info the plane array, giving the plane corresponding to this brushside. `Texinfo` and `dispinfo` are references into the texture and displacement info lumps. `Bevel` is zero for normal brush sides, but 1 if the side is a bevel plane (which seem to be used for collision detection). BSP version 21 added a "thin" marker for brushsides where any edge length is less than step size (16 units).

Unlike the face array, brushsides are not culled (removed) where they touch the void. Void-facing sides do however have their texinfo entry changed to the `tools/toolsnodraw` texture during the compile process. Note there is no direct way of linking brushes and brushsides and the corresponding face array entries which are used to render that brush. Brushsides are used by the engine to calculate all player physics collision with world brushes. (Vphysics objects use lump 29 instead.)

The maximum number of brushsides is 65536 (MAX_MAP_BRUSHSIDES). The maximum number of brushsides on a single brush is 128 (MAX_BRUSH_SIDES).

### Source node and leaf lumps

The node array **(Lump 5)** and leaf array **(Lump 10)** define the Binary Space Partition (BSP) tree structure of the map. The BSP tree is used by the engine to quickly determine the location of the player's viewpoint with respect to the map geometry, and along with the visibility information (see below), to decide which parts of the map are to be drawn.

The nodes and leaves form a tree structure. Each leaf represents a defined volume of the map, and each node represents the volume which is the sum of all its child nodes and leaves further down the tree.

Each node has exactly two children, which can be either another node or a leaf. A child node has two further children, and so on until all branches of the tree are terminated with leaves, which have no children. Each node also references a plane in the plane array. When determining the player's viewpoint, the engine is trying to find which leaf the viewpoint falls inside. It first compares the coordinates of the point with the plane referenced in the headnode (Node 0). If the point is in front of the plane, it then moves to the first child of the node; otherwise, it moves to the second child. If the child is a leaf, then it has completed its task. If it is another node, it then performs the same check against the plane referenced in this node, and follows the children as before. It therefore traverses the BSP tree until it finds which leaf the viewpoint lies in. The leaves, then, completely divide up the map volume into a set of non-overlapping, convex volumes defined by the planes of their parent nodes.

For more information on how the BSP tree is constructed, see the article "BSP for dummies".

The node array consists of 32-byte structures:

```cpp struct dnode_t {

`   int             planenum;       // index into plane array`
`   int             children[2];    // negative numbers are -(leafs + 1), not nodes`
`   short           mins[3];        // for frustum culling`
`   short           maxs[3];`
`   unsigned short  firstface;      // index into face array`
`   unsigned short  numfaces;       // counting both sides`
`   short           area;           // If all leaves below this node are in the same area, then`
`                                   // this is the area index. If not, this is -1.`
`   short           paddding;       // pad to 32 bytes length`

}; ```

`Planenum` is the entry in the plane array. The `children\[\]` members are the two children of this node; if positive, they are node indices; if negative, the value (-1-*child*) is the index into the leaf array (e.g., the value -100 would reference leaf 99).

The members `mins\[\]` and `maxs\[\]` are coordinates of a rough bounding box surrounding the contents of this node. The `firstface` and `numfaces` are indices into the face array that show which map faces are contained in this node, or zero if none are. The `area` value is the map area of this node (see below). There can be a maximum of 65536 nodes in a map (MAX_MAP_NODES).

The leaf array is an array with 56 or 32 bytes per element, depending on the lump version:

```cpp struct dleaf_t {

`   int             contents;             // OR of all brushes (not needed?)`
`   short           cluster;              // cluster this leaf is in`
`   short           area:9;               // area this leaf is in`
`   short           flags:7;              // flags`
`   short           mins[3];              // for frustum culling`
`   short           maxs[3];`
`   unsigned short  firstleafface;        // index into leaffaces`
`   unsigned short  numleaffaces;`
`   unsigned short  firstleafbrush;       // index into leafbrushes`
`   unsigned short  numleafbrushes;`
`   short           leafWaterDataID;      // -1 for not in water`

`   //!!! NOTE: for lump version 0 (usually in maps of version 19 or lower) uncomment the next line`
`   //CompressedLightCube   ambientLighting;      // Precaculated light info for entities.`
`   short                 padding;              // padding to 4-byte boundary`

}; ```

The leaf structure has similar contents to the node structure, except it has no children and no reference plane. Additional entries are the `contents` flags (see the brush lump, above), which shows the contents of any brushes in the leaf, and the `cluster` number of the leaf (see below). The `area` and `flags` members share a 16-bit bitfield and contain the area number and flags relating to the leaf. `Firstleafface` and `numleaffaces` index into the leafface array and show which faces are inside this leaf, if any. `Firstleafbrush` and `numleafbrushes` likewise index brushes inside this leaf through the leafbrush array.

The `ambientLighting` element is related to lighting of objects in the leaf, and consists of a CompressedLightCube structure, which is 24 bytes in length. Version 17 BSP files have a modified dleaf_t structure that omits the ambient lighting data, making the entry for each leaf only 32 bytes in length. The same shortened structure is also used for version 20 BSP files, with the ambient lighting information for LDR and HDR probably contained in the new lumps 55 and 56.

All leaves are convex polyhedra, and are defined by the planes of their parent nodes. They do not overlap. Any point in the coordinate space is in one and only one leaf of the map. A leaf which is not filled with a solid brush and can be entered by the player in the usual course of the game has a cluster number set; this is used in conjunction with the visibility information (below).

There are usually multiple, unconnected BSP trees in a map. Each one corresponds to an entry in model array (see below) and the headnode of each tree is referenced there. The first tree is the worldspawn model, the overall geometry of the level. Successive trees are the models of each brush entity in the map.

The creation of the BSP tree is done by the VBSP program, during the first phase of map compilation. Exactly how the tree is created, and how the map is divided into leaves, can be influenced by the map author by the use of HINT brushes, func_details, and the careful layout of all brushes in the map.

### Source leaf-face and leaf-brush lumps

The leafface lump **(Lump 16)** is an array of unsigned shorts which are used to map from faces referenced in the leaf structure to indices in the face array. The leafbrush lump (also an array of unsigned shorts)**(Lump 17)** does the same thing for brushes referenced in leaves. Their maximum sizes are both 65536 entries (MAX_MAP_LEAFFACES, MAX_MAP_LEAFBRUSHES).

### Source texture data

The texture information in a map is split across a number of different lumps. The Texinfo lump is the most fundamental, referenced by the face and brushside arrays, and it in turn references the other texture lumps.

#### Texinfo

The texinfo lump **(Lump 6)** contains an array of `texinfo_t` structures:

```cpp struct texinfo_t {

`   float   textureVecs[2][4];    // [s/t][xyz offset]`
`   float   lightmapVecs[2][4];   // [s/t][xyz offset] - length is in units of texels/area`
`   int     flags;                // miptex flags overrides`
`   int     texdata;              // Pointer to texture name, size, etc.`

} ```

Each texinfo is 72 bytes long.

The first array of floats is in essence two vectors that represent how the texture is orientated and scaled when rendered on the world geometry. The two vectors, **s** and **t**, are the mapping of the left-to-right and down-to-up directions in the texture pixel coordinate space, onto the world. Each vector has an x, y, and z component, plus an offset which is the "shift" of the texture in that direction relative to the world. The length of the vectors represent the scaling of the texture in each direction.

The 2D coordinates (*u, v*) of a texture pixel (or *texel*) are mapped to the world coordinates (*x, y, z*) of a point on a face by:

*u* = *tv*0,0 * *x* + *tv*0,1 * *y* + *tv*0,2 * *z* + *tv*0,3

*v* = *tv*1,0 * *x* + *tv*1,1 * *y* + *tv*1,2 * *z* + *tv*1,3

(ie. The dot product of the vectors with the vertex plus the offset in that direction. Where *tv*A,B is `textureVecs\[A\]\[B\]`.

Furthermore, after calculating (u, v), to convert them to texture coordinates which you would send to your graphics card, divide u and v by the width and height of the texture respectively.

The `lightmapVecs` float array performs a similar mapping of the lightmap samples of the texture onto the world. It is the same formula but with lightmapVecs instead of textureVecs, and then subtracting the \[0\] and \[1\] values of LightmapTextureMinsInLuxels for u and v respectively. LightmapTextureMinsInLuxels is referenced in dface_t;

The `flags` entry contains surface flags, as defined in *bspflags.h*).

#### Texdata

Finally the `texdata` entry is an index into the Texdata array, and specifies the actual texture.

The index of a Texinfo (referenced from a face or brushside) may be given as -1; this indicates that no texture information is associated with this face. This occurs on compiling brush faces given the SKIP, CLIP, or INVISIBLE type textures in the editor.

The texdata array **(Lump 2)** consists of the structures:

```cpp struct dtexdata_t {

`   Vector  reflectivity;            // RGB reflectivity`
`   int     nameStringTableID;       // index into TexdataStringTable`
`   int     width, height;           // source image`
`   int     view_width, view_height;`

}; ```

The `reflectivity` vector corresponds to the RGB components of the reflectivity of the texture, as derived from the material's .vtf file. This is probably used in radiosity (lighting) calculations of what light bounces from the texture's surface. The `nameStringTableID` is an index into the TexdataStringTable array (below). The other members relate to the texture's source image.

#### TexdataStringData and TexdataStringTable

The TexdataStringTable **(Lump 44)** is an array of integers which are offsets into the TexdataStringData (lump 43). The TexdataStringData lump consists of concatenated null-terminated strings giving the texture name.

There can be a maximum of 12288 texinfos in a map (MAX_MAP_TEXINFO). There is a limit of 2048 texdatas in the array (MAX_MAP_TEXDATA) and up to 256000 bytes in the TexdataStringData data block (MAX_MAP_TEXDATA_STRING_DATA). Texture name strings are limited to 128 characters (TEXTURE_NAME_LENGTH).

### Source model lump

A Model, in the terminology of the BSP file format, is a collection of brushes and faces, often called a "bmodel". It should not be confused with the prop models used in Hammer, which are usually called "studiomodels" in the SDK source.

The model lump **(Lump 14)** consists of an array of 48-byte `dmodel_t` structures:

```cpp struct dmodel_t {

`   Vector  mins, maxs;            // bounding box`
`   Vector  origin;                // for sounds or lights`
`   int     headnode;              // index into node array`
`   int     firstface, numfaces;   // index into face array`

}; ```

`Mins` and `maxs` are the bounding points of the model. `Origin` is the coordinates of the model in the world, if set. `Headnode` is the index of the top node in the node array of the BSP tree which describes this model. `Firstface` and `numfaces` index into the face array and give the faces which make up this model.

The first model in the array (Model 0) is always "worldspawn", the overall geometry of the whole map excluding entities (but including func_detail and func_ladder brushes). The subsequent models in the array are associated with brush entities, and referenced from the entity lump.

There is a limit of 1024 models in a map (MAX_MAP_MODELS), including the worldspawn model zero. This is increased to 4069 in 2.

### Source visibility lump

The visibility lump **(Lump 4)** is in a somewhat different format to the previously mentioned lumps. To understand it, some discussion of how the Source engine's visibility system works in necessary.

As mentioned in the Node and leaf lumps section above, every point in the map falls into exactly one convex volume called a leaf. All leaves that are on the inside of the map (not touching the void), and that are not covered by a solid brush can potentially have the player's viewpoint inside it during normal gameplay. Each of these enterable leaves (also called *visleaves*) gets assigned a cluster number. In Source BSP files, each enterable leaf corresponds to just one cluster.

(The terminology is slightly confusing here. According to the "Quake 2 BSP File Format" article, in the Q2 engine there could be multiple adjacent leaves in each cluster - thus the cluster is so called because it is a cluster of leaves. It seems from the SDK source that this situation may also occur during the compilation of Source maps; however, after the VVIS compile process is finished these adjacent leaves (and their parent nodes) are generally merged into a single leaf. In older Source maps (prior to 4) it seems there is only ever one leaf per cluster. However, in some CS:GO maps multiple leaves can belong to the same cluster in the final compiled BSP. This seems to occur particularly in the 3D skybox of most CS:GO maps, and can be seen in the main playable area of more recently refurbished maps such as de_cbble and de_nuke.)

Each cluster, then, is a volume in the map that the player can potentially be in. To render the map quickly, the game engine draws the geometry of only those clusters which are visible from the current cluster. Clusters which are completely occluded from view from the player's cluster need not be drawn. Calculating cluster-to-cluster visibility is the responsibility of the VVIS compile tool, and the resulting data is stored in the Visibility lump.

Once the engine knows a cluster is visible, the leaf data references all faces present in that cluster, allowing the contents of the cluster to be rendered.

The data is stored as an array of bit-vectors; for each cluster, a list of which other clusters are visible from it are stored as individual bits (1 if visible, 0 if occluded) in an array, with the *n*th bit position corresponding to the *n*th cluster. This is known as the cluster's Potentially Visible Set (PVS). Because of the large size of this data, the bit vectors are compressed by run-length encoding groups of zero bits in each vector.

There is also a Potentially Audible Set (PAS) array created for each cluster; this marks which clusters can hear sounds occurring in other clusters. The PAS seems to be created by merging the PVS bits of all clusters in current cluster's PVS.

The Visibilty lump is defined as:

```cpp struct dvis_t {

`   int numclusters;`
`   int byteofs[numclusters][2]`

}; ```

The first integer is the number of clusters in the map. It is followed by an array of integers giving the byte offset from the start of the lump to the start of the PVS bit array for each cluster, followed by the offset to the PAS array. Immediately following the array are the compressed bit vectors.

The decoding of the run-length compression works as follows: To find the PVS of a given cluster, start at the byte given by the offset in the `byteofs\[\]` array. If the current byte in the PVS buffer is zero, the following byte multiplied by 8 is the number of clusters to skip that are not visible. If the current byte is non-zero, the bits that are set correspond to clusters that are visible from this cluster. Continue until the number of clusters in the map is reached.

Example C code to decompress the bit vectors can be found in the "Quake 2 BSP File Format" document.

The maximum size of the Visibility lump is 0x1000000 bytes (MAX_MAP_VISIBILITY); that is, 16 Mb.

### Source entity lump

> **Note:** *See also: Patching levels with lump files*

The entity lump **(Lump 0)** is a null-terminated ASCII text buffer which stores the entity data in a format very similar to MAP files, but without any brushes. Its general form is:

``` {

`   "world_maxs" "480 480 480"`
`   "world_mins" "-480 -480 -224"`
`   "maxpropscreenwidth" "-1"`
`   "skyname" "sky_wasteland02"`
`   "classname" "worldspawn"`

} {

`   "origin" "-413.793 -384 -192"`
`   "angles" "0 0 0"`
`   "classname" "info_player_start"`

} {

`   "model" "*1"`
`   "targetname" "secret_1"`
`   "origin" "424 -1536 1800"`
`   "Solidity" "1"`
`   "StartDisabled" "0"`
`   "InputFilter" "0"`
`   "disablereceiveshadows" "0"`
`   "disableshadows" "0"`
`   "rendermode" "0"`
`   "renderfx" "0"`
`   "rendercolor" "255 255 255"`
`   "renderamt" "255"`
`   "classname" "func_brush"`

} ```

Entities are defined between opening and closing braces (`{` and `}`) and list on each line a pair of key/value properties inside quotation marks. The first entity is always worldspawn. The `classname` property gives the entity type, and the `targetname` property gives the entity's name as defined in Hammer (if it has one). The `model` property is slightly special if it starts with an asterisk (*), the following number is an index into the model array (see above) which corresponds to a bmodel. Otherwise, the value contains the name of a compiled model, or sometimes a sprite. Other key/value pairs correspond to the properties of the entity as set in Hammer. Outputs are stored as regular keyvalues.

> **Note:** Some entities (including func_detail, env_cubemap, info_overlay and prop_static) are internal, and are stripped from the entity lump during the compile process, normally because they are absorbed by the world.

There is no limit on the size of the entity lump inside the engine. VBSP has `MAX_MAP_ENTITIES`, which differs from the engine's actual entity limit, and as such can be circumnavigated with a custom VBSP. Each key can be a maximum of 32 characters (`MAX_KEY`) and the value up to 1024 characters (`MAX_VALUE`).

In Team Fortress 2 the Entity lump may be compressed. In such case the entity data is encoded using LZMA algorithm (see Lump compression).

### Source game lump

The Game lump **(Lump 35)** seems to be intended to be used for map data that is specific to a particular game using the Source engine, so that the file format can be extended without altering the previously defined format. It starts with a game lump header:

```cpp struct dgamelumpheader_t {

`   int lumpCount;  // number of game lumps`
`   dgamelump_t gamelump[lumpCount];`

}; ```

where the gamelump directory array is defined by:

```cpp struct dgamelump_t {

`   int             id;        // gamelump ID`
`   unsigned short  flags;     // flags`
`   unsigned short  version;   // gamelump version`
`   int             fileofs;   // offset to this gamelump`
`   int             filelen;   // length`

}; ```

The gamelump is identified by the 4-byte `id` member, which defines what data is stored in it, and the byte position of the data and its length is given in `fileofs` and `filelen`. Note that `fileofs` is relative to the beginning of the BSP file, not to the game lump offset. One exception is the console version of Portal 2, where `fileofs` is relative to the game lump offset, as one would expect.

#### Static props

Of interest is the gamelump which is used to store prop_static entities, which uses the gamelump ID of 'sprp' ASCII (1936749168 decimal). Unlike most other entities, static props are not stored in the entity lump. The gamelump formats used in Source are defined in the *public/gamebspfile.h* header file.

The first element of the static prop game lump is the dictionary; this is an integer count followed by the list of model (prop) names used in the map:

```cpp struct StaticPropDictLump_t {

`   int dictEntries;`
`   char    name[128][dictEntries]; // model name`

}; ```

Each `name` entry is 128 characters long, null-padded to this length.

Following the dictionary is the leaf array:

```cpp struct StaticPropLeafLump_t {

`   int leafEntries;`
`   unsigned short  leaf[leafEntries];`

}; ```

Presumably, this array is used to index into the leaf lump to locate the leaves that each prop static is located in. Note that a prop static may span several leaves.

Next, an integer giving the number of `StaticPropLump_t` entries, followed by that many structures themselves:

```cpp struct StaticPropLump_t {

`   // v4`
`   Vector          Origin;            // origin`
`   QAngle          Angles;            // orientation (pitch yaw roll)`
`   `
`   // v4`
`   unsigned short  PropType;          // index into model name dictionary`
`   unsigned short  FirstLeaf;         // index into leaf array`
`   unsigned short  LeafCount;`
`   unsigned char   Solid;             // solidity type`
`   // every version except v7*`
`   unsigned char   Flags;`
`   // v4 still`
`   int             Skin;              // model skin numbers`
`   float           FadeMinDist;`
`   float           FadeMaxDist;`
`   Vector          LightingOrigin;    // for lighting`
`   // since v5`
`   float           ForcedFadeScale;   // fade distance scale`
`   // v6, v7, and v7* only`
`   unsigned short  MinDXLevel;        // minimum DirectX version to be visible`
`   unsigned short  MaxDXLevel;        // maximum DirectX version to be visible`
`   // v7* only`
`   unsigned int    Flags;`
`   unsigned short  LightmapResX;      // lightmap image width`
`   unsigned short  LightmapResY;      // lightmap image height`
`   // since v8`
`   unsigned char   MinCPULevel;`
`   unsigned char   MaxCPULevel;`
`   unsigned char   MinGPULevel;`
`   unsigned char   MaxGPULevel;`
`   // since v7`
`   color32         DiffuseModulation; // per instance color and alpha modulation`
`   // v9 and v10 only`
`   bool            DisableX360;       // if true, don't show on XBox 360 (4-bytes long)`
`   // since v10`
`   unsigned int    FlagsEx;           // Further bitflags.`
`   // since v11`
`   float           UniformScale;      // Prop scale`

}; ```

The coordinates of the prop are given by the `Origin` member; its orientation (pitch, yaw, roll) is given by the `Angles` entry, which is a 3-float vector. The `PropType` element is an index into the dictionary of prop model names, given above. The other elements correspond to the location of the prop in the BSP structure of the map, its lighting, and other entity properties as set in Hammer. The other elements (`ForcedFadeScale`, etc.) are only present in the static prop structure if the gamelump's specified version is high enough (see `dgamelump_t.version`); both version 4 and version 5 static prop gamelumps are used in official Half-Life 2 maps. Version 6 has been encountered in Team Fortress 2; Version 7 is used in some Left 4 Dead maps, and a modified version 7 is present in Zeno Clash maps. Version 8 is used predominantly in Left 4 Dead, and version 9 in Left 4 Dead 2. The new version 10 appears in Tactical Intervention. Version 11 is used in 4 since the addition of uniform prop scaling (before this it was version 10). After version 7, DX level options were removed. In version 11 XBox 360 flags were removed.

Version 7* is used by games built on 4 (Team Fortress 2, 4, etc.) and may come across as either version 7 or 10. Specifically, Team Fortress 2 has referred to it as version 7 in the past but now refers to it as version 10 even though they are identical. This version's structure is based on version 6 but rearranged such that `Flags` is an `int` and at the bottom, above two new entries. These new entries (`LightmapResX` and `LightmapResY`) control the width and height of the prop's lightmap image and are specific to this version.

For a list of flags used by Flags and FlagsEX, see static prop flags/Static_prop_flags).

#### Other

Other gamelumps used in Source BSP files are the detail prop gamelump (`dprp`), and the detail prop lighting lump (`dplt` for LDR and `dplh` for HDR). These are used for prop_detail entities (grass tufts, etc.) automatically emitted by certain textures when placed on displacement surfaces.

There does not seem to be a specified limit on the size of the game lump.

### Source displacement data

Displacement surfaces are the most complex parts of a BSP file, and only part of their format is covered here. Their data is split over a number of different data lumps in the file, but the fundamental reference to them is through the dispinfo lump **(Lump 26)**. Dispinfos are referenced from the face, original face, and brushside arrays.

#### DispInfo

```cpp struct ddispinfo_t {

`   Vector                startPosition;                // start position used for orientation`
`   int                   DispVertStart;                // Index into LUMP_DISP_VERTS.`
`   int                   DispTriStart;                 // Index into LUMP_DISP_TRIS.`
`   int                   power;                        // power - indicates size of surface (2^power 1)`
`   int                   minTess;                      // minimum tesselation allowed`
`   float                 smoothingAngle;               // lighting smoothing angle`
`   int                   contents;                     // surface contents`
`   unsigned short        MapFace;                      // Which map face this displacement comes from.`
`   int                   LightmapAlphaStart;           // Index into ddisplightmapalpha.`
`   int                   LightmapSamplePositionStart;  // Index into LUMP_DISP_LIGHTMAP_SAMPLE_POSITIONS.`
`   CDispNeighbor         EdgeNeighbors[4];             // Indexed by NEIGHBOREDGE_ defines.`
`   CDispCornerNeighbors  CornerNeighbors[4];           // Indexed by CORNER_ defines.`
`   unsigned int          AllowedVerts[10];             // active verticies`

}; ```

The structure is 176 bytes long. The `startPosition` element is the coordinates of the first corner of the displacement. `DispVertStart` and `DispTriStart` are indices into the DispVerts and DispTris lumps. The `power` entry gives the number of subdivisions in the displacement surface - allowed values are 2, 3 and 4, and these correspond to 4, 8 and 16 subdivisions on each side of the displacement surface. The structure also references any neighbouring displacements on the sides or the corners of this displacement through the `EdgeNeighbors` and `CornerNeighbors` members. There are complex rules governing the order that these neighbour displacements are given; see the comments in *bspfile.h* for more. The `MapFace` value is an index into the face array and is face that was turned into a displacement surface. This face is used to set the texture and overall physical location and boundaries of the displacement.

#### DispVerts

The DispVerts lump **(Lump 33)** contains the vertex data of the displacements. It is given by:

```cpp struct dDispVert {

`   Vector  vec;    // Vector field defining displacement volume.`
`   float   dist;   // Displacement distances.`
`   float   alpha;  // "per vertex" alpha values.`

}; ```

where `vec` is the normalized vector of the offset of each displacement vertex from its original (flat) position; `dist` is the distance the offset has taken place; and `alpha` is the alpha-blending of the texture at that vertex.

A displacement of power *p* references (2^*p* + 1)^2 dispverts in the array, starting from the `DispVertStart` index.

#### DispTris

The DispTris lump **(Lump 48)** contains "triangle tags" or flags related to the properties of a particular triangle in the displacement mesh:

```cpp struct dDispTri {

`   unsigned short Tags;   // Displacement triangle tags.`

}; ```

where the flags are:

| Name                       | Value |
|----------------------------|-------|
| `DISPTRI_TAG_SURFACE`    | 0x1   |
| `DISPTRI_TAG_WALKABLE`   | 0x2   |
| `DISPTRI_TAG_BUILDABLE`  | 0x4   |
| `DISPTRI_FLAG_SURFPROP1` | 0x8   |
| `DISPTRI_FLAG_SURFPROP2` | 0x10  |

There are 2x(2^*p*)^2 DispTri entries for a displacement of power *p*. They are presumably used to indicate properties for each triangle of the displacement such as whether the surface is walkable at that point (not too steep to climb).

There are a limit of 2048 Dispinfos per map, and the limits of DispVerts and DispTris are such that all 2048 displacements could be of power 4 (maximally subdivided).

Other displacement-related data are the DispLightmapAlphas **(Lump 32)** and DispLightmapSamplePos **(Lump 34)** lumps, which seem to relate to lighting of each displacement surface.

### Pakfile

The Pakfile lump **(Lump 40)** is a special lump that can contains multiple files which are embedded into the bsp file. Usually, they contain special texture (.vtf) and material (.vmt) files which are used to store the reflection maps from env_cubemap entities in the map; these files are built and placed in the Pakfile lump when the `buildcubemaps` console command is executed. The Pakfile can optionally contain such things as custom textures and prop models used in the map, and are placed into the bsp file by using the BSPZIP program (or alternate programs such as Pakrat). These files are integrated into the game engine's file system and will be loaded preferentially before externally located files are used.

The format of the Pakfile lump is identical to that used by the Zip compression utility when no compression is specified (i.e., the individual files are stored in uncompressed format). In some branches, such as 2, Garry's Mod, 2, and 2, LZMA compression can be used as well. If the Pakfile lump is extracted and written to a file, it can therefore be opened with WinZip and similar programs.

The header *public/zip_uncompressed.h* defines the structures present in the Pakfile lump. The last element in the lump is a `ZIP_EndOfCentralDirRecord` structure. This points to an array of `ZIP_FileHeader` structures immediately preceeding it, one for each file present in the Pak. Each of these headers then point to `ZIP_LocalFileHeader` structures that are followed by that file's data.

The Pakfile lump is usually the last element of the bsp file.

### Cubemap

The Cubemap lump **(Lump 42)** is an array of 16-byte `dcubemapsample_t` structures:

```cpp struct dcubemapsample_t {

`   int    origin[3];    // position of light snapped to the nearest integer`
`   int    size;         // resolution of cubemap, 0 - default`

}; ```

The `dcubemapsample_t` structure defines the location of a env_cubemap entity in the map. The `origin` member contains integer x,y,z coordinates of the cubemap, and the `size` member is resolution of the cubemap, specified as 2^(*size*-1) pixels square. If set as 0, the default size of 6 (32x32 pixels) is used. There can be a maximum of 1024 (MAX_MAP_CUBEMAPSAMPLES) cubemaps in a file.

When the "buildcubemaps" console command is performed, six snapshots of the map (one for each direction) are taken at the location of each env_cubemap entity. These snapshots are stored in a multi-frame texture (vtf) file, which is added to the Pakfile lump (see above). The textures are named `cX_Y_Z.vtf`, where (X,Y,Z) are the (integer) coordinates of the corresponding cubemap.

Faces containing materials that are environment mapped (e.g. shiny textures) reference their assigned cubemap through their material name. A face with a material named (e.g.) `walls/shiny.vmt` is altered (new Texinfo & Texdata entries are created) to refer to a renamed material `maps/*mapname*/walls/shiny_X_Y_Z.vmt`, where (X,Y,Z) are the cubemap coordinates as before. This .vmt file is also stored in the Pakfile, and references the cubemap .vtf file through its `\$envmap` property.

Version 20 files contain extra `cX_Y_Z.hdr.vtf` files in the Pakfile lump, containing HDR texture files in RGBA16161616F (16-bit per channel) format.

### Overlay

Unlike the simpler decals (infodecal entities), info_overlays are removed from the entity lump and stored separately in the Overlay lump **(Lump 45)**. The structure is reflects the properties of the entity in Hammer almost exactly:

```cpp struct doverlay_t {

`   int             Id;`
`   short           TexInfo;`
`   unsigned short  FaceCountAndRenderOrder;`
`   int             Ofaces[OVERLAY_BSP_FACE_COUNT];`
`   float           U[2];`
`   float           V[2];`
`   Vector          UVPoints[4];`
`   Vector          Origin;`
`   Vector          BasisNormal;`

}; ```

The `FaceCountAndRenderOrder` member is split into two parts; the lower 14 bits are the number of faces that the overlay appears on, with the top 2 bits being the render order of the overlay (for overlapping decals). The `Ofaces` array, which is 64 elements in size (OVERLAY_BSP_FACE_COUNT) are the indices into the face array indicating which map faces the overlay should be displayed on. The other elements set the texture, scale, and orientation of the overlay decal. There is no enforced limit on overlays inside the engine. VBSP enforces a limit of 512 (`MAX_MAP_OVERLAYS`, 1024 in 4), but custom compilers can circumvent this.

### Lighting

The lighting lump **(Lump 8)** is used to store the static lightmap samples of map faces. Each lightmap sample is a colour tint that multiplies the colours of the underlying texture pixels, to produce lighting of varying intensity. These lightmaps are created during the VRAD phase of map compilation and are referenced from the `dface_t` structure. The current lighting lump version is 1.

Each `dface_t` may have a up to four lightstyles (`MAXLIGHTMAPS`) defined in its `styles\[\]` array (which contains 255 to represent no lightstyle). The number of luxels in each direction of the face is given by the two `LightmapTextureSizeInLuxels\[\]` members (plus 1), and the total number of luxels per face is thus:

`(LightmapTextureSizeInLuxels\[0\] + 1) * (LightmapTextureSizeInLuxels\[1\] + 1)`

Each face gives a byte offset into the lighting lump in its `lightofs` member (if no lighting information is used for this face e.g. faces with skybox, nodraw and invisible textures, `lightofs` is -1.) There are (*number of lightstyles*)*(*number of luxels*) lightmap samples for each face, where each sample is a 4-byte ColorRGBExp32 structure:

```cpp struct ColorRGBExp32 {

`   byte r, g, b;`
`   signed char exponent;`

}; ```

Standard RGB format can be obtained from this by multiplying each colour component by 2^(*exponent*). For faces with bumpmapped textures, there are four times the usual number of lightmap samples, with one lightmap lit from each normal axis, and a fourth flat one used when bumpmapping is disabled.

Immediately preceeding the `lightofs`-referenced sample group, there are single samples containing the average lighting on the face, one for each lightstyle, in reverse order from that given in the `styles\[\]` array.

Version 20 BSP files contain a second, identically formatted lighting lump **(Lump 53)**. This stores the lightmap which is used when HDR is enabled. As the format in which the lightmaps are stored is identical between the two lumps, it is possible for a modified VRAD (such as VRAD++) to have both lumps point to the same lightmap data, saving significantly on file size.

The maximum size of the lighting lump is 0x1000000 bytes (MAX_MAP_LIGHTING), i.e. 16 MB, and can be mapped onto a 1024x512x32 atlas. This limitation is not enforced in the engine and compilers can freely exceed it.

> **Needs confirmation:** What size atlas does Source actually use? IdTech 2 and GoldSrc used 128x128 atlases (see AllocBlock).

### Ambient Lighting

The ambient lighting lumps **(Lumps 55 and 56)** are present in BSP version 20 and later. Lump 55 is used for HDR lighting, and Lump 56 is used for LDR lighting. These lumps are used to store the volumetric ambient lighting information in each leaf (i.e. lighting information for entities such as NPCs, the viewmodel, and non-static props). Prior to version 20, this data was stored in the leaf lump (Lump 10), in the `dleaf_t` structure, with far less precision than this newer lump allows.

Both ambient lighting lumps are arrays of `dleafambientlighting_t` structures:

```cpp struct dleafambientlighting_t {

`   CompressedLightCube cube;`
`   byte x;     // fixed point fraction of leaf bounds`
`   byte y;     // fixed point fraction of leaf bounds`
`   byte z;     // fixed point fraction of leaf bounds`
`   byte pad;   // unused`

}; ```

Each leaf is associated with a number of these `dleafambientlighting_t` structures, each of which contains a cube of ambient light data at the position specified by the `x`, `y`, and `z` members. These coordinates are stored as fractions of the leaf's bounding box, i.e. a value of 0 for `x` represents the westmost position in the leaf, a value of 255 represents the eastmost position in the leaf, and a value of 128 represents the center of the leaf.

The lighting data for each sample is represented by a `CompressedLightCube` structure, which is simply an array of 6 `ColorRGBExp32` structures as described in the previous section:

```cpp struct CompressedLightCube {

`   ColorRGBExp32 m_Color[6];`

}; ```

Each lighting sample in the array corresponds to the amount of lighting being received from each cardinal direction in 3D space.

At compile time, VRAD will randomly generate a number of ambient light sample positions for each leaf, and store the lighting information at each sample point in a `dleafambientlighting_t` structure. To associate each leaf with its collection of ambient samples, the ambient lighting index lumps **(Lumps 51 and 52)** are used. Lump 51 stores ambient light index information for HDR, and lump 52 stores the same information for LDR.

The ambient light index lumps are arrays of `dleafambientindex_t` structures:

```cpp struct dleafambientindex_t {

`   unsigned short ambientSampleCount;`
`   unsigned short firstAmbientSample;`

}; ```

The Nth `dleafambientindex_t` structure in this array always corresponds to the Nth leaf in the `dleaf_t` array. The `ambientSampleCount` field is the number of ambient samples associated with the corresponding leaf, and `firstAmbientSample` is an index into the ambient lighting array, referring to the first sample in the array that is associated with this leaf.

### Occlusion

The occlusion lump **(Lump 9)** contains the polygon geometry and some flags used by func_occluder entities. Unlike other brush entities, func_occluders don't use the 'model' key in the entity lump. Instead, the brushes are split from the entities during the compile process and numeric occluder keys are assigned as 'occludernum'. Brush sides textured with `tools/toolsoccluder` or `tools/toolstrigger` are then stored together with the occluder keys and some additional info in this lump.

The lump is divided into three parts and begins with a integer value with the total number of occluders, followed by an array of `doccluderdata_t` fields of the same size. The next part begins with another integer value, this time for the total number of occluder polygons, as well as an array of `doccluderpolydata_t` fields of equal size. Part three begins with another integer value for the amount of occluder polygon vertices, followed by an array of integer values for the vertex indices, again of the same size.

```cpp struct doccluder_t {

`   int         count;`
`   doccluderdata_t     data[count];`
`   int         polyDataCount;`
`   doccluderpolydata_t polyData[polyDataCount];`
`   int         vertexIndexCount;`
`   int         vertexIndices[vertexIndexCount];`

}; ```

The `doccluderdata_t` structure contains flags and dimensions of the occluder, as well as the area where it remains. `firstpoly` is the first index into the `doccluderpolydata_t` with a total of `polycount` entries.

```cpp struct doccluderdata_t {

`   int flags;`
`   int firstpoly;  // index into doccluderpolys`
`   int polycount;  // amount of polygons`
`   Vector  mins;           // minima of all vertices`
`   Vector  maxs;           // maxima of all vertices`
`   // since v1`
`   int area;`

}; ```

Occluder polygons are stored in the `doccluderpolydata_t` structure and contain the `firstvertexindex` field, which is the first index into the vertex array of the occluder, which are again indices for the vertex array of the vertex lump **(Lump 3)**. The total number of vertex indices is stored in `vertexcount`.

```cpp struct doccluderpolydata_t {

`   int firstvertexindex;   // index into doccludervertindices`
`   int vertexcount;        // amount of vertex indices`
`   int planenum;`

}; ```

### Physics

The physcollide lump **(Lump 29)** contains physics data for the world.

The lump consists of a sequence of *models*, where each model consists of:

- a dphysmodel_t header

`   struct dphysmodel_t`
`   {`
`       int modelIndex;  // Perhaps the index of the model to which this physics model applies?`
`       int dataSize;    // Total size of the collision data sections`
`       int keydataSize; // Size of the text section`
`       int solidCount;  // Number of collision data sections`
`   };`

- a series of collision data sections (including compactsurfaceheader_t header)
- a text section

The lump is terminated by a dphysmodel_t structure with the modelIndex set to -1.

The last two parts appear to be identical to the PHY file format, which means their exact contents are unknown. Note that the compactsurfaceheader_t structure contains the data size of each collision data section (including the rest of the header), so the lump can be parsed as follows:

`   while(true) {`
`       header = readHeader;`
`       if(header.modelIndex == -1)`
`           break;`
`       `
`       for(int k = 0; k  **Needs confirmation:** Does the worldlights lump's dynamic lighting work by creating elights on the MDL?

> **Note:** If VRAD tries to exceed MAX_MAP_WORLDLIGHTS, it will spit out a too many lights error. This is a compiler limit, not an engine one, and can be bypassed with a custom RAD compiler.

### Other

> **TODO:** Some of these information are likely guesses and need further research.

- The Areas lump **(Lump 20)** references the Areaportals lump **(Lump 21)** and is used with func_areaportal and func_areaportalwindow entities to define sections of the map that can be switched to render or not render.
- The Portals **(Lump 22)**, Clusters **(Lump 23)**, PortalVerts **(Lump 24)**, ClusterPortals **(Lump 25)**, and ClipPortalVerts **(Lump 41)** lumps are used by the VVIS phase of the compile to ascertain which clusters can see which other clusters. A cluster is a player-enterable leaf volume in the map (see above). A "portal" is a polygon boundary between a cluster or leaf and an adjacent cluster or leaf. Most of this information is also used by the VRAD program to calculate static lighting, and then is removed from the bsp file.

- PhysCollide Lumps **(Lump 29)** and PhysCollideSurface **(Lump 49)** lumps seem to be related to the physical simulation of entity collisions in the game engine.
- The VertNormal **(Lump 30)** and VertNormalIndices **(Lump 31)** lumps may be related to smoothing of lightmaps on faces.

- The FaceMacroTextureInfo lump **(Lump 47)** is a short array containing the same number of members as the number of faces in the map. If the entry for a face contains anything other than -1 (0xFFFF), it is an index of a texture name in the TexDataStringTable. In VRAD, the corresponding texture is mapped onto the world extents, and used to modulate the lightmaps of that face. There is also a base macro texture (located at `materials/macro/*mapname*/base.vtf`) that is applied to all faces if found. Only maps in VTMB seem to make any use of macro textures.
- LeafWaterData **(Lump 36)** and LeafMinDistToWater **(Lump 46)** lumps may be used to determine player position with respect to water volumes.

- The Primitives **(Lump 37)**, PrimVerts **(Lump 38)** and PrimIndices **(Lump 39)** lumps are used in reference to "non-polygonal primitives". They are also sometimes called "waterstrips", "waterverts" and "waterindices" in the SDK Source, since they were originally only used to subdivide water meshes. They are now used to prevent the appearance of cracks between adjacent faces, if the face edges contain a "T-junction" (a vertex collinearly between two other vertices). The PrimIndices lump defines a set of triangles between face vertices, that tessellate the face. They are referenced from the Primatives lump, which is in turn referenced by the face lump data. Current maps do not seem to use the PrimVerts lump at all. (Ref.)
- Version 20 files containing HDR lighting information have four extra lumps, the contents of which are currently uncertain. Lump 53 is always the same size as the standard lighting lump **(Lump 8)** and probably contains higher-precision data for each lightmap sample. Lump 54 is the same size as the worldlight lump **(Lump 15)** and presumably contains HDR-related data for each light entity.

## CRC32 checksum

Despite not being a part of BSP format, a CRC32 checksum of a BSP map plays an important role. It is used to compare clientside and serverside version of a map file. In case of the checksum being different an error is thrown ("Your map *map_name.bsp* differs from the server").

BSP map checksum is not merely a checksum of an entire file - instead, it is calculated based only on BSP lumps, excluding the Entity lump **(Lump 0)**. BSP header does not contribute to the result, additionaly, because the lump bytes are fed into CRC algorithm in an order of their indices (Entity lump, index 0 - first, Planes lump, index 1 - second etc.) the order they are stored in a file does not affect the final result (except the Game lump **(Lump 35)** as the `fileofs` of Game lumps is relative to the start of the file).

Java code for calculating the checksum (BSPEntSpy, SourceBSPFile.java):

```java public long computeChecksum throws IOException {

`   crcAlgo.reset;`
`       `
`   byte[] block = new byte[10240];`
`   for(GenericLump lump : lumps) {`
`       if(lump.index == ENTLUMP)`
`           continue;`
`           `
`       bspfile.seek(lump.offset);`
`           `
`       int toRead = (int)lump.length;`
`           `
`       while(toRead > 0) {`
`           int read = bspfile.read(block, 0, (int)Math.min(toRead, block.length));`
`               `
`           crcAlgo.update(block, 0, read);`
`           toRead -= read;`
`       }`
`   }`
`       `
`   return crcAlgo.getValue;`

} ```

## References

```
