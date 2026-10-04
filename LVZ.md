<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>LVZ</span></h1><p><code><span>*.lvz</span></code><span> is the </span><strong><span>Master WRLD</span></strong><span> format used by Rockstar Leeds in </span><strong><span>Grand Theft Auto: Liberty City Stories</span></strong><span> and </span><strong><span>Grand Theft Auto: Vice City Stories</span></strong><span>.</span></p><p><span>An LVZ is the top-level world resource for a streamed map area. It contains shared world resources, world-group data, subordinate WRLD references, placement-related tables, interior data, timeobject data, 2dfx data, resource lookup tables, and pointer relocation information.</span></p><p><span>LVZ files are used together with the area's IMG data. Some resources referenced by the LVZ or subordinate WRLD data are stored in the IMG rather than directly inside the LVZ.</span></p><p><span>File roles:</span></p><pre><code><span>.lvz   Master WRLD
.wrld  subordinate WRLD
.img   streamed resources</span></code></pre><h2><span>Contents</span></h2><ol start="1"><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#game-and-platform-coverage"><span>Game and platform coverage</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#binary-conventions"><span>Binary conventions</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#world-hierarchy"><span>World hierarchy</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#high-level-binary-layout"><span>High-level binary layout</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#global-container-header"><span>Global container header</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#pointer-relocation"><span>Pointer relocation</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#master-wrld-header"><span>Master WRLD header</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#resource-identification-table"><span>Resource identification table</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#world-groups"><span>World groups</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#subordinate-wrld-references"><span>Subordinate WRLD references</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#timeobject-table"><span>Timeobject table</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#2dfx-table"><span>2dfx table</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#interior-table"><span>Interior table</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#radar-texture-table"><span>Radar texture table</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#model-resources"><span>Model resources</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#material-data"><span>Material data</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#geometry-data"><span>Geometry data</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#texture-resources"><span>Texture resources</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#placement-data"><span>Placement data</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#local-and-global-coordinates"><span>Local and global coordinates</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#platform-specific-material-rows"><span>Platform-specific material rows</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#uv-decoding"><span>UV decoding</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#prelight"><span>Prelight</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-wrld"><span>LVZ and WRLD</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-dtz"><span>LVZ and DTZ</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-imgdir"><span>LVZ and IMG/DIR</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#related-formats"><span>Related formats</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#undocumented-fields"><span>Undocumented fields</span></a></p></li></ol><h2><span>Game and platform coverage</span></h2><p><span>LVZ is used by GTA Stories on PSP and PS2.</span></p>
Game | Platform | Master world format | Main differences
-- | -- | -- | --
Liberty City Stories | PSP | LVZ | PSP material rows and compact PSP geometry
Liberty City Stories | PS2 | LVZ | PS2 material rows and PS2 world geometry
Vice City Stories | PSP | LVZ | VCS PSP material rows and VCS world tables
Vice City Stories | PS2 | LVZ | VCS PS2 material rows and VCS world tables

<h2><span>Binary conventions</span></h2><p><span>Unless stated otherwise:</span></p><pre><code><span>1b   = 1 byte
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
ptr  = 32-bit local offset before relocation</span></code></pre><p><span>Stories world data is little-endian.</span></p><h2><span>World hierarchy</span></h2><p><span>World hierarchy:</span></p><pre><code><span>Master WRLD / LVZ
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
+-- radar texture references, LCS</span></code></pre><p><span>Subordinate WRLD data can be stored in the associated IMG rather than as separate loose </span><code><span>.wrld</span></code><span> files.</span></p><h2><span>High-level binary layout</span></h2><pre><code><span>LVZ / Master WRLD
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
+-- relocation/common FAT table</span></code></pre><p><span>The Master header is 800 bytes.</span></p><p><span>Not every resource used by the complete streamed area has to be stored directly inside the Master LVZ. Resources can also be referenced through subordinate WRLD data stored in the IMG.</span></p><h2><span>Global container header</span></h2><p><span>The WRLD-family global container header is 32 bytes.</span></p><pre><code><span>0x00  4b  signature
0x04  4b  WRLD type
0x08  4b  WRLD size
0x0C  4b  relocation/common FAT offset
0x10  4b  relocation/common FAT offset, repeated
0x14  4b  relocation entry count
0x18  4b  continuation address in IMG
0x1C  4b  reserved</span></code></pre><h3><span>Signature</span></h3><p><span>Stored signature:</span></p><pre><code><span>DLRW</span></code></pre><p><span>This is </span><code><span>WRLD</span></code><span> in little-endian byte order.</span></p><h3><span>WRLD type</span></h3><pre><code><span>1  Master WRLD / LVZ
0  subordinate WRLD</span></code></pre><h3><span>Continuation address</span></h3><p><span>The field at </span><code><span>0x18</span></code><span> is used by streamed subordinate resources stored in IMG.</span></p><p><span>For Master WRLD data:</span></p><pre><code><span>0x18 = 0</span></code></pre><p><span>in normal files.</span></p><h2><span>Pointer relocation</span></h2><p><span>LVZ stores local offsets in fields that become runtime pointers after loading.</span></p><p><span>The relocation/common FAT table contains the locations of pointer fields.</span></p><pre><code><span>pointer field location
    -&gt; listed in relocation table
    -&gt; local offset stored in field
    -&gt; loader adds resource base address
    -&gt; runtime pointer</span></code></pre><p><span>The relocation header fields are:</span></p><pre><code><span>0x0C  relocation table offset
0x10  relocation table offset copy
0x14  relocation entry count</span></code></pre><p><span>Each relocation entry is a 32-bit offset identifying a pointer-bearing field.</span></p><h2><span>Master WRLD header</span></h2><p><span>The Master WRLD header begins at:</span></p><pre><code><span>0x20</span></code></pre><p><span>Header size:</span></p><pre><code><span>800 bytes</span></code></pre><p><span>The first documented field is:</span></p><pre><code><span>0x20  4b  resource identification table pointer</span></code></pre><p><span>The header also contains world-group data, subordinate world references, and the fixed table references near the end of the structure.</span></p><p><span>Documented fields near the end of the header:</span></p><pre><code><span>0x320  4b  timeobject row count
0x324  4b  timeobject table pointer

0x328  4b  2dfx row count
0x32C  4b  2dfx table pointer

0x330  4b  interior WRLD row count
0x334  4b  interior table pointer

0x338  4b  radar texture count
0x33C  4b  radar texture-start table pointer</span></code></pre><p><span>The radar fields are used by LCS.</span></p><p><span>Unused/alignment areas can contain:</span></p><pre><code><span>AA AA AA AA ...</span></code></pre><h2><span>Resource identification table</span></h2><p><span>The resource identification table maps resource IDs to LVZ data.</span></p><p><span>For the Master WRLD:</span></p><pre><code><span>row size = 4 bytes</span></code></pre><p><span>Row:</span></p><pre><code><span>0x00  4b  resource pointer/offset</span></code></pre><p><span>The resource ID is implied by the row index.</span></p><p><span>Example:</span></p><pre><code><span>row 0 -&gt; resource ID 0
row 1 -&gt; resource ID 1
row 2 -&gt; resource ID 2
...</span></code></pre><p><span>Subordinate WRLDs use explicit resource IDs and therefore use a different row layout.</span></p><p><span>A resource ID can also refer to data reached through the subordinate WRLD/IMG data. It should not be assumed that every referenced model or texture is stored directly in the Master LVZ.</span></p><h2><span>World groups</span></h2><p><span>Subordinate WRLD coordinates are relative to a world group.</span></p><p><span>The Master WRLD contains the table that connects subordinate WRLD files to those groups.</span></p><p><span>Earlier format notes describe group entries with fields such as:</span></p><pre><code><span>4b  pointer/offset to subordinate WRLD starts
4b  group X offset</span></code></pre><h2><span>Subordinate WRLD references</span></h2><p><span>Subordinate world references:</span></p><p><span>These include:</span></p><pre><code><span>Slave WRLD
Triggered WRLD
AREA WRLD, VCS</span></code></pre><h3><span>Slave WRLD</span></h3><p><span>Slave WRLDs contain section-local resources and placement data.</span></p><pre><code><span>models
textures
resource table
placement tables
local transforms
linked Triggered WRLD table
relocation table</span></code></pre><p><span>These WRLD resources can be stored inside the associated IMG rather than as loose files.</span></p><h3><span>Triggered WRLD</span></h3><p><span>Triggered WRLDs contain alternate or conditional world data.</span></p><pre><code><span>destroyed building state
mission-specific object state
open/closed structure state
temporary replacement geometry</span></code></pre><h3><span>AREA WRLD</span></h3><p><span>VCS also uses AREA WRLD resources.</span></p><h2><span>Timeobject table</span></h2><p><span>The timeobject table is referenced from:</span></p><pre><code><span>0x320  count
0x324  table pointer</span></code></pre><p><span>Row size:</span></p><pre><code><span>4 bytes</span></code></pre><p><span>Row:</span></p><pre><code><span>0x00  2b  trigger/state value
0x02  2b  IPL/object ID</span></code></pre><p><span>The row links an object ID to a time/state value.</span></p><h2><span>2dfx table</span></h2><p><span>The 2dfx table is referenced from:</span></p><pre><code><span>0x328  count
0x32C  table pointer</span></code></pre><p><span>Row size:</span></p><pre><code><span>48 bytes</span></code></pre><p><span>2dfx records store world effects.</span></p><p><span>Examples include:</span></p><pre><code><span>lights
coronas
glows
particles
map effects</span></code></pre><p><span>The complete 48-byte row layout is not documented here.</span></p><h2><span>Interior table</span></h2><p><span>The interior table is referenced from:</span></p><pre><code><span>0x330  count
0x334  table pointer</span></code></pre><p><span>Row size:</span></p><pre><code><span>6 bytes</span></code></pre><p><span>Row:</span></p><pre><code><span>0x00  1b  position in WRLD group
0x01  1b  WRLD group number
0x02  2b  undocumented
0x04  2b  interior Slave WRLD number</span></code></pre><p><span>The table links subordinate WRLD files to interior data.</span></p><h2><span>Radar texture table</span></h2><p><span>LCS Master WRLD contains radar texture references.</span></p><p><span>The table fields are:</span></p><pre><code><span>0x338  radar texture count
0x33C  radar texture-start table pointer</span></code></pre><h2><span>Model resources</span></h2><p><span>LVZ/WRLD data stores world-model structures.</span></p><p><span>A world model can contain:</span></p><pre><code><span>clump/frame/atomic-style structures
material rows
texture references
geometry header
tri-strip data
bounding data
scale values
translation values
render method data</span></code></pre><p><span>World models can be stored in subordinate WRLD data in the associated IMG and do not all have to be physically stored in the Master LVZ.</span></p><h2><span>Material data</span></h2><p><span>WRLD/LVZ material rows are compact.</span></p><p><span>A world material row contains:</span></p><pre><code><span>texture ID
strip size or strip vertex count
UV multipliers
flags
optional bounding box</span></code></pre><p><span>The exact row layout depends on:</span></p><pre><code><span>game
platform</span></code></pre><p><span>Texture IDs are resource IDs. They should not be treated as proof that a matching texture is stored directly inside the current LVZ.</span></p><p><span>This is important for LCS, where material IDs can be present even when the matching texture resource is not found directly in the Master LVZ.</span></p><h2><span>Geometry data</span></h2><p><span>WRLD/LVZ geometry is organized as triangle strips.</span></p><p><span>One documented compact world vertex row is:</span></p><pre><code><span>size: 10 bytes

0x00  2b  UV
0x02  2b  prelight/color
0x04  2b  X
0x06  2b  Y
0x08  2b  Z</span></code></pre><p><span>Coordinates are signed 16-bit values.</span></p><p><span>Coordinate decoding:</span></p><pre><code><span>coord = signed_short / 32768.0 * scale</span></code></pre><p><span>Where a translation term exists in the parent geometry/model data:</span></p><pre><code><span>coord = signed_short / 32768.0 * scale + translate</span></code></pre><h3><span>Triangle strips</span></h3><p><span>Triangle-strip reconstruction alternates winding:</span></p><pre><code><span>triangle 0: v0, v1, v2
triangle 1: v2, v1, v3
triangle 2: v2, v3, v4
...</span></code></pre><p><span>Degenerate triangles are discarded when converting strips to triangle lists.</span></p><h2><span>Texture resources</span></h2><p><span>World materials use texture IDs.</span></p><p><span>Texture lookup follows the world resource tables:</span></p><pre><code><span>material texture ID
    -&gt; WRLD/LVZ resource table
    -&gt; texture resource</span></code></pre><p><span>Texture resources used by a world section can be stored in the associated IMG and do not have to be directly inside the Master LVZ.</span></p><p><span>The texture payload may use Stories texture data such as:</span></p><pre><code><span>.chk
.xtx</span></code></pre><p><span>The exact source must be determined from the resource data rather than guessed from the material ID alone.</span></p><p><span>In LCS, a material texture ID can exist without a matching texture payload being present directly in the Master LVZ. The matching resource must therefore be looked up through the world resources and associated IMG data.</span></p><p><span>Radar CHK files use the same Leeds relocation model as WRLD.</span></p><h2><span>Placement data</span></h2><p><span>Placement data is stored in subordinate WRLDs.</span></p><p><span>One documented placement/scaling record is 80 bytes:</span></p><pre><code><span>0x00  2b   IPL/object ID
0x02  2b   resource ID
0x04  8b   local bounding sphere
0x0C  4b   alignment / undocumented
0x10  64b  matrix4x4</span></code></pre><p><span>Object ID:</span></p><pre><code><span>object_id = raw_id &amp; 0x7FFF</span></code></pre><p><span>The high bit carries an additional flag.</span></p><p><span>The bounding sphere uses four half floats:</span></p><pre><code><span>X
Y
Z
radius</span></code></pre><p><span>The matrix contains:</span></p><pre><code><span>orientation
rotation
scale
position</span></code></pre><p><span>A resource can be used by more than one placement. The placement table describes instances of resources rather than requiring a separate copy of the model for every position.</span></p><h2><span>Local and global coordinates</span></h2><p><span>Subordinate WRLD transforms are group-local.</span></p><p><span>Final transform:</span></p><pre><code><span>world_matrix = master_group_matrix * local_matrix</span></code></pre><p><span>For translation-only groups:</span></p><pre><code><span>world_position = group_offset + local_position</span></code></pre><p><span>Rotation and scale require full matrix multiplication.</span></p><h2><span>Platform-specific material rows</span></h2><h3><span>LCS PS2</span></h3><p><span>Row size:</span></p><pre><code><span>22 bytes</span></code></pre><p><span>Layout:</span></p><pre><code><span>0x00  2b  texture ID
0x02  2b  strip size/count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  12b bounding box, s16[6]</span></code></pre><p><span>Strip decode:</span></p><pre><code><span>strip_size = raw_value &amp; 0x7FFF
backface_culling = (raw_value &amp; 0x8000) != 0</span></code></pre><h3><span>VCS PS2</span></h3><p><span>Row size:</span></p><pre><code><span>24 bytes</span></code></pre><p><span>Layout:</span></p><pre><code><span>0x00  4b  packed strip value
0x04  2b  texture ID
0x06  2b  U multiplier, f16
0x08  2b  V multiplier, f16
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]</span></code></pre><p><span>Strip decode:</span></p><pre><code><span>vertex_count = raw_value // 2
backface_culling = (raw_value &amp; 1) != 0</span></code></pre><h3><span>LCS PSP</span></h3><p><span>Row size:</span></p><pre><code><span>10 or 24 bytes</span></code></pre><p><span>Compact row:</span></p><pre><code><span>0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented</span></code></pre><p><span>Expanded row:</span></p><pre><code><span>0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]</span></code></pre><h3><span>VCS PSP</span></h3><p><span>Row size:</span></p><pre><code><span>24 bytes</span></code></pre><p><span>Layout:</span></p><pre><code><span>0x00  2b  texture ID
0x02  2b  vertex count + culling bit
0x04  2b  U multiplier, f16
0x06  2b  V multiplier, f16
0x08  2b  flags / undocumented
0x0A  2b  flags / undocumented
0x0C  12b bounding box, s16[6]</span></code></pre><h2><span>UV decoding</span></h2><p><span>World UV data is packed more tightly than loose MDL UV data.</span></p><p><span>Stories world geometry uses:</span></p><pre><code><span>UV / 255.0</span></code></pre><p><span>before applying the material multiplier.</span></p><p><span>Loose MDL commonly uses:</span></p><pre><code><span>UV / 128.0</span></code></pre><p><span>Final world UV:</span></p><pre><code><span>U = decoded_U * material_U_multiplier
V = decoded_V * material_V_multiplier</span></code></pre><h2><span>Prelight</span></h2><p><span>Stories world prelight uses compact 16-bit color data.</span></p><p><span>The common Stories PS2 form is RGBA 5551:</span></p><pre><code><span>R 5 bits
G 5 bits
B 5 bits
A 1 bit</span></code></pre><h2><span>LVZ and WRLD</span></h2><p><span>LVZ/WRLD roles:</span></p><pre><code><span>LVZ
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
    linked Triggered WRLDs</span></code></pre><p><span>The subordinate WRLD resources can be stored in the area's IMG rather than existing as separate loose files.</span></p><h2><span>LVZ and DTZ</span></h2><h3><span>LVZ</span></h3><pre><code><span>world streaming
world groups
models
textures
materials
geometry
placements
interiors
timeobjects
2dfx
subordinate WRLD references</span></code></pre><h3><span>DTZ</span></h3><pre><code><span>game data
IDE-style model metadata
handling data
weapon data
ped data
carcols data
timecyc data
water data
resource mapping
embedded runtime data</span></code></pre><p><span>LVZ and DTZ have different roles. DTZ information can help identify or describe resources, but the LVZ/WRLD and IMG data must be usable on their own when reading the streamed world.</span></p><h2><span>LVZ and IMG/DIR</span></h2><p><span>IMG stores resource sectors.</span></p><p><span>DIR stores names and sector locations where a DIR is present.</span></p><p><span>LVZ stores Master WRLD data.</span></p><p><span>Subordinate WRLDs and other resources referenced by the Master WRLD can be stored in the IMG.</span></p><pre><code><span>IMG   raw archived resources
DIR   filename + start sector + sector count
DTZ   game metadata/resource mapping
LVZ   Master WRLD
WRLD  subordinate world section</span></code></pre><p><span>The LVZ and IMG therefore need to be considered together when reconstructing a complete area. The absence of a model or texture payload directly inside the LVZ does not by itself mean that the resource is missing.</span></p><h2><span>Related formats</span></h2><pre><code><span>.anim   animation data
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
.xtx    texture data</span></code></pre><h2><span>Undocumented fields</span></h2><p><span>The following fields remain unidentified or incomplete:</span></p><pre><code><span>complete Master WRLD header between 0x24 and 0x31F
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
complete PS2 world render packet variants</span></code></pre></body></html><!--EndFragment-->
</body>
</html># LVZ

`*.lvz` is the **Master WRLD** format used by Rockstar Leeds in **Grand Theft Auto: Liberty City Stories** and **Grand Theft Auto: Vice City Stories**.

An LVZ is the top-level world resource for a streamed map area. It contains shared world resources, world-group data, subordinate WRLD references, placement-related tables, interior data, timeobject data, 2dfx data, resource lookup tables, and pointer relocation information.

LVZ files are used together with the area's IMG data. Some resources referenced by the LVZ or subordinate WRLD data are stored in the IMG rather than directly inside the LVZ.

File roles:

```text
.lvz   Master WRLD
.wrld  subordinate WRLD
.img   streamed resources
```

## Contents

1. [[Game and platform coverage](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#game-and-platform-coverage)](#game-and-platform-coverage)
2. [[Binary conventions](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#binary-conventions)](#binary-conventions)
3. [[World hierarchy](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#world-hierarchy)](#world-hierarchy)
4. [[High-level binary layout](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#high-level-binary-layout)](#high-level-binary-layout)
5. [[Global container header](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#global-container-header)](#global-container-header)
6. [[Pointer relocation](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#pointer-relocation)](#pointer-relocation)
7. [[Master WRLD header](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#master-wrld-header)](#master-wrld-header)
8. [[Resource identification table](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#resource-identification-table)](#resource-identification-table)
9. [[World groups](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#world-groups)](#world-groups)
10. [[Subordinate WRLD references](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#subordinate-wrld-references)](#subordinate-wrld-references)
11. [[Timeobject table](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#timeobject-table)](#timeobject-table)
12. [[2dfx table](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#2dfx-table)](#2dfx-table)
13. [[Interior table](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#interior-table)](#interior-table)
14. [[Radar texture table](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#radar-texture-table)](#radar-texture-table)
15. [[Model resources](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#model-resources)](#model-resources)
16. [[Material data](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#material-data)](#material-data)
17. [[Geometry data](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#geometry-data)](#geometry-data)
18. [[Texture resources](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#texture-resources)](#texture-resources)
19. [[Placement data](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#placement-data)](#placement-data)
20. [[Local and global coordinates](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#local-and-global-coordinates)](#local-and-global-coordinates)
21. [[Platform-specific material rows](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#platform-specific-material-rows)](#platform-specific-material-rows)
22. [[UV decoding](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#uv-decoding)](#uv-decoding)
23. [[Prelight](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#prelight)](#prelight)
24. [[LVZ and WRLD](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-wrld)](#lvz-and-wrld)
25. [[LVZ and DTZ](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-dtz)](#lvz-and-dtz)
26. [[LVZ and IMG/DIR](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#lvz-and-imgdir)](#lvz-and-imgdir)
27. [[Related formats](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#related-formats)](#related-formats)
28. [[Undocumented fields](https://chatgpt.com/c/6ac1da5a-3d64-83ea-a61d-6cd69b7063d7#undocumented-fields)](#undocumented-fields)

## Game and platform coverage

LVZ is used by GTA Stories on PSP and PS2.

| Game | Platform | Master world format | Main differences |
|---|---|---|---|
| Liberty City Stories | PSP | LVZ | PSP material rows and compact PSP geometry |
| Liberty City Stories | PS2 | LVZ | PS2 material rows and PS2 world geometry |
| Vice City Stories | PSP | LVZ | VCS PSP material rows and VCS world tables |
| Vice City Stories | PS2 | LVZ | VCS PS2 material rows and VCS world tables |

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

World hierarchy:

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

Subordinate WRLD data can be stored in the associated IMG rather than as separate loose `.wrld` files.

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

Not every resource used by the complete streamed area has to be stored directly inside the Master LVZ. Resources can also be referenced through subordinate WRLD data stored in the IMG.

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

The resource identification table maps resource IDs to LVZ data.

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

A resource ID can also refer to data reached through the subordinate WRLD/IMG data. It should not be assumed that every referenced model or texture is stored directly in the Master LVZ.

## World groups

Subordinate WRLD coordinates are relative to a world group.

The Master WRLD contains the table that connects subordinate WRLD files to those groups.

Earlier format notes describe group entries with fields such as:

```text
4b  pointer/offset to subordinate WRLD starts
4b  group X offset
```

## Subordinate WRLD references

Subordinate world references:

These include:

```text
Slave WRLD
Triggered WRLD
AREA WRLD, VCS
```

### Slave WRLD

Slave WRLDs contain section-local resources and placement data.

```text
models
textures
resource table
placement tables
local transforms
linked Triggered WRLD table
relocation table
```

These WRLD resources can be stored inside the associated IMG rather than as loose files.

### Triggered WRLD

Triggered WRLDs contain alternate or conditional world data.

```text
destroyed building state
mission-specific object state
open/closed structure state
temporary replacement geometry
```

### AREA WRLD

VCS also uses AREA WRLD resources.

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

The row links an object ID to a time/state value.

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

2dfx records store world effects.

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

The table links subordinate WRLD files to interior data.

## Radar texture table

LCS Master WRLD contains radar texture references.

The table fields are:

```text
0x338  radar texture count
0x33C  radar texture-start table pointer
```

## Model resources

LVZ/WRLD data stores world-model structures.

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

World models can be stored in subordinate WRLD data in the associated IMG and do not all have to be physically stored in the Master LVZ.

## Material data

WRLD/LVZ material rows are compact.

A world material row contains:

```text
texture ID
strip size or strip vertex count
UV multipliers
flags
optional bounding box
```

The exact row layout depends on:

```text
game
platform
```

Texture IDs are resource IDs. They should not be treated as proof that a matching texture is stored directly inside the current LVZ.

This is important for LCS, where material IDs can be present even when the matching texture resource is not found directly in the Master LVZ.

## Geometry data

WRLD/LVZ geometry is organized as triangle strips.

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

World materials use texture IDs.

Texture lookup follows the world resource tables:

```text
material texture ID
    -> WRLD/LVZ resource table
    -> texture resource
```

Texture resources used by a world section can be stored in the associated IMG and do not have to be directly inside the Master LVZ.

The texture payload may use Stories texture data such as:

```text
.chk
.xtx
```

The exact source must be determined from the resource data rather than guessed from the material ID alone.

In LCS, a material texture ID can exist without a matching texture payload being present directly in the Master LVZ. The matching resource must therefore be looked up through the world resources and associated IMG data.

Radar CHK files use the same Leeds relocation model as WRLD.

## Placement data

Placement data is stored in subordinate WRLDs.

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

A resource can be used by more than one placement. The placement table describes instances of resources rather than requiring a separate copy of the model for every position.

## Local and global coordinates

Subordinate WRLD transforms are group-local.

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

LVZ/WRLD roles:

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

The subordinate WRLD resources can be stored in the area's IMG rather than existing as separate loose files.

## LVZ and DTZ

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

LVZ and DTZ have different roles. DTZ information can help identify or describe resources, but the LVZ/WRLD and IMG data must be usable on their own when reading the streamed world.

## LVZ and IMG/DIR

IMG stores resource sectors.

DIR stores names and sector locations where a DIR is present.

LVZ stores Master WRLD data.

Subordinate WRLDs and other resources referenced by the Master WRLD can be stored in the IMG.

```text
IMG   raw archived resources
DIR   filename + start sector + sector count
DTZ   game metadata/resource mapping
LVZ   Master WRLD
WRLD  subordinate world section
```

The LVZ and IMG therefore need to be considered together when reconstructing a complete area. The absence of a model or texture payload directly inside the LVZ does not by itself mean that the resource is missing.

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