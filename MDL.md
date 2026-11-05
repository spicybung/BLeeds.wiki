<html>
<body>
<!--StartFragment--><h1>MDL</h1><p><strong>MDL</strong> is a Rockstar Leeds-family model format used in <strong>Grand Theft Auto: Liberty City Stories (LCS)</strong>, <strong>Grand Theft Auto: Vice City Stories (VCS)</strong>, and related model systems found in <strong>Grand Theft Auto: Chinatown Wars (CTW)</strong> and <strong>Manhunt 2 (MH2)</strong>. The name covers <strong>several related but binary-incompatible layouts</strong> rather than one universal file specification.</p><p>The best-documented Stories variants are relocatable, compacted runtime objects. They contain pointers and linked structures for frames, atomics, clumps, textures, geometry and—in skinned models—bone data. Unlike a conventional model file containing only a list of meshes, a Stories MDL is close to the scene objects used by the Leeds renderer.</p><p><strong>Do not identify a model solely by its <code dir="ltr">.mdl</code> extension.</strong> LCS/VCS on PS2 and PSP, MH2 on PC, and MH2's console <code dir="ltr">.dff</code> files need different readers. WRLD/LVZ geometry is documented here because it shares Leeds concepts and some decoding rules; <strong>a WRLD record is not a standard MDL material or geometry record</strong>.</p><p>The name is unrelated to Quake, GoldSrc, Source, or other formats also called MDL. The Leeds scene graph is RenderWare-derived, but its platform geometry and relocated binary records differ from an ordinary RenderWare DFF. This page uses the familiar names <em>clump</em>, <em>frame</em>, and <em>atomic</em> alongside their related <code dir="ltr">Rsl</code> terminology.</p><blockquote><p><strong>Research note:</strong> Exact layouts are specified below where they are available. Unknown fields, uncertain pointer bases, console variations, and suspected semantics are explicitly distinguished from documented observations. No unknown byte should be rewritten merely because an importer does not use it.</p></blockquote><h2>Contents</h2><ol start="1"><li><a href="#scope-terminology-and-research-status"><span><span>Scope, terminology and research status</span></span></a></li><li><a href="#platform-and-game-coverage"><span><span>Platform and game coverage</span></span></a></li><li><a href="#binary-layout-conventions"><span><span>Binary layout conventions</span></span></a></li><li><a href="#identification-and-structure-size-reference"><span><span>Identification and structure-size reference</span></span></a></li><li><a href="#binary-breakdown"><span><span>Binary breakdown</span></span></a></li><li><a href="#per-game-notes"><span><span>Per-game notes</span></span></a></li><li><a href="#general-information"><span><span>General information</span></span></a></li><li><a href="#high-level-structure"><span><span>High-level structure</span></span></a></li><li><a href="#object-relationships-and-linked-lists"><span><span>Object relationships and linked lists</span></span></a></li><li><a href="#dump-container-header"><span><span>Dump-container header</span></span></a></li><li><a href="#pointer-relocation-and-method-tables"><span><span>Pointer relocation and method tables</span></span></a></li><li><a href="#relocation-reading-validating-rebuilding"><span><span>Relocation: reading, validating, rebuilding</span></span></a></li><li><a href="#model-class-headers"><span><span>Model-class headers</span></span></a></li><li><a href="#clump-structure"><span><span>Clump structure</span></span></a></li><li><a href="#frame-structure"><span><span>Frame structure</span></span></a></li><li><a href="#atomic-structure"><span><span>Atomic structure</span></span></a></li><li><a href="#texture-list-structure"><span><span>Texture list structure</span></span></a></li><li><a href="#geometry-header"><span><span>Geometry header</span></span></a></li><li><a href="#material-list"><span><span>Material list</span></span></a></li><li><a href="#geometry-layout"><span><span>Geometry layout</span></span></a></li><li><a href="#triangle-strips-winding-and-degenerates"><span><span>Triangle strips, winding and degenerates</span></span></a></li><li><a href="#skinning-and-animation-related-data"><span><span>Skinning and animation-related data</span></span></a></li><li><a href="#coordinate-and-matrix-notes"><span><span>Coordinate and matrix notes</span></span></a></li><li><a href="#manhunt-2-mdl-version"><span><span>Manhunt 2 MDL version</span></span></a></li><li><a href="#recommended-importer-workflow"><span><span>Recommended importer workflow</span></span></a></li><li><a href="#rebuilding-and-exporting-mdl"><span><span>Rebuilding and exporting MDL</span></span></a></li><li><a href="#validation-and-troubleshooting"><span><span>Validation and troubleshooting</span></span></a></li><li><a href="#header-inspection-example-python"><span><span>Header-inspection example (Python)</span></span></a></li><li><a href="#related-leeds-formats"><span><span>Related Leeds formats</span></span></a></li><li><a href="#undocumented-fields"><span><span>Undocumented fields</span></span></a></li><li><a href="#sources-research-history-and-further-reading"><span><span>Sources, research history and further reading</span></span></a></li></ol><h2>Scope, terminology and research status</h2><p>This page is a <strong>binary-format reference</strong> intended for hex inspection, extraction, import/export tools, and verification against original game assets. It covers the known Stories <code dir="ltr">ldm</code> dump container and object structures, selected compact world geometry, and the PC Manhunt 2 indexed model records. It does <strong>not</strong> claim a complete specification for CTW, MH2 Wii, every PSP model class, or every renderer method.</p><h3>Status labels</h3><div><div><div>
Label | Meaning
-- | --
Documented | Field location or representation appears in the supplied research and/or existing importer code.
Cross-checked | Supported by original importer code or another published technical reference, where cited. Binary-sample validation may still be pending.
Inferred | Follows from related fields, byte arithmetic, or generic data-structure behavior; still requires a model sample to verify.
Unknown | Preserve the original value or bytes when modifying a file.

</div></div></div><h3>How to contribute a verified field</h3><p>For a new structure or a correction, provide <strong>game, platform, model class, byte offset, field width, endian, a raw hex sample, the decoded value, and a repeatable validation test</strong>. For an inferred field, explain the alternative interpretations and why the proposed one fits the sample. A patch that works on one ped or one vehicle is useful evidence, but should not be promoted to a universal format rule until tested more broadly.</p><h2>Sources, research history and further reading</h2><p>This article consolidates the previous BLeeds MDL wiki notes and extends them with cross-checks and explicit cautions about incomplete or internally inconsistent layouts. Specific technical references:</p><ul><li><a href="https://github.com/spicybung/BLeeds/wiki/MDL"><span><span>BLeeds MDL wiki</span></span></a> — original Leeds MDL documentation; this revision preserves its primary offsets and scope while reorganising and correcting selected sections.</li><li><a href="https://github.com/spicybung/MDL_importer"><span><span>AK-73 / Alex's PS2 Stories MDL importer (source)</span></span></a> — early LCS/VCS PS2 importer; includes section markers, frame traversal, strip parsing, bone-ID arrays and the historical packed-weight decoder.</li><li><a href="https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html"><span><span>AK-73's original importer release</span></span></a> — historical description of supported PS2 importing and its limitations.</li><li><a href="https://www.grandtheftwiki.com/Leeds_Engine"><span><span>Grand Theft Wiki — Leeds Engine</span></span></a> — RenderWare-to-Rsl object relationships and the Stories relocated-file design.</li><li><a href="https://sor3nt.github.io/MH2_MDL_Format_Documentation.html"><span><span>Manhunt 2 MDL Format — technical specification</span></span></a> — MH2 PC entry index, bone records, material/geometry headers and known vertex-format IDs. <strong>Note:</strong> its nominal vertex-size table and some field-offset tables disagree; this page does not hide that discrepancy.</li><li><a href="https://manhuntgame.fandom.com/wiki/MDL"><span><span>Manhunt Wiki — MDL</span></span></a> — PC MH2 model-file locations, examples and tool references.</li><li><a href="https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html"><span><span>MDL Viewer 0.2.3 (PSP Stories)</span></span></a> — additional evidence of practical PSP VCS simple-object viewing and stated limitations for other model classes.</li></ul><p><strong>Research credit:</strong> J-Fox (early PSP work), AK-73/Alex (PS2 importer and format research), and the GTA Stories, Manhunt and broader modding communities who have preserved format information and tools. Attribution to research does not imply endorsement of unverified byte interpretations.</p><!--EndFragment-->
</body>
</html>MDL
MDL is a Rockstar Leeds-family model format used in Grand Theft Auto: Liberty City Stories (LCS), Grand Theft Auto: Vice City Stories (VCS), and related model systems found in Grand Theft Auto: Chinatown Wars (CTW) and Manhunt 2 (MH2). The name covers several related but binary-incompatible layouts rather than one universal file specification.

The best-documented Stories variants are relocatable, compacted runtime objects. They contain pointers and linked structures for frames, atomics, clumps, textures, geometry and—in skinned models—bone data. Unlike a conventional model file containing only a list of meshes, a Stories MDL is close to the scene objects used by the Leeds renderer.

Do not identify a model solely by its .mdl extension. LCS/VCS on PS2 and PSP, MH2 on PC, and MH2's console .dff files need different readers. WRLD/LVZ geometry is documented here because it shares Leeds concepts and some decoding rules; a WRLD record is not a standard MDL material or geometry record.

The name is unrelated to Quake, GoldSrc, Source, or other formats also called MDL. The Leeds scene graph is RenderWare-derived, but its platform geometry and relocated binary records differ from an ordinary RenderWare DFF. This page uses the familiar names clump, frame, and atomic alongside their related Rsl terminology.
Research note: Exact layouts are specified below where they are available. Unknown fields, uncertain pointer bases, console variations, and suspected semantics are explicitly distinguished from documented observations. No unknown byte should be rewritten merely because an importer does not use it.

Contents
1. [Scope, terminology and research status](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#scope-terminology-and-research-status)
2. [Platform and game coverage](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#platform-and-game-coverage)
3. [Binary layout conventions](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#binary-layout-conventions)
4. [Identification and structure-size reference](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#identification-and-structure-size-reference)
5. [Binary breakdown](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#binary-breakdown)
6. [Per-game notes](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#per-game-notes)
7. [General information](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#general-information)
8. [High-level structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#high-level-structure)
9. [Object relationships and linked lists](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#object-relationships-and-linked-lists)
10. [Dump-container header](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#dump-container-header)
11. [Pointer relocation and method tables](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#pointer-relocation-and-method-tables)
12. [Relocation: reading, validating, rebuilding](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#relocation-reading-validating-rebuilding)
13. [Model-class headers](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#model-class-headers)
14. [Clump structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#clump-structure)
15. [Frame structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#frame-structure)
16. [Atomic structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#atomic-structure)
17. [Texture list structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#texture-list-structure)
18. [Geometry header](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#geometry-header)
19. [Material list](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#material-list)
20. [Geometry layout](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#geometry-layout)
21. [Triangle strips, winding and degenerates](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#triangle-strips-winding-and-degenerates)
22. [Skinning and animation-related data](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#skinning-and-animation-related-data)
23. [Coordinate and matrix notes](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#coordinate-and-matrix-notes)
24. [Manhunt 2 MDL version](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#manhunt-2-mdl-version)
25. [Recommended importer workflow](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#recommended-importer-workflow)
26. [Rebuilding and exporting MDL](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#rebuilding-and-exporting-mdl)
27. [Validation and troubleshooting](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#validation-and-troubleshooting)
28. [Header-inspection example (Python)](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#header-inspection-example-python)
29. [Related Leeds formats](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#related-leeds-formats)
30. [Undocumented fields](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#undocumented-fields)
31. [Sources, research history and further reading](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#sources-research-history-and-further-reading)
Scope, terminology and research status
This page is a binary-format reference intended for hex inspection, extraction, import/export tools, and verification against original game assets. It covers the known Stories ldm dump container and object structures, selected compact world geometry, and the PC Manhunt 2 indexed model records. It does not claim a complete specification for CTW, MH2 Wii, every PSP model class, or every renderer method.
Status labels
Label	Meaning
Documented	Field location or representation appears in the supplied research and/or existing importer code.
Cross-checked	Supported by original importer code or another published technical reference, where cited. Binary-sample validation may still be pending.
Inferred	Follows from related fields, byte arithmetic, or generic data-structure behavior; still requires a model sample to verify.
Unknown	Preserve the original value or bytes when modifying a file.


All offsets in a structure table refer to the beginning of that structure unless a different origin is stated. A field called a pointer may be a file-local address before relocation and a runtime address afterward. A field called a jump or offset may have a different origin. Do not silently substitute one for the other.
Rsl and RenderWare names
The Stories engine uses Rsl-prefixed data types analogous to parts of RenderWare. The mapping below is useful when comparing reverse-engineering notes and code; it does not imply binary compatibility.
Familiar term	Leeds / Rsl term	Purpose
RwFrame	RslNode	Transform and hierarchy node
RpAtomic	RslElement	Renderable geometry attachment
RpClump	RslElementGroup	Group of frames and atomics
RwTexDictionary	RslTexList	Texture lookup/list
RpHAnim	RslTAnim	Animated hierarchy/tree


A full explanation of this relationship is available in [Grand Theft Wiki's Leeds Engine article](https://www.grandtheftwiki.com/Leeds_Engine).
File-family boundaries
Three separate layers are repeatedly called “MDL data” in tooling:
1. The outer file/container (dump header, relocations, method-table metadata, entry indices).
2. The engine objects (model class, clump, frames, atomics, texture list, geometry objects and material objects).
3. The geometry payload (tri-strip descriptors, PS2 VIF-like blocks, PSP arrays, or MH2 PC vertex/index buffers).
Distinguish these layers before applying any offset from the tables below. For example, a 0x20-byte tri-strip material descriptor and a separate engine material object are not interchangeable.
Platform and game coverage
The Leeds model family is not one single byte-for-byte format. The same object concepts recur across games, but the surrounding container, frame layout, material rows, geometry payloads, texture references, and animation/skinning data vary by game and platform.
Game	Platform	Model/container forms covered here	Main differences
Grand Theft Auto: Liberty City Stories	PSP	MDL, WRLD/LVZ-related model data	PSP geometry arrays, compact material rows, PSP-specific frame layout
Grand Theft Auto: Liberty City Stories	PS2	MDL, WRLD/LVZ-related model data	PS2 VIF-like tri-strip blocks, LCS-specific frame field positions, 22-byte WRLD material rows
Grand Theft Auto: Liberty City Stories	Android/iOS	Runtime-converted Leeds geometry	Mobile releases retain Leeds-derived data but convert console-oriented geometry for the mobile renderer at runtime; do not treat mobile assets as raw PSP/PS2 MDL files
Grand Theft Auto: Vice City Stories	PSP	MDL, WRLD/LVZ-related model data	PSP geometry arrays, VCS frame layout, 24-byte WRLD rows
Grand Theft Auto: Vice City Stories	PS2	MDL, WRLD/LVZ-related model data	PS2 VIF-like tri-strip blocks, VCS vehicle header and frame layout, 24-byte WRLD material rows
Grand Theft Auto: Chinatown Wars	PSP	Leeds-derived MDL/WBL model data	Uses Leeds-derived object and world formats; platform-specific structures must be parsed separately from Stories
Grand Theft Auto: Chinatown Wars	Nintendo DS	Leeds-derived model/world data	DS data is not layout-compatible with PSP Stories MDL; WBL/world and model data use DS-specific storage
Manhunt 2	PS2	Leeds-derived model data stored with .DFF extension	Leeds object model with PS2-specific geometry; not a normal RenderWare DFF
Manhunt 2	PSP	Leeds-derived model data stored with .DFF extension	Leeds object model with PSP-specific geometry; not a normal RenderWare DFF
Manhunt 2	PC	MDL-style Leeds model data	Explicit indexed geometry, per-vertex packed attributes, PC-specific header and material records
Manhunt 2	Wii	Leeds-derived model data	Wii-specific geometry and platform packing; do not reuse PC/PS2/PSP vertex readers


The extension alone is not enough to identify the binary layout. Game and platform must be known before parsing geometry.
Binary layout conventions
Unless a section states otherwise, offsets are relative to the start of the structure being described.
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
Stories and the documented Manhunt 2 PC structures use little-endian multi-byte values. Stories MDL files are relocatable dumps: pointer-bearing fields are listed in the relocation table and fixed by the loader after the dump is placed in memory.

An offset written as 0x14 is hexadecimal; a size such as 20 bytes is decimal unless prefixed with 0x. On disk, the 32-bit value 0x6C018000 is represented by the four bytes 00 80 01 6C in little-endian order. The raw bytes 6C 01 80 00 are not the same word.
Term	Meaning in this page
File offset	Absolute byte position from the beginning of the extracted file.
Relative offset	Byte displacement from an explicitly stated structure, table or payload base.
Pointer site	Location of a 32-bit pointer field, which can be listed in a relocation table.
Pointer target	Location that a resolved pointer references.
List link	Address of a next/previous link embedded within an object; may not point to the object's first byte.
Vertex index	Entry in a vertex array; not a byte offset or a bone ID.
Bone ID / skin index	Distinct possible identifiers: the frame's animation ID need not equal its position in a palette.


Identification and structure-size reference
Known structure sizes
The following sizes apply to the specific variants identified in the right column. They are not universal for the whole Leeds family.
Structure	Size	Notes
Stories MDL dump header	0x20 (32 bytes)	File-level header
Stories clump	0x10 (16 bytes)	Including linked-list head
Stories atomic	0x34 (52 bytes)	Two embedded doubly-linked-list nodes
LCS PS2 frame	0xAC (172 bytes)	Last documented field at 0xA8
LCS PSP / VCS PSP / VCS PS2 frame	0xB0 (176 bytes)	Last documented field at 0xAC
Stories texture-list header	0x20 (32 bytes)	Includes inverse-matrix pointer
Stories geometry payload header	0x40 (64 bytes)	Scale, translation, bounds, counts
Standard Stories MDL strip-material descriptor	0x20 (32 bytes)	Last two-byte field starts at 0x1E
LCS PS2 WRLD material row	22 bytes	Compact world descriptor
VCS PS2 / VCS PSP WRLD material row	24 bytes	Compact world descriptor
LCS PSP WRLD material row	10 or 24 bytes	Depends on material-list header
MH2 PC per-object geometry header	0xB4 (180 bytes)	Not the same as a Stories header
MH2 PC material range descriptor	0x2C (44 bytes)	Index ranges and bounding box


Corrected size: Older copies of this wiki describe the normal Stories MDL strip-material descriptor as 28 bytes, but their own field table ends at 0x1F; it is 32 bytes, not 28. Using 28 would desynchronise every descriptor following the first.
Legacy Stories section identifiers
Values used by the preserved [AK-73 MDL importer source](https://github.com/spicybung/MDL_importer) when recognising sections:
Object	LCS	VCS
Clump	0x00000002	0x0000AA02
Atomic (observed variants)	0x01050001, 0x01000001	0x0004AA01


These are recognition values, not a complete registry of possible section codes. Do not hard-fail on a previously unseen value without checking the game, version, and surrounding pointers.
Selecting a reader
1. Record game and platform from the archive/source the file came from; do not infer platform only from extension.
2. Check the raw signature and outer container. The Stories format described below reports ldm; MH2 PC has its own outer file header, documented separately.
3. Find the model class (simple, vehicle, ped, cutscene) from the surrounding resource metadata where available.
4. Select the matching frame layout and geometry decoder.
5. Only then follow materials, strips, bones, and texture references.
A plausible section ID or valid pointer by itself is not enough to establish the file variant.
Binary breakdown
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
Platform-specific geometry summary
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
Per-game notes
Liberty City Stories
LCS PSP and PS2 share the same high-level Leeds object model but use different geometry layouts. Do not pass PSP geometry through the PS2 block parser.

The LCS PS2 frame layout places the bone ID at 0x9C, bone-parameter pointer at 0xA0, frame-name pointer at 0xA4, and vehicle information-node ID at 0xA8.

The LCS PSP layout uses the later frame arrangement shared with VCS: 0x9C alignment/reserved, bone ID at 0xA0, bone-parameter pointer at 0xA4, frame-name pointer at 0xA8, and vehicle information-node ID at 0xAC.

LCS PS2 WRLD material rows are 22 bytes. LCS PSP WRLD rows are 10 or 24 bytes depending on the WRLD material-list header.
Vice City Stories
VCS PSP and PS2 use the later frame arrangement described above. VCS vehicle headers also differ from LCS: the primary recolor-material pointer array has 30 entries instead of 25.

VCS PS2 WRLD material rows are 24 bytes. The first 32-bit value contains strip size/count information and its low bit carries the current strip's backface-culling state.

VCS PSP WRLD rows are 24 bytes.
Chinatown Wars
Chinatown Wars uses Leeds-derived model and world data, including MDL/WBL-related structures, but it must not be parsed as LCS or VCS solely because names and high-level object concepts overlap.

The PSP version and Nintendo DS version require separate platform handlers. Their world/model geometry storage is platform-specific. Shared names such as frames, materials, model records, or world blocks do not imply matching field offsets or vertex payloads.

Where a Chinatown Wars field is not documented here, the parser should preserve the raw bytes and identify the game/platform rather than forcing a Stories structure over the data.
Manhunt 2
Manhunt 2 keeps the Leeds-style high-level object model but changes the model container and geometry storage by platform.

The PS2 and PSP versions use the .DFF extension for model files, but those files are not ordinary RenderWare DFFs. They belong to the Leeds-derived model family.

The PC version uses an indexed geometry layout with a 180-byte geometry header, 44-byte material rows, a 16-bit polygon-index table, and interleaved vertex records controlled by stride and vertex-parameter flags.

The Wii version has its own platform geometry and packing. Do not reuse the PC, PS2, or PSP vertex reader for Wii files.
General information
Early PSP MDL research is credited to J-Fox, whose private viewer reportedly read model structures, geometry, UVs and texture data from *.chk files. The original viewer and a byte-level specification are not included with this article; treat functionality described here as historical research context.

The PS2 version was researched by AK-73 (Alex), who released a 3ds Max/MaxScript importer for PS2 LCS/VCS MDL. Its preserved source documents several practical parsing decisions, including section identifiers, strip decoding, frame names, and packed skin values. The importer does not claim comprehensive PSP support.

MDL is a compact engine object dump rather than a simple mesh container. It stores linked objects, relocated pointers, clumps, frames, atomics, materials, geometry streams, texture references, and, for characters, skeleton and skinning data.
High-level structure
A normal MDL file is built from these major parts:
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
The exact order depends on platform and model class, but the same object concepts repeat:
Clump
  Frame hierarchy
  Atomic list
    Atomic
      Parent Frame
      Geometry
      Material list
      Tri-strip data
Static-object models contain one or more atomics and their geometry. For vehicles, the MDL also contains dummy frames, detachable parts, extra atomics, and material pointers for primary and secondary recoloring. For peds and cutscene models, the MDL contains frame/bone information, inverse bone matrices, and vertex skinning data.
Object relationships and linked lists
The clump/frame/atomic relationship is a graph, not one flat array. In typical Stories models:
Model class header
    |
    +-- Clump --------------------------+
    |      |                            |
    |      +-- root Frame               +-- Atomic list
    |               |                           |
    |               +-- child Frame             +-- Atomic
    |               |       |                        +-- parent Frame
    |               |       +-- attached Atomics      +-- Geometry
    |               +-- sibling Frame                      +-- materials
    |                                                      +-- geometry payload
    +-- texture / bone data (depending on model and class)
A frame owns zero or more atomics. A clump owns its own list of atomics. The same atomic is linked into both lists through different pairs of fields. Following clump links when reconstructing frame attachments, or treating an interior list-link pointer as an object-header pointer, will produce wrong geometry associations.
Embedded link offsets
List	Head or sentinel	Next/previous fields inside an atomic	Recover atomic base from link pointer
Frame → atomics	frame + 0x08	atomic + 0x08, atomic + 0x0C	link_address - 0x08
Clump → atomics	clump + 0x08	atomic + 0x1C, atomic + 0x20	link_address - 0x1C


The subtraction assumes the link pointer addresses the embedded next-link field, as described by the documented tables. Check both forward and backward links against a real file before changing them.
List traversal
For an empty list, its first and last links can point back to the list head. For a nonempty list:
head = clump_address + 0x08
link = read_pointer(head)
seen = empty set

while link != head:
    reject link if outside the model or already visited
    atomic_address = link - 0x1C
    read and validate the atomic at atomic_address
    link = read_pointer(atomic_address + 0x1C)
This is conceptual post-relocation pseudocode. The exact operation for converting stored pointer values to a file address must be established from the dump's relocation convention first. Real code should additionally verify that next.prev and prev.next agree and stop on cycles/invalid pointers.
Why source-object boundaries matter
A material pointer may point to a material object, a strip descriptor may contain a texture-list index, and a WRLD row may store a texture ID/hash. All three can eventually select a texture, but they are not the same kind of reference. Keep these distinctions in import/export data structures.
Dump-container header
Stories MDL files begin with a dump-container header. The reported stored signature is ldm (a byte-level variant of the MDL identifier). Validate the actual four bytes against samples from the targeted game; do not compare a reversed integer spelling without accounting for endianness and casing.
0x00  4b: signature "ldm"
0x04  4b: zero
0x08  4b: size of the MDL dump-container
0x0C  4b: size of the data inside the MDL container
0x10  4b: pointer to the pointer relocation table
0x14  4b: number of pointers in the pointer relocation table
0x18  4b: pointer to the methods table
0x1C  2b: number of pointers in the first methods-table section
0x1E  2b: number of pointers in the second methods-table section
Many fields in the dump are local pointer values rather than ordinary standalone file offsets. The loader fixes those pointer fields through the relocation table after the dump is loaded.
Pointer relocation and method tables
The pointer relocation table stores the locations of pointer fields inside the file. When the game loads the MDL, these fields are adjusted from file-local pointer values into global memory addresses.

The methods table is split into two sections:
Section 1: virtual methods
Section 2: rendering methods
Virtual methods are mostly associated with DTZ data. Rendering methods are present in MDL and DTZ data and are connected to the rendering method field inside Atomic.

The second methods-table section is especially relevant to atomics. Each atomic has a rendering method ID at offset 0x24. That value controls how the engine interprets and renders the atomic's geometry.
Relocation: reading, validating, rebuilding
Relocation is a list of pointer-field positions, not a list of every object and not necessarily a list of target offsets. Each listed site contains an address value that the loader fixes when the dump is placed in memory.
Inspecting a relocation table
A robust reader should record both the raw 32-bit pointer value and its resolved file offset (if resolvable). This allows unchanged portions of a model to be written back without destroying information.
read dump header
read relocation count and table location
validate: table_bytes = relocation_count * entry_width
for every relocation entry:
    obtain pointer-field location using the file's verified relocation base
    validate pointer-field location + 4 <= container boundary
    read original pointer value
    record (site, raw_value, resolved_target, pointer_base_rule)
entry_width and pointer_base_rule must be confirmed from a known sample or matching reader. The known header gives counts and table pointers, but does not by itself prove the address-origin rule for all builds. In particular, do not automatically add 0x20 or the runtime load base to every number.
Writing a relocated model
When a geometry buffer, frame, or string moves, two things can change: the pointer value stored at each referencing site and the relocation-table entry that identifies the pointer field. Conversely, numeric IDs, packed colors, indices, and ordinary strip counts are not relocation sites merely because they are 32-bit values.

Rebuilding should follow these invariants:
- The relocation table identifies exactly those pointer fields that require loader adjustment (including newly created links).
- Every non-null resolved pointer lands within its allowed target region and meets the target's alignment requirements.
- A frame/atomic/clump list uses link addresses, not simply object-header addresses.
- Moving an object does not invalidate any inbound pointer, sibling/child link, extra atomic, texture reference, or bone-pointer reference.
- Table size, counts, padding, container length, and model-size fields are regenerated coherently.
- The model remains readable without relying on identical object positions to the original file.
Method tables
The two method-table counts in the dump header refer to virtual-method and rendering-method entries. The Atomic + 0x24 rendering-method value is not a texture ID. Unknown entries must be preserved verbatim during edits. A plausible range or matching file size does not make a newly invented render-method ID valid.
Model-class headers
The structure immediately after the container/relocation setup depends on the model class. The model class is also tied to the IDE entry that references the MDL. A file containing a simple object is not arranged the same way as a vehicle, ped, or cutscene model.
Simple object header
Simple-object MDLs contain an array of pointers to model atomics. The count is not stored directly in this small header; it is defined by the model's IDE data.
0x00  Xb: array of pointers to model atomics
A simple object contains one or more atomics. Multiple atomics represent separate mesh parts under the same model definition.
Vehicle header
Vehicle MDLs contain a pointer to the main clump, a list of extras, and material pointer arrays used for car recoloring.
Liberty City Stories vehicle header
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  100b: 25 pointers to materials recolored by the primary color
0x70  100b: 25 pointers to materials recolored by the secondary color
Vice City Stories vehicle header
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  120b: 30 pointers to materials recolored by the primary color
0x84  100b: 25 pointers to materials recolored by the secondary color
The VCS header has a larger primary-color material array. Vehicle extras are separate atomics and do not belong to the main clump's normal atomic cycle.
Version	Primary array	Secondary array	Last documented header byte	Minimum documented size
LCS	25 × u32	25 × u32	0xD3	0xD4 (212)
VCS	30 × u32	25 × u32	0xE7	0xE8 (232)


The array slots hold material pointers, not RGB color values. Null slots and unused entries should be preserved, as should the order of extras, clump-linked atomics, and detachable-part nodes. These are documented minimum sizes, not proof that every vehicle file ends its class header at this boundary.
Ped header
Ped MDLs contain a collision pointer and a clump pointer.
0x00  4b: pointer to collision data, embedded in the MDL on standard ped files
0x04  4b: pointer to Clump
Peds use the clump frame hierarchy as a skeleton. Geometry is attached through atomics and animated through the skinning data in the geometry stream. Bone IDs, bone parameters, inverse bind matrices, and skin blocks must be interpreted together.
Cutscene ped and cutscene object header
Cutscene peds and cutscene objects use a compact header that directly stores or points into clump data.
0x00  16b: Clump data
Cutscene models use the same frame, bone, and skinning concepts as normal peds, with model-specific structure and bone sets.
Clump structure
The clump is the top-level scene object for a model. It owns the root frame and the list of atomics attached to the clump.
0x00  4b: section ID
0x04  4b: pointer or jump to the main frame / root frame

Clump-Atomic cycle:
0x08  4b: pointer to the Clump-Atomic link of the first Atomic
0x0C  4b: pointer to the Clump-Atomic link of the last Atomic
The clump-atomic cycle is a double-linked list. If no atomics are attached, the first and last atomic pointers point back to the cycle structure itself.

An equivalent clump-atomic link exists inside each atomic. This allows the engine to walk from the clump to each atomic and from each atomic back through the clump-owned list.

Vehicle extras are an exception. They are loaded separately and do not participate in the main model clump's clump-atomic cycle.
Frame structure
Frames form a model hierarchy. Static objects use frames as transforms; vehicles use them for mesh parts and dummy nodes; peds and cutscene models use them as bones. Each frame also owns an atomic-list head at +0x08.
Frame-layout comparison
Field	LCS PS2	LCS PSP / VCS PSP / VCS PS2
Section ID	0x00	0x00
Parent pointer	0x04	0x04
Atomic-list head	0x08	0x08
Local matrix	0x10	0x10
Global / second matrix	0x50	0x50
Child / sibling / root	0x90 / 0x94 / 0x98	Same
Reserved or bone ID	Bone ID 0x9C	Reserved 0x9C
Bone ID	0x9C	0xA0
Bone parameters	0xA0	0xA4
Name pointer	0xA4	0xA8
Vehicle node ID	0xA8	0xAC
Documented total size	0xAC	0xB0


Do not use one fixed offset for bone IDs and frame names across all Stories builds. A four-byte mistake here can turn a valid pointer into a spurious bone index or vice versa.
Frame hierarchy
Each frame stores links to its parent, child, sibling, root, and attached atomics.
Liberty City Stories PS2 frame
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
Liberty City Stories PSP, Vice City Stories PSP, and Vice City Stories PS2 frame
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
The frame-atomic cycle is a double-linked list. If no atomics are attached to a frame, the first and last links point back to the frame's own cycle structure.
Frame matrices
Each frame contains two matrices:
0x10: local matrix
0x50: global matrix
The local matrix transforms the frame relative to its parent. The global matrix is the accumulated transform after applying the parent hierarchy.

For ordinary static models and vehicle parts, both matrices can be meaningful. For skinned LCS models, the second matrix is often identity or not useful as a direct bind-pose matrix. This is one of the reasons ped MDL files cannot be interpreted only by reading the visible frame transforms. The frame hierarchy, bone IDs, inverse bone matrices, and skin block have to be considered together.

The general hierarchy rule is:
global_frame_matrix = parent_global_matrix * local_frame_matrix
Depending on the platform and the coordinate convention used by the file, matrix rows/columns and handedness must be interpreted consistently with the vertex stream and animation data.
Bone IDs and bone parameters
For simple objects and most vehicle frames, the bone ID field is unused and is usually -1 or 0, depending on game/platform.

For ped and cutscene models, the bone ID field connects a frame to animation channels and skinning influences. LCS commonly uses named body-frame order and numeric bone IDs. A common LCS body order is:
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
The documented LCS bone-ID mapping for that body order is (paired element-for-element with the names above):
0, 1, 2, 3, 4, 5,
31, 32, 33, 34, 35,
21, 22, 23, 24, 25,
41, 42, 43, 2000,
51, 52, 53, 2001
The special toe IDs 2000 and 2001 appear in the common foot/toe chain. Some models contain extra or different bones, including face or jaw-related frames.

The bone-parameter pointer links to additional per-bone data used by the engine for skinned models. The exact structure is tied to the inverse bone matrix table and animation system.
Vice City Stories common ped bone order
AK-73's preserved source also documents a VCS variant with a jaw bone. Unlike the LCS 24-entry order, this list contains 25 entries:
Index	Frame / bone name	Documented bone ID
0	Root	0
1	Pelvis	1
2	Spine	2
3	Spine1	3
4	Neck	4
5	Head	5
6	Jaw	8
7	Bip01 L Clavicle	31
8	L UpperArm	32
9	L Forearm	33
10	L Hand	34
11	L Finger	35
12	Bip01 R Clavicle	21
13	R UpperArm	22
14	R Forearm	23
15	R Hand	24
16	R Finger	25
17	L Thigh	41
18	L Calf	42
19	L Foot	43
20	L Toe0	2000
21	R Thigh	51
22	R Calf	52
23	R Foot	53
24	R Toe0	2001


This is a common naming/ID profile, not a rule that every VCS cutscene model has exactly 25 bones. The original importer includes various bone-name and channel-order arrays; their lengths must not be assumed identical. Resolve skin indices through the actual model's bone mapping, not by taking a numeric bone ID as a zero-based array index.
Bone-space validation
For a skinned model, check the frame tree and the inverse bone matrices together. A correct-looking frame hierarchy can still render the mesh in the wrong pose if the inverse bind palette or mesh-local bind correction is wrong. Store the original local transforms and bind matrices before converting them to Blender or another editor's coordinates.
Vehicle information-node IDs
Vehicle frames use information-node IDs to identify wheels, doors, bumpers, wings, bonnet, boot, windscreen, and other dummy nodes.
Liberty City Stories vehicle information-node IDs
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
Vice City Stories vehicle information-node IDs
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
Atomic structure
An atomic binds geometry to a frame and to a clump. It is the renderable object unit of the MDL.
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
The atomic participates in two separate double-linked lists:
Frame-Atomic cycle: links an atomic to the frame that owns it
Clump-Atomic cycle: links an atomic to the clump that owns it
These are related but not identical. A model can have several atomics attached to different frames while still belonging to the same clump.

The rendering method ID is part of the runtime rendering setup. It should not be treated as a material index or geometry flag. It selects a render path or render method known to the engine.
Atomic traversal checks
Before using the atomic's geometry pointer:
1. Verify Atomic + 0x04 points to a frame owned by the expected clump or permitted external parent.
2. Follow the frame list and the clump list independently; an atomic should not silently disappear from either traversal when attached to the clump.
3. Verify Atomic + 0x14 reaches the intended geometry object, not the middle of a packet.
4. Check render-method ID and the flags at +0x28/+0x2A without equating them to mesh material indices.
5. For a vehicle extra, validate its separate extra-atomic array rather than requiring it to appear in the main clump list.
The +0x10 and +0x30 fields are not fully characterised. Save their raw contents for round-trip writes.
Texture list structure
The texture list stores texture-name references and, for skinned models, points to the inverse bone matrix table. The presence of a name reference does not guarantee that the image pixels are embedded in the same MDL; texture data commonly comes from the game's separate texture resources.
0x00  4b: section type
0x04  4b: zero
0x08  4b: normally 1
0x0C  4b: pointer to Clump:TextureList:String
0x10  4b: number of textures
0x14  4b: number of textures, repeated
0x18  4b: pointer to inverse bone-matrix table
0x1C  4b: alignment, often AAAAAAAA
For static models, the inverse bone-matrix pointer is zero/unused. For peds and cutscene models, this pointer is important because the inverse matrices define the bind relationship between the skeleton and skinned vertices.

Texture references in standard MDL strip descriptors are indexes into this list. WRLD/LVZ records instead use texture IDs or hashes. These two resolution methods must not share a single unqualified lookup function.

To resolve a texture, follow the model's texture list/name reference, then search the correct CHK/XTX/TEX or other game/platform texture resource. Keep the original spelling and identifier alongside the resolved image so the editor can re-export without inventing a new name/hash.

The structure and number of inverse matrices is not defined by the texture count. Do not allocate one matrix per texture merely because both pointers appear in the same header.
Geometry header
The geometry header describes the bounds, material count, model size, vertex count, flags, tri-strip offset, and coordinate decode parameters.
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
The packed value at 0x10 combines size and material count:
material_count = packed_value & 0xFFF
model_size     = packed_value >> 12
The vertex-parameter flags describe which vertex sections are present, such as positions, UVs, normals, prelight, and skinning. The exact meaning of every bit varies by game and platform, but the flags should be interpreted as the geometry stream's declaration.

The bounding box uses the same coordinate decode method as vertex positions:
coord = signed_short / 32768.0 * scale + translate
Geometry-header sanity checks
A geometry reader should verify material_count = packed & 0xFFF, then use the correct material row size for that game and container. Do not assume the 20-bit model-size value is a byte count for every variant without comparing it against a valid sample. total_vertex_count is a u16 in this documented Stories header; the number of unique spatial positions may be less because tri-strip vertices can be repeated across strips.

A decoded bounding-box minimum must not exceed its corresponding maximum. A bounding sphere radius must be finite and non-negative. Scale and translation values should be checked for NaN/Infinity before constructing geometry. Bounds are useful for diagnosing endianness, wrong packing, or an off-by-one section offset.
Material list
MDL material rows
A standard MDL tri-strip material descriptor is 0x20 (32) bytes. The previous 28-byte figure was inconsistent with the listed fields: the texture index at 0x1E occupies two bytes, so the row ends at 0x20.
0x00  12b: three values (X, Y, Z); reported as point3; usage not established
0x0C  4b: U multiplier (interpretation needs variant verification)
0x10  4b: V multiplier (interpretation needs variant verification)
0x14  4b: material color, unused on normal files
0x18  4b: jump to the beginning of the tri-strips, relative to the geometry section
0x1C  2b: number of tri-strips in the material
0x1E  2b: texture number from TextureList
The material row links a texture to one or more tri-strips. The tri-strip jump is reported relative to the geometry section, not necessarily the start of the file. Confirm the concrete geometry-base address before applying that jump.

Terminology: This row describes material/strip placement. It is distinct from the engine's separate render-material object (which may contain color, texture and specular pointers). The [AK-73 MaxScript importer](https://github.com/spicybung/MDL_importer) follows a geometry material-pointer list to separate render-material objects. Do not decode those objects with this 32-byte strip-descriptor table.

For each row, validate texture_index < texture_count when the texture list exists; add all strip counts with overflow protection; ensure the strip jump resolves inside the geometry payload. A texture index of zero is a legitimate index and should not automatically be treated as a null pointer.
WRLD and LVZ material rows
WRLD/LVZ material rows are more compact than normal MDL material rows and store texture IDs or hashes instead of texture names.
PS2 WRLD material-list header
0x00  2b int: number of materials
0x02  2b int: size of the material section
PSP WRLD material-list header
0x00  4b int: number of materials
0x04  4b float: unknown, usually 0 for LODs
LCS PS2 WRLD material row, 22 bytes
0x00  2b int: texture ID
0x02  2b int: tri-strip size
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  12b: bounding box, 6 signed shorts
VCS PS2 WRLD material row, 24 bytes
0x00  4b int: tri-strip size
           integer divide by 2 to obtain size/count information
           odd remainder indicates backface culling for the current tri-strip
0x04  2b int: texture ID
0x06  2b half float: U multiplier
0x08  2b half float: V multiplier
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
LCS PSP WRLD material row, 10 or 24 bytes
The row size depends on the float in the PSP WRLD material-list header.

In the documented samples, a zero float usually selects a 10-byte row and a nonzero float usually selects 24 bytes. This is a format distinction observed in WRLD data, not a universal rule to reuse for ordinary MDL materials.
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown, only present in the longer row
0x0C  12b: bounding box, only present in the longer row
VCS PSP WRLD material row, 24 bytes
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
The bounding-box coordinates are decoded the same way as tri-strip coordinates:
coord = signed_short / 32768.0 * model_scale
The U and V multipliers are half-precision floating-point values in WRLD/LVZ rows.
World-material size and culling checks
Record	Stored count/size field	Interpreting its low flag bit
LCS PS2 WRLD	u16 at +0x02	raw & 0x7FFF; top bit is reported as a culling flag
VCS PS2 WRLD	u32 at +0x00	raw >> 1 extracts size/count portion; raw & 1 is reported as the culling state
LCS / VCS PSP WRLD	u16 at +0x02	raw & 0x7FFF; verify culling semantics for that build


The size/count portion is not universally a byte length. Establish whether a row stores vertex count, strip size in words, or another unit from the variant and sample. In particular, raw >> 1 should not be blindly interpreted as the number of vertices without checking the packet size.

If a world material references a texture by numeric ID/hash, preserve that exact ID when rebuilding. Do not substitute a name-based MDL texture-list index; the values can coincide accidentally without referring to the same resource.
DTZ-embedded MDL
DTZ can contain Leeds model objects or model references. Embedding does not automatically mean the inner object uses a different vertex format, but it does affect how its surrounding resource references, relocation base, IDE-style information and placement are resolved.

Treat the DTZ container as one layer and the embedded object as another. Do not apply an extracted standalone MDL's outer-header rule at an arbitrary DTZ offset until the enclosing record type and relocation scheme have been verified. Likewise, LVZ/IMG world sectors and DTZ object placement are related parts of the resource system, not a guarantee that every model resides in the same file.
Geometry layout
MDL geometry is divided into tri-strips. A tri-strip is a connected sequence of vertices used to generate triangles. This is different from a plain triangle list.

For each material, one or more tri-strips are read. Each tri-strip contains blocks for vertex positions, UV coordinates, vertex color/prelight, normals, skinning, and technical engine data. The block order is platform and flag dependent.
PS2 tri-strip stream
On PS2, the first tri-strip begins immediately after the material list. A tri-strip begins with this marker:
6C018000
After the marker, the vertex count is repeated twice. Then a technical block appears:
40404020
This technical block participates in the runtime packet; it does not directly describe visible mesh positions. The sequence is reported in the legacy reverse-engineering notes, not a promise that every platform uses the same commands.

Byte order examples (little-endian words):
Documented u32 word	Bytes in the file
0x6C018000	00 80 01 6C
0x40404020	20 40 40 40
0x14000006	06 00 00 14


These should be read as whole 32-bit words at the expected stream positions. Do not search-and-split blindly at every occurrence: these bytes can also occur inside vertex data.
Packet alignment and per-attribute counts
The PS2 packet includes technical words, command fields, count fields, and alignment. The legacy MaxScript reader reads a count for each attribute block and aligns byte/short payloads to a 4-byte boundary. Geometry, UV, prelight, normals and skin blocks can have separate command counts; a robust parser checks those counts instead of assuming an attribute is always present.

For a payload of N vertices and stride bytes per attribute, the minimum data length is N * stride. A block's next command often starts after padding; for 4-byte alignment:
raw_payload_bytes = N * stride
padded_bytes = (raw_payload_bytes + 3) & ~3
next_command = payload_start + padded_bytes
This is attribute payload alignment, not permission to skip arbitrary technical words. Respect the packet format and command order. The legacy importer has workarounds and special-case scanning; reproducing those workarounds as a writer can make structurally invalid exports.

The stream then contains the actual vertex-parameter blocks. The next tri-strip begins after the tri-strip end flag:
14000006
The total number of tri-strips is also represented through the material list and geometry/clump data.
PS2 block 79: geometry
Block 0x79 stores vertex positions.

Each coordinate is a signed short:
X: 2b signed short
Y: 2b signed short
Z: 2b signed short
The decoded coordinate is:
X = signed_short_X / 32768.0 * ScaleFactorX + TranslateFactorX
Y = signed_short_Y / 32768.0 * ScaleFactorY + TranslateFactorY
Z = signed_short_Z / 32768.0 * ScaleFactorZ + TranslateFactorZ
Block size:
4 bytes block header + 6 bytes * vertex_count
The documented position block is followed by technical word 0x50505020. A position payload with an odd number of s16 triplets needs padding to a four-byte boundary; never start the next command in the middle of that padding.
PS2 block 76: UV
Block 0x76 stores UV coordinates.

Each UV component is usually an unsigned byte:
U: 1b unsigned byte
V: 1b unsigned byte
For MDL data, UVs are commonly decoded by dividing by 128.0 and then applying the material UV multipliers. The historical AK-73 importer instead uses byte / 255.0 * 2.0 in one path, which is close to, but not numerically identical to, byte / 128.0. Preserve the original integer values in a writer and verify the actual variant's multiplier with a known texture-aligned model.

For WRLD/LVZ data, UVs are commonly decoded by dividing by 255.0 and then applying the material UV multipliers.

Block size:
4 bytes block header + 2 bytes * vertex_count
PS2 block 6F: Stories prelight
Block 0x6F stores vertex prelight data for GTA LCS and GTA VCS.

The color is stored as 16-bit RGBA 5551.
R: 5 bits
G: 5 bits
B: 5 bits
A: 1 bit
Block size (before alignment):
4 bytes block header + 2 bytes * vertex_count
For this RGBA5551 packing, the legacy importer interprets the low five bits as red, then green, blue, and the top bit as alpha:
red   = (packed_color & 0x001F) * 255 / 31
green = ((packed_color >> 5) & 0x001F) * 255 / 31
blue  = ((packed_color >> 10) & 0x001F) * 255 / 31
alpha = 255 if (packed_color & 0x8000) else 0
Using /31 maps the maximum five-bit channel to 255; historical code may approximate this with /32. Preserve the single alpha bit exactly when exporting, rather than replacing it with an arbitrary floating-point opacity.
PS2 block 6E: Manhunt 2 prelight
Block 0x6E stores vertex prelight data for Manhunt 2.

Each channel is one byte and should be read as BGRA.
B: 1b
G: 1b
R: 1b
A: 1b
Block size:
4 bytes block header + 4 bytes * vertex_count
PS2 block 6A: normals
Block 0x6A stores normal vectors.

Each normal component is a signed byte:
X: 1b signed byte
Y: 1b signed byte
Z: 1b signed byte
The decoded normal component is:
component = max(-1.0, signed_byte / 127.0)
Block size:
4 bytes block header + 3 bytes * vertex_count
Normals should be interpreted in the same coordinate convention as positions. The raw signed value -128 is representable in an s8 but gives less than -1 under /127.0; clamp before use. If the model space is converted, transform normals by the inverse-transpose of the linear transform when there is non-uniform scale, then renormalise. Do not apply position translation to normals.
PS2 block 6C: skinning
Block 0x6C carries the PS2 skinning payload in skinned peds and cutscene atomics. The documented stride is 16 bytes per vertex: four 4-byte influence records.
Offset in influence	Size	Interpretation from AK-73's PS2 reader
+0x00	u8	Packed bone-slot byte; importer uses bone_slot = value // 4
+0x01	u8	Reserved/unknown byte; importer skips it
+0x02	u16	Compact weight value; see conversion note below


For each vertex, read four consecutive records:
+0x00 influence 0 (4 bytes)
+0x04 influence 1 (4 bytes)
+0x08 influence 2 (4 bytes)
+0x0C influence 3 (4 bytes)
Block size, excluding any surrounding packet alignment:
4 bytes block header + vertex_count * 16 bytes
Important clarification about weights: The preserved AK-73 MaxScript source reads the last two bytes of each influence as u16 and passes that value through Short2Float. That function shifts the 16-bit word into the upper 16 bits of an IEEE-754 single-precision float. This is not the same conversion as IEEE-754 half precision (f16). Earlier versions of this wiki described all three non-ID bytes as unknown; that wording omitted a useful documented decoder.

For normal finite encoded weights, the historical importer performs the equivalent of:
import struct

def decode_packed_ps2_weight(raw_word):
    float_bits = raw_word << 16
    return struct.unpack('<f', struct.pack('<I', float_bits))[0]
The historical name Short2Float refers to 16 stored bits of a 32-bit float, not an IEEE half-float. The old implementation has its own handling of zero/subnormal encodings; test edge cases before assuming perfect equivalence for every possible bit pattern. For example, the stored word 0x3F80 maps to float 1.0 with this method, whereas IEEE f16 uses 0x3C00 for 1.0. Confirm this representation against actual ped bytes before assuming every console revision uses it.

A correct implementation must distinguish bone-slot index, frame bone ID, and palette index. A zero-weight influence may use a slot value whose meaning is irrelevant to deformation; validate nonzero influences before treating an apparent out-of-range index as fatal.

Exporting: Keep each influence's original reserved byte if its meaning is unknown. Encode the chosen weight representation, check that up to four weights have finite values, and verify the total is close to one before quantisation. Do not silently change the bone palette or reorder bones to make a Blender armature look correct.
PSP geometry
The PSP version stores geometry as arrays of tri-strips, UV coordinates, prelight, normals, and platform-specific vertex payloads. It is not identical to the PS2 VIF-like block stream.

The PSP reader must use the PSP-specific vertex/strip declaration, not the PS2 command words (0x79, 0x76, etc.) as a universal parser. No single PSP vertex-row layout for every model class is established by the supplied notes. Where a flag/stride is unknown, preserve the original bytes and report the unsupported variant rather than inventing vertex attributes.

The documented PSP geometry rules are:
Geometry is still organized by tri-strip.
Material rows provide texture and tri-strip information.
Coordinates are still quantized and require scale/decode values.
WRLD/LVZ versions use compact 10-byte or 24-byte rows.
WRLD geometry
WRLD geometry is a compact stream. In the documented variants, vertex-count or strip-size information is stored in the material row; the unit and flag interpretation depend on the game/platform. The first tri-strip begins immediately after the material list.
tri_strip_size = vertex_count * vertex_row_size
For WRLD, one common vertex row is 10 bytes:
0x00  2b: UV
0x02  2b: vertex color / prelight
0x04  2b: X coordinate
0x06  2b: Y coordinate
0x08  2b: Z coordinate
Coordinates are decoded with the WRLD scale values. UV and prelight are decoded similarly to the PS2 MDL/WRLD rules.

Each next tri-strip begins after the end of the previous one. Unlike the PS2 MDL stream, WRLD geometry is often more tightly packed and depends heavily on material-row sizes and counts.
Triangle strips, winding and degenerates
A triangle strip of N vertices usually yields at most N - 2 candidate triangles. Vertices are not indexed in the same manner as a PC MH2 triangle list. Each successive triangle reuses the previous two vertices and alternates its effective winding.

For strip indices 0, 1, 2, 3, 4, one common orientation convention is:
triangle 0: (0, 1, 2)
triangle 1: (2, 1, 3)   <-- opposite order of the two reused indices
triangle 2: (2, 3, 4)
This gives a consistent winding after alternating the order. Another renderer or import tool may use the inverse convention; compare face normals and culling with a known model, and reverse the entire strip orientation only when warranted, not by arbitrarily inverting random triangles.
Degenerate triangles
Strips may use repeated vertices to restart or connect segments without drawing visible faces. A triangle whose indices repeat, or whose three transformed points have zero area, is degenerate. It must not create a visible face. Still preserve the source strip's vertex sequence if you intend byte-accurate round trips, because removing repeated vertices can change parity and change which triangles face the camera.
def triangle_strip_faces(vertex_count):
    faces = []
    for index in range(2, vertex_count):
        if index % 2 == 0:
            faces.append((index - 2, index - 1, index))
        else:
            faces.append((index - 1, index - 2, index))
    return faces
This helper only constructs candidate index triples; it cannot detect zero-area triangles without positions. Some strips may also encode explicit skip/restart rules. Do not infer them solely from a culling flag in a WRLD material row.
Preserving per-corner attributes
Two triangles can share the same spatial position but differ in UV coordinates, prelight, normal, or skinning. When importing into a mesh editor, keep per-loop UV/normal/color information where available, rather than deduplicating vertices solely by (x, y, z). When exporting, split source vertices where attribute seams require it, then reconstruct the strip with the chosen game's vertex representation.
Skinning and animation-related data
Skinned MDL files store the bind relationship between vertices and bones. The important pieces are:
Frame hierarchy
Bone IDs on frames
Bone parameter pointers
Inverse bone matrix table from the texture-list structure
Skinning block in the geometry stream
Animation track IDs and/or compact channel order from ANIM data
The MDL itself does not generally contain the complete animation clips used by the described Stories workflow. Those clips are stored in associated animation resources such as .anim (and other game-specific animation banks). However, MDL stores the skeleton, bind-pose data, and skinning data needed for those animations to affect the mesh.

For LCS peds, animation channels can be resolved through bone IDs and, in some compact animation banks, through fixed channel order. A compact 22-track body animation can drive body, arms, and legs by order even when hash or explicit IDs are incomplete.

In tested LCS ped files, non-root body animation tracks require quaternion handedness to be interpreted in the MDL local basis. The skeleton frame basis therefore affects how ANIM rotations deform the mesh.

In structural terms:
MDL frame hierarchy = skeleton definition
MDL inverse matrices = bind correction / inverse bind pose
MDL skin block = vertex-to-bone influence table
ANIM tracks = animated local transforms applied to matching bones
For a skinned vertex, the conceptual deformation path is:
bind-space vertex
  -> influenced by up to four bones
  -> each bone uses frame transform and inverse bind matrix
  -> weighted result gives displayed vertex position
The exact runtime math is engine-specific, but all of these data pieces are part of the format relationship.
Coordinate and matrix notes
MDL stores quantized geometry and matrix-based frame transforms. The main coordinate rules are:
Vertex positions are signed shorts decoded using scale and translate values.
WRLD/LVZ bounding boxes are decoded with the same scale logic as positions.
Normals are signed bytes divided by 127.
UVs use byte-sized packed values and material UV multipliers.
For frame transforms, a model contains both local and global matrices. These should not be blindly treated as two interchangeable bind poses. Static objects and vehicle models often make direct use of both. LCS skinned models commonly have identity or otherwise unhelpful second matrices, so the real bind relationship must also use the inverse bone matrix table and skinning data.

Because the file is platform-specific, coordinate conversion must be done consistently across:
vertices
normals
frame matrices
inverse bone matrices
animation rotations
A mismatch between any of these spaces produces the usual visible failures: limbs attached to the wrong place, twisted skeletons, mirrored animation, broken legs, or mesh parts not following bones.
Converting a model for Blender or another editor
Keep source space and editor space separate. Record the conversion matrix C, the source local and global frame matrices, and the original inverse bind palette. Apply transformations coherently:
position_editor = C * position_source
normal_editor   = normal_matrix(C) * normal_source
frame_editor    = C * frame_source * inverse(C)     (basis-conjugation convention)
The frame expression is appropriate only when a transform matrix and its basis are being changed under a consistent column-vector convention; exporters using row vectors must use the corresponding order. The same basis change must be applied to inverse bind matrices and animation transforms. A handedness flip may also require a global triangle winding adjustment.

Do not:
- Reinterpret the frame's second matrix as an inverse bind pose solely because it is present.
- Multiply a skinned mesh by its rest-pose transform twice.
- Rename/move bones and then assume their original numeric palette indices are unchanged.
- Reorder or delete toe, jaw, face or helper bones without rebuilding every dependent table.
- Regenerate normals in editor space and forget to return them to source space before packing.
Mesh, skeleton and animation are separate concerns
A valid MDL can display correctly while its ANIM data deforms incorrectly. Conversely, the bone names and frame hierarchy may look correct even when vertex influences point to the wrong slots. Test static geometry, rest pose, inverse bind reconstruction, and animation playback as separate steps. This prevents fixing a skinning bug by corrupting the geometry or frame tables.
Manhunt 2 MDL version
The Manhunt 2 MDL version has a similar high-level object structure, but its geometry storage differs by platform. The PS2 and PSP versions use the .DFF extension even though the internal format is related to Leeds MDL rather than ordinary RenderWare DFF.

Manhunt 2 platform variants retain the higher-level model structure while changing geometry storage.
File structure
PC MH2 is not a Stories ldm dump. The published [Manhunt 2 PC MDL format specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) describes an outer 32-byte header, followed by a pointer to the first entry index at file offset 0x20. An example file starts with bytes 4D 44 4C 00 (MDL\0). The full meaning of the remainder of the outer header is not established.
Outer file header and entry list (documented PC variant)
File + 0x00  32b: outer header, beginning with "MDL\0" in example
File + 0x20   4b: file offset of first entry-index record

Entry-index record (12 bytes):
  +0x00  u32: next entry-index offset
  +0x04  u32: reserved/undocumented
  +0x08  u32: current model-entry offset
In the published sample traversal, the entry-index list terminates when the next pointer equals 0x20 (the index head/sentinel). Do not assume a zero pointer is the only possible end condition. Save a visited-offset set to reject a malformed cyclic list.
Per-entry clump/model record
The same reference documents a 36-byte model entry:
Offset	Size	Purpose
0x00	4	Root-bone pointer
0x04	16	Reserved/undocumented
0x14	4	Object-list index/head pointer
0x18	4	First object-info pointer
0x1C	4	Last object-info pointer
0x20	4	Reserved/undocumented


The name can be stored at root_bone_offset + 0x18 in the documented PC layout. The root bone begins a hierarchy of named bones and mesh attachments; it is not equivalent to a Stories 0xAC/`0xB0` frame.
Older 8-byte list-head notes
Some Leeds reverse-engineering notes describe an 8-byte pair of first/last model-search links and a 12-byte linked-list row with next, previous and current-model pointers. That description may refer to an internal list head or an alternate layout, rather than the outer file header. Because the supplied notes do not establish their equivalence, do not apply the 8-byte layout at file offset zero without first comparing the file signature, pointer at +0x20, and actual list node bytes.

A tool should record the layout it detected rather than silently merging two incompatible descriptions.
PC version geometry
Header
Header size: 180 bytes.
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
            triangle_count = index_count / 3 (if divisible by three)
0x34  16b: bounding sphere, X Y Z radius
0x44  12b: three floats, normally 1.0, 1.0, 1.0
0x50  4b: number of vertices in the model
0x54  12b: padding
0x60  4b: stride for one vertex
0x64  44b: unknown data
0x90  4b: vertex parameters
0x94  32b: unknown data
Material list
The material list follows the header. Each material row is 44 bytes.
0x00  24b: bounding box, 6 floats
0x18  2b: number of polygon indices for the current material
            triangle_count_for_material = index_count / 3 (if divisible by three)
0x1A  2b: texture ID
0x1C  2b: starting polygon-index offset / index count to skip (verify units)
0x1E  14b: unknown
Polygon indices
The polygon-index table follows the material list. Each index is 2 bytes (u16). The total index count is stored at object-header +0x30.

For a conventional triangle list, groups of three indices form faces. Validate every index against the actual vertex count and each material's index range against the global index count. Preserve the original material ranges; a writer that assigns all polygons to the first material is not reconstructing the source file.

Index count versus triangle count: Do not confuse the field's index_count with a triangle count. For a triangle list, triangle_count = index_count // 3, provided the count is divisible by three.
Vertex structure and attached parameters
Unlike DFF, where vertex parameters are usually stored in separate tables, PC Manhunt 2 MDL stores vertex parameters directly after the vertex coordinates in each vertex row.

The vertex-row size is controlled by the vertex-parameter flags and stride in the header.

Vertex parameter order:
12b: position, 3 floats X Y Z
20b: skinning, 4 float weights and 4 byte bone IDs
8b: normal, three signed 16-bit values (X,Y,Z) and 2 bytes padding
4b: vertex color, BGRA
8b: UV1, 2 floats
8b: UV2, 2 floats, used by some models for an additional overlay (e.g. body/blood effects)
PC vertex-format IDs and stride validation
The published [Manhunt 2 PC MDL specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) lists these vertex-format IDs:
Format ID	Meaning	Reported size in published table	Size implied by published field offsets
0x52	Position, packed normal, BGRA	20	24
0x152	Above + UV1	28	32
0x252	Above + UV1 + UV2	36	40
0x115E	Position, four weights and four IDs, normal, BGRA, UV1	44	52
0x125E	Above + UV2	52	60


These figures conflict within that published reference. For example, its 0x115E table places UV1 at +0x2C, eight bytes long, so the record would end at 0x34 (52 bytes), not 44 bytes. The discrepancy is not resolved here by assuming the larger or smaller column is universally correct.

The authoritative stride for a specific object is the u32 at its geometry header +0x60, verified against the actual byte span and the game's accepted file. Use the format ID at +0x90 to interpret attributes, but verify that all declared fields fit within the observed stride before reading them. If the ID and stride disagree, report the values and preserve the original buffer rather than forcing a guessed format.

The published decoding hints are:
format_id = read_u32(object_header + 0x90)
format_group = format_id >> 8
uv_layer_hint = format_group & 0x0F
has_skinning_hint = (format_group & 0x10) != 0
These are hints for documented IDs, not a complete decoder for unknown format values.
PC packed normals
The described packed-normal record is eight bytes:
+0x00  s16: X
+0x02  s16: Y
+0x04  s16: Z
+0x06  2b: padding / unknown
The documented conversion is:
normal = (signed_x, signed_y, signed_z) / 32768.0
Renormalise the resulting vector for rendering if required; preserve the packed original bytes for round trips. This is different from PS2 Stories' s8 normals, so do not share an unconditional normal decoder between the two systems.
PC materials, textures and second UVs
The 44-byte per-material row describes a range of triangle indices, a material/texture identifier and a bounding box. It is not the same as Stories' 32-byte strip descriptor. A second UV set must remain a separate set of per-corner UVs in editing tools; merging UV1 and UV2 can lose overlay mapping.
Model-to-model round-trip checks
PC MH2 exporters should compare original and rebuilt records at several levels:
1. File entry list: same model names and number of entries unless deliberately changed.
2. Object list: same attachment nodes and mesh-object count.
3. Bones: same hierarchy and mappings for unchanged armatures.
4. Geometry: vertex/index count and stride consistent with the written format ID.
5. Materials: every material range inside the index array; no dropped UV2 data.
6. Texture names and IDs: all references resolve to the intended resources.
7. Validation: reimport the rebuilt model in a separate reader or game runtime, not only the code that wrote it.
A smaller output file is not automatically an error—it can reflect padding or different encodings—but a large size difference accompanied by missing fields, changed vertex stride, fewer bones, dropped UV2, or altered object lists is a useful sign of incomplete reconstruction.
Recommended importer workflow
A working MDL importer should preserve the relationship among the file container, engine objects and geometry payload rather than treating a file as a bag of vertex coordinates.
Step 1 — Identify and check the container
Read a small header without dereferencing pointers. Record the input's game, platform, class and exact size. Check all count/offset fields against the file boundary using checked integer arithmetic. Reject truncated inputs with a useful diagnostic; do not scan every zero-filled region hoping to locate something plausible.
Step 2 — Build an object graph
Resolve the model-class header and obtain its root clump/atomic(s). Traverse the frame hierarchy using an explicit stack and a visited-pointer set. Traverse both frame-owned and clump-owned atomic lists, checking backlink consistency and list sentinels. For vehicles, separately traverse extras. For ped/cutscene objects, keep a stable map between frame addresses, bone IDs and skin palette slots.
Step 3 — Decode materials and textures
Identify whether a pointer reaches an engine material object, standard MDL strip descriptor, WRLD material row, or MH2 PC material range. Resolve associated texture references using the correct kind of identifier (name, list index, hash or platform-specific texture ID). Report missing textures without discarding geometry or silently assigning an unrelated texture.
Step 4 — Decode geometry by platform
For PS2 Stories, read the proper strip packet and each declared vertex-attribute block. For PSP, select the PSP-specific layout. For WRLD, use its compact material rows and stream lengths. For MH2 PC, read the object header, index array and interleaved vertex data using the verified stride. Retain both the original byte representation and decoded model-space values where practical.
Step 5 — Reconstruct transforms and skinning
Construct the frame hierarchy in source space, then apply a single consistent coordinate-space conversion to positions, normals, frame transforms, inverse bind matrices, and animation. Validate bind-pose reconstruction before applying animation. A guessed bone mapping should never overwrite the original model's bone IDs.
Step 6 — Validate the imported object
Check counts and bounds, then inspect UV seams, two-sided materials, frame ownership, detachable vehicle parts, bone movement and the correct texture resources. Produce explicit diagnostics for unsupported records. Retain unknown bytes if an export path is offered.
Reader limits
A “preview” importer that only shows a mesh is not necessarily a correct rebuilding importer. Export parity requires the full pointer graph, material assignments, texture identifiers, skin palette, bounds, class-specific data, and relevant geometry commands—not merely enough information to draw triangles.
Rebuilding and exporting MDL
Structures that must be regenerated
Changed property	What else must be updated
Vertex count / topology	Strip counts, attribute counts, indices, offsets, bounds, model size, geometry-size declarations
UVs or vertex colors	Encoded attributes, strip layout and packet alignment; sometimes vertex splitting at seams
Materials or textures	Strip-to-material assignments, texture list and name/ID records, material counts, pointers
Frame transforms / hierarchy	Parent/child/sibling links, local/global transforms, frame names/IDs when modified
Bone order or skinning	Bone slots, inverse bind matrices, palette/parameter structures, skin blocks, animation mappings
Added/removed atomics	Both atomic lists, frame ownership, clump ownership, extras and render-method references
Moved or resized records	All affected pointer sites, relocation entries, offsets, padding, lengths and alignment


Preserve byte-identical fields when possible
For undocumented fields, raw-byte retention is a feature. If the user edits only a mesh's UVs, the exporter should not overwrite unknown node flags, material values, method IDs, original names, or bone parameters with zeroes. This is particularly important for cutscene objects, animated peds and vehicle detachable parts.

A practical rebuild may proceed in two phases:
Phase A: prepare object graph and encoded payloads
    choose platform-specific layouts
    preserve existing unknown records
    determine all array lengths, alignments and packet sizes
    allocate records and assign new file offsets

Phase B: write and fix up references
    write record bytes and payloads
    write internal pointers and list links
    emit relocation entries for pointer-bearing fields
    write final header sizes/counts
    reparse and validate the finished binary
Keep a table such as (original_offset, new_offset, record_type) while rebuilding. That allows original cross-references and unknown pointer sites to be remapped consistently. Do not treat every 32-bit word that resembles an offset as a pointer; use the original relocation declarations and identified structure fields.
Vertex encoding and quantisation
For the documented Stories coordinate representation:
source = (decoded_position - translation) / scale * 32768.0
packed_s16 = round(source), with an explicitly checked signed-16-bit range
A real exporter must handle zero or tiny scale components, recompute bounds, use a consistent rounding rule, and verify that decoded positions remain within an acceptable error tolerance. Clamping every out-of-range coordinate without a warning silently distorts the mesh; adjust the scale/translation encoding when the format permits it.

For normals, check the target packed range and restore the correct source handedness. For UVs, respect the exact variant's multiplier and quantisation convention. For 5551 prelight, do not confuse a one-bit alpha channel with eight-bit alpha. For skin weights, preserve the supported 16-bit representation and ensure the engine-visible weights remain valid.
Why identical file size is not enough
An export matching the original byte count can still have broken pointers, strips, or bone indices. Conversely, an export with different padding can be valid if the loader accepts it and every record is correctly updated. Use semantic validation and binary comparison for unmodified model parts; treat size as one diagnostic, not the sole success criterion.
Validation and troubleshooting
Symptom	Likely first check	Why it matters
Model completely missing	Signature, class header, relocation sites, top-level clump/atomic pointer	Geometry may never be reached
Single mesh part missing	Both atomic-list cycles and source geometry pointer	List nodes may be linked to wrong parent
Geometry explodes or appears enormous	Signedness, s16 scale/translation, vertex count, byte order	Quantised positions decoded incorrectly
UVs shifted/tiling unexpectedly	MDL versus WRLD UV divisor and material multiplier	Different containers can use different UV rules
Every other strip face disappears	Strip parity, winding, backface-culling flag	Face orientation mismatches the renderer
Wrong colors or solid black	5551 channel order/alpha, BGRA versus RGBA	Console variants differ
All textures missing	Texture-list index versus WRLD ID/hash; correct CHK/XTX/TEX	Image data is usually external
Vehicle extras invisible	Extras array not traversed or wrong recolor material references	Extras are outside normal clump cycle
Wheel or door is in the wrong place	Wrong vehicle node IDs or frame basis	LCS and VCS use different ID tables
Ped in T-pose	Bind matrices, bone parameters, animation track association	Hierarchy alone is insufficient
Two stray bones / incorrect bone weights	Frame ID versus palette slot versus source index	IDs are not interchangeable indices
Ped twists or appears upside down	Double-applied transforms, wrong basis/handedness	Mesh, skeleton, animation must share coordinates
MH2 PC object corruption	Wrong +0x60 stride, index count or +0x90 format	Published size examples conflict
MH2 PC file unexpectedly small	Missing entry/object/material/UV2/skin data	Rebuilder may have dropped records
File opens in editor, fails in game	Relocation, method table, alignment, unknown fields overwritten	Previewing does not validate runtime parity


Suggested validation report
An importer/exporter can emit one record per object containing: source game/platform, container size, class, pointer count and invalid pointer sites, clump/frame/atomic totals, material/texture counts, strip/vertex/index totals, skin influences, known/unknown geometry commands, and round-trip differences. Keep offsets and raw words in diagnostic output. A plain “failed to read MDL” error is rarely useful for reverse engineering.
Acceptance tests for a rebuilt file
- Import the untouched original and record all identified structures.
- Export without edits, then reimport the result. The structure graph, mesh and IDs should remain equivalent.
- Edit one UV island, one vertex color, and one mesh part independently; verify the same counts and that unrelated records stay intact.
- Repeat with an LCS simple object, a VCS vehicle (including an extra/dummy), a standard ped with skinning, and a cutscene ped.
- Repeat separately for PS2, PSP, MH2 PC and other supported variants; passing a PS2 test is not evidence of PSP compatibility.
- When possible, test the rebuilt asset in the target game or runtime, including animation, rendering, collisions and material behavior.
Header-inspection example (Python)
The following read-only program inspects an extracted Stories ldm header, validates table placement under a stated local-file-offset assumption, and prints the raw values. It does not claim to recognise every game variant or resolve the relocated scene graph. It does not modify or write the input.
import argparse
import struct
from pathlib import Path


def read_u16(data, offset):
    if offset < 0 or offset + 2 > len(data):
        raise ValueError(f"u16 exceeds file boundary at 0x{offset:X}")
    return struct.unpack_from("<H", data, offset)[0]


def read_u32(data, offset):
    if offset < 0 or offset + 4 > len(data):
        raise ValueError(f"u32 exceeds file boundary at 0x{offset:X}")
    return struct.unpack_from("<I", data, offset)[0]


def inspect_stories_header(data):
    if len(data) < 0x20:
        raise ValueError("File is shorter than a Stories MDL header (0x20 bytes)")

    signature = data[0x00:0x04]
    reserved = read_u32(data, 0x04)
    dump_size = read_u32(data, 0x08)
    data_size = read_u32(data, 0x0C)
    relocation_value = read_u32(data, 0x10)
    relocation_count = read_u32(data, 0x14)
    methods_value = read_u32(data, 0x18)
    virtual_method_count = read_u16(data, 0x1C)
    render_method_count = read_u16(data, 0x1E)

    print(f"File bytes:           {len(data)}")
    print(f"Raw signature:        {signature!r} / {signature.hex(' ')}")
    print(f"Reserved:             0x{reserved:08X}")
    print(f"Declared dump size:   {dump_size} (0x{dump_size:X})")
    print(f"Declared data size:   {data_size} (0x{data_size:X})")
    print(f"Relocation value:     0x{relocation_value:08X}")
    print(f"Relocation count:     {relocation_count}")
    print(f"Methods value:        0x{methods_value:08X}")
    print(f"Virtual methods:      {virtual_method_count}")
    print(f"Rendering methods:    {render_method_count}")

    if dump_size != len(data):
        print("Note: declared dump size differs from extracted file length")

    if relocation_value < len(data) and relocation_count <= len(data) // 4:
        table_end = relocation_value + relocation_count * 4
        if table_end <= len(data):
            print(f"Relocation table candidate: 0x{relocation_value:X}..0x{table_end:X}")
        else:
            print("Relocation table candidate exceeds the file")
    else:
        print("Relocation value is not a plain file offset under this assumption")

    if methods_value >= len(data):
        print("Methods value is not a plain file offset under this assumption")


def main():
    parser = argparse.ArgumentParser(description="Inspect a Stories MDL header")
    parser.add_argument("mdl_file", type=Path, help="Path to the extracted MDL file")
    arguments = parser.parse_args()

    data = arguments.mdl_file.read_bytes()
    inspect_stories_header(data)


if __name__ == "__main__":
    main()
Run it with python mdl_header_inspector.py your_model.mdl after saving the fenced code as mdl_header_inspector.py. The signature is deliberately printed as raw bytes rather than forced into an assumed casing, and the relocation-table range is explicitly labelled a candidate because not all pointer-base conventions are established here.
Related Leeds formats
The surrounding file set changes by game and platform. Common Leeds-family extensions include:
Extension	Use
.mdl	Stories/Chinatown Wars model data and Leeds-derived model records
.dff	Manhunt 2 PS2/PSP model files; Leeds-derived, not ordinary RenderWare DFF
.wrld	Stories streamed world/model geometry
.lvz	Stories streamed world/level archive data
.wbl	Chinatown Wars world/block data
.bsp	Leeds-family world/scene data on supported titles/platforms
.chk, .xtx, .tex	Leeds texture containers, game/platform dependent
.anim	Leeds animation clips
.col2	Collision data
.dtz	Stories runtime-data archive containing model/resource metadata and embedded objects
.img, .dir	Archive/index pair used by GTA titles
.scm	GTA mission/script bytecode
.gxt	Text/localization database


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
Related tools and research programs include:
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
Undocumented fields
The following areas need additional byte-level samples and independently verified tests. A field marked unknown is not automatically padding, zero, or safe to discard.
Area	What remains to establish	Useful evidence
Stories relocation	Exact pointer-site entry width/base and loading adjustments for each build	Raw header, relocation table, loader disassembly or a round-trip sample
Stories method table	Full method entry structure and rendering-method ID meanings	Atomics with known render behavior, method-table values
PSP geometry	Complete per-class vertex declarations and byte layout	PSP simple/ped/vehicle/cutscene file pairs and decoded screenshots
Geometry flags	Complete bit meanings and how they select attributes	Same model across builds and controlled single-bit changes
PS2 command packets	Full command semantics, alignment and unusual block ordering	Raw aligned packet dumps plus an independent decoder
PS2 skinning	Reserved influence byte meaning, palette relationship, use of 16-bit weight encoding across all models	Unmodified ped bytes, known weights and frame palette
Bone parameters	Full per-bone record layout and inverse-bind linkage	Matched skeleton/ANIM samples
Frame semantics	Meaning of all second matrices in every model class	Static, ped and cutscene reference models
Vehicle / cutscene flags	All detachable-part, hierarchy and render flags	Same part in multiple states and retail behavior
CTW	CTW PSP/DS MDL/WBL variants and model/texture mappings	Extracted matching archive and rendered reference
MH2 PC vertex strides	Published format-ID stride contradictions	Actual geometry buffers with +0x60 and +0x90 values
MH2 PS2/PSP/Wii	Complete console model record structures and packing	Paired original models per platform
WRLD / LVZ	All material-size variations and exact culling/strip-size semantics	World sectors with verifiable strip boundaries
DTZ	Embedded object boundaries and pointer/resource mapping	Container entry plus extracted object data


How to contribute a verified field
For a new structure or a correction, provide game, platform, model class, byte offset, field width, endian, a raw hex sample, the decoded value, and a repeatable validation test. For an inferred field, explain the alternative interpretations and why the proposed one fits the sample. A patch that works on one ped or one vehicle is useful evidence, but should not be promoted to a universal format rule until tested more broadly.
Sources, research history and further reading
This article consolidates the previous [BLeeds MDL wiki](https://github.com/spicybung/BLeeds/wiki/MDL) notes and extends them with cross-checks and explicit cautions about incomplete or internally inconsistent layouts. Specific technical references:
- BLeeds MDL wiki — original Leeds MDL documentation; this revision preserves its primary offsets and scope while reorganising and correcting selected sections.
- [AK-73 / Alex's PS2 Stories MDL importer (source)](https://github.com/spicybung/MDL_importer) — early LCS/VCS PS2 importer; includes section markers, frame traversal, strip parsing, bone-ID arrays and the historical packed-weight decoder.
- [AK-73's original importer release](https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html) — historical description of supported PS2 importing and its limitations.
- [Grand Theft Wiki — Leeds Engine](https://www.grandtheftwiki.com/Leeds_Engine) — RenderWare-to-Rsl object relationships and the Stories relocated-file design.
- [Manhunt 2 MDL Format — technical specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) — MH2 PC entry index, bone records, material/geometry headers and known vertex-format IDs. Note: its nominal vertex-size table and some field-offset tables disagree; this page does not hide that discrepancy.
- [Manhunt Wiki — MDL](https://manhuntgame.fandom.com/wiki/MDL) — PC MH2 model-file locations, examples and tool references.
- [MDL Viewer 0.2.3 (PSP Stories)](https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html) — additional evidence of practical PSP VCS simple-object viewing and stated limitations for other model classes.
Research credit: J-Fox (early PSP work), AK-73/Alex (PS2 importer and format research), and the GTA Stories, Manhunt and broader modding communities who have preserved format information and tools. Attribution to research does not imply endorsement of unverified byte interpretations.<html>
<body>
<!--StartFragment--><h1>MDL</h1><p><strong>MDL</strong> is a Rockstar Leeds-family model format used in <strong>Grand Theft Auto: Liberty City Stories (LCS)</strong>, <strong>Grand Theft Auto: Vice City Stories (VCS)</strong>, and related model systems found in <strong>Grand Theft Auto: Chinatown Wars (CTW)</strong> and <strong>Manhunt 2 (MH2)</strong>. The name covers <strong>several related but binary-incompatible layouts</strong> rather than one universal file specification.</p><p>The best-documented Stories variants are relocatable, compacted runtime objects. They contain pointers and linked structures for frames, atomics, clumps, textures, geometry and—in skinned models—bone data. Unlike a conventional model file containing only a list of meshes, a Stories MDL is close to the scene objects used by the Leeds renderer.</p><p><strong>Do not identify a model solely by its <code dir="ltr">.mdl</code> extension.</strong> LCS/VCS on PS2 and PSP, MH2 on PC, and MH2's console <code dir="ltr">.dff</code> files need different readers. WRLD/LVZ geometry is documented here because it shares Leeds concepts and some decoding rules; <strong>a WRLD record is not a standard MDL material or geometry record</strong>.</p><p>The name is unrelated to Quake, GoldSrc, Source, or other formats also called MDL. The Leeds scene graph is RenderWare-derived, but its platform geometry and relocated binary records differ from an ordinary RenderWare DFF. This page uses the familiar names <em>clump</em>, <em>frame</em>, and <em>atomic</em> alongside their related <code dir="ltr">Rsl</code> terminology.</p><blockquote><p><strong>Research note:</strong> Exact layouts are specified below where they are available. Unknown fields, uncertain pointer bases, console variations, and suspected semantics are explicitly distinguished from documented observations. No unknown byte should be rewritten merely because an importer does not use it.</p></blockquote><h2>Contents</h2><ol start="1"><li><a href="#scope-terminology-and-research-status"><span><span>Scope, terminology and research status</span></span></a></li><li><a href="#platform-and-game-coverage"><span><span>Platform and game coverage</span></span></a></li><li><a href="#binary-layout-conventions"><span><span>Binary layout conventions</span></span></a></li><li><a href="#identification-and-structure-size-reference"><span><span>Identification and structure-size reference</span></span></a></li><li><a href="#binary-breakdown"><span><span>Binary breakdown</span></span></a></li><li><a href="#per-game-notes"><span><span>Per-game notes</span></span></a></li><li><a href="#general-information"><span><span>General information</span></span></a></li><li><a href="#high-level-structure"><span><span>High-level structure</span></span></a></li><li><a href="#object-relationships-and-linked-lists"><span><span>Object relationships and linked lists</span></span></a></li><li><a href="#dump-container-header"><span><span>Dump-container header</span></span></a></li><li><a href="#pointer-relocation-and-method-tables"><span><span>Pointer relocation and method tables</span></span></a></li><li><a href="#relocation-reading-validating-rebuilding"><span><span>Relocation: reading, validating, rebuilding</span></span></a></li><li><a href="#model-class-headers"><span><span>Model-class headers</span></span></a></li><li><a href="#clump-structure"><span><span>Clump structure</span></span></a></li><li><a href="#frame-structure"><span><span>Frame structure</span></span></a></li><li><a href="#atomic-structure"><span><span>Atomic structure</span></span></a></li><li><a href="#texture-list-structure"><span><span>Texture list structure</span></span></a></li><li><a href="#geometry-header"><span><span>Geometry header</span></span></a></li><li><a href="#material-list"><span><span>Material list</span></span></a></li><li><a href="#geometry-layout"><span><span>Geometry layout</span></span></a></li><li><a href="#triangle-strips-winding-and-degenerates"><span><span>Triangle strips, winding and degenerates</span></span></a></li><li><a href="#skinning-and-animation-related-data"><span><span>Skinning and animation-related data</span></span></a></li><li><a href="#coordinate-and-matrix-notes"><span><span>Coordinate and matrix notes</span></span></a></li><li><a href="#manhunt-2-mdl-version"><span><span>Manhunt 2 MDL version</span></span></a></li><li><a href="#recommended-importer-workflow"><span><span>Recommended importer workflow</span></span></a></li><li><a href="#rebuilding-and-exporting-mdl"><span><span>Rebuilding and exporting MDL</span></span></a></li><li><a href="#validation-and-troubleshooting"><span><span>Validation and troubleshooting</span></span></a></li><li><a href="#header-inspection-example-python"><span><span>Header-inspection example (Python)</span></span></a></li><li><a href="#related-leeds-formats"><span><span>Related Leeds formats</span></span></a></li><li><a href="#undocumented-fields"><span><span>Undocumented fields</span></span></a></li><li><a href="#sources-research-history-and-further-reading"><span><span>Sources, research history and further reading</span></span></a></li></ol><h2>Scope, terminology and research status</h2><p>This page is a <strong>binary-format reference</strong> intended for hex inspection, extraction, import/export tools, and verification against original game assets. It covers the known Stories <code dir="ltr">ldm</code> dump container and object structures, selected compact world geometry, and the PC Manhunt 2 indexed model records. It does <strong>not</strong> claim a complete specification for CTW, MH2 Wii, every PSP model class, or every renderer method.</p><h3>Status labels</h3><div><div><div>
Label | Meaning
-- | --
Documented | Field location or representation appears in the supplied research and/or existing importer code.
Cross-checked | Supported by original importer code or another published technical reference, where cited. Binary-sample validation may still be pending.
Inferred | Follows from related fields, byte arithmetic, or generic data-structure behavior; still requires a model sample to verify.
Unknown | Preserve the original value or bytes when modifying a file.

</div></div></div><h3>How to contribute a verified field</h3><p>For a new structure or a correction, provide <strong>game, platform, model class, byte offset, field width, endian, a raw hex sample, the decoded value, and a repeatable validation test</strong>. For an inferred field, explain the alternative interpretations and why the proposed one fits the sample. A patch that works on one ped or one vehicle is useful evidence, but should not be promoted to a universal format rule until tested more broadly.</p><h2>Sources, research history and further reading</h2><p>This article consolidates the previous BLeeds MDL wiki notes and extends them with cross-checks and explicit cautions about incomplete or internally inconsistent layouts. Specific technical references:</p><ul><li><a href="https://github.com/spicybung/BLeeds/wiki/MDL"><span><span>BLeeds MDL wiki</span></span></a> — original Leeds MDL documentation; this revision preserves its primary offsets and scope while reorganising and correcting selected sections.</li><li><a href="https://github.com/spicybung/MDL_importer"><span><span>AK-73 / Alex's PS2 Stories MDL importer (source)</span></span></a> — early LCS/VCS PS2 importer; includes section markers, frame traversal, strip parsing, bone-ID arrays and the historical packed-weight decoder.</li><li><a href="https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html"><span><span>AK-73's original importer release</span></span></a> — historical description of supported PS2 importing and its limitations.</li><li><a href="https://www.grandtheftwiki.com/Leeds_Engine"><span><span>Grand Theft Wiki — Leeds Engine</span></span></a> — RenderWare-to-Rsl object relationships and the Stories relocated-file design.</li><li><a href="https://sor3nt.github.io/MH2_MDL_Format_Documentation.html"><span><span>Manhunt 2 MDL Format — technical specification</span></span></a> — MH2 PC entry index, bone records, material/geometry headers and known vertex-format IDs. <strong>Note:</strong> its nominal vertex-size table and some field-offset tables disagree; this page does not hide that discrepancy.</li><li><a href="https://manhuntgame.fandom.com/wiki/MDL"><span><span>Manhunt Wiki — MDL</span></span></a> — PC MH2 model-file locations, examples and tool references.</li><li><a href="https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html"><span><span>MDL Viewer 0.2.3 (PSP Stories)</span></span></a> — additional evidence of practical PSP VCS simple-object viewing and stated limitations for other model classes.</li></ul><p><strong>Research credit:</strong> J-Fox (early PSP work), AK-73/Alex (PS2 importer and format research), and the GTA Stories, Manhunt and broader modding communities who have preserved format information and tools. Attribution to research does not imply endorsement of unverified byte interpretations.</p><!--EndFragment-->
</body>
</html>MDL
MDL is a Rockstar Leeds-family model format used in Grand Theft Auto: Liberty City Stories (LCS), Grand Theft Auto: Vice City Stories (VCS), and related model systems found in Grand Theft Auto: Chinatown Wars (CTW) and Manhunt 2 (MH2). The name covers several related but binary-incompatible layouts rather than one universal file specification.

The best-documented Stories variants are relocatable, compacted runtime objects. They contain pointers and linked structures for frames, atomics, clumps, textures, geometry and—in skinned models—bone data. Unlike a conventional model file containing only a list of meshes, a Stories MDL is close to the scene objects used by the Leeds renderer.

Do not identify a model solely by its .mdl extension. LCS/VCS on PS2 and PSP, MH2 on PC, and MH2's console .dff files need different readers. WRLD/LVZ geometry is documented here because it shares Leeds concepts and some decoding rules; a WRLD record is not a standard MDL material or geometry record.

The name is unrelated to Quake, GoldSrc, Source, or other formats also called MDL. The Leeds scene graph is RenderWare-derived, but its platform geometry and relocated binary records differ from an ordinary RenderWare DFF. This page uses the familiar names clump, frame, and atomic alongside their related Rsl terminology.
Research note: Exact layouts are specified below where they are available. Unknown fields, uncertain pointer bases, console variations, and suspected semantics are explicitly distinguished from documented observations. No unknown byte should be rewritten merely because an importer does not use it.

Contents
1. [Scope, terminology and research status](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#scope-terminology-and-research-status)
2. [Platform and game coverage](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#platform-and-game-coverage)
3. [Binary layout conventions](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#binary-layout-conventions)
4. [Identification and structure-size reference](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#identification-and-structure-size-reference)
5. [Binary breakdown](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#binary-breakdown)
6. [Per-game notes](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#per-game-notes)
7. [General information](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#general-information)
8. [High-level structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#high-level-structure)
9. [Object relationships and linked lists](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#object-relationships-and-linked-lists)
10. [Dump-container header](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#dump-container-header)
11. [Pointer relocation and method tables](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#pointer-relocation-and-method-tables)
12. [Relocation: reading, validating, rebuilding](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#relocation-reading-validating-rebuilding)
13. [Model-class headers](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#model-class-headers)
14. [Clump structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#clump-structure)
15. [Frame structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#frame-structure)
16. [Atomic structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#atomic-structure)
17. [Texture list structure](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#texture-list-structure)
18. [Geometry header](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#geometry-header)
19. [Material list](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#material-list)
20. [Geometry layout](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#geometry-layout)
21. [Triangle strips, winding and degenerates](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#triangle-strips-winding-and-degenerates)
22. [Skinning and animation-related data](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#skinning-and-animation-related-data)
23. [Coordinate and matrix notes](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#coordinate-and-matrix-notes)
24. [Manhunt 2 MDL version](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#manhunt-2-mdl-version)
25. [Recommended importer workflow](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#recommended-importer-workflow)
26. [Rebuilding and exporting MDL](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#rebuilding-and-exporting-mdl)
27. [Validation and troubleshooting](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#validation-and-troubleshooting)
28. [Header-inspection example (Python)](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#header-inspection-example-python)
29. [Related Leeds formats](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#related-leeds-formats)
30. [Undocumented fields](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#undocumented-fields)
31. [Sources, research history and further reading](https://github.com/spicybung/BLeeds/wiki/MDL/_edit#sources-research-history-and-further-reading)
Scope, terminology and research status
This page is a binary-format reference intended for hex inspection, extraction, import/export tools, and verification against original game assets. It covers the known Stories ldm dump container and object structures, selected compact world geometry, and the PC Manhunt 2 indexed model records. It does not claim a complete specification for CTW, MH2 Wii, every PSP model class, or every renderer method.
Status labels
Label	Meaning
Documented	Field location or representation appears in the supplied research and/or existing importer code.
Cross-checked	Supported by original importer code or another published technical reference, where cited. Binary-sample validation may still be pending.
Inferred	Follows from related fields, byte arithmetic, or generic data-structure behavior; still requires a model sample to verify.
Unknown	Preserve the original value or bytes when modifying a file.


All offsets in a structure table refer to the beginning of that structure unless a different origin is stated. A field called a pointer may be a file-local address before relocation and a runtime address afterward. A field called a jump or offset may have a different origin. Do not silently substitute one for the other.
Rsl and RenderWare names
The Stories engine uses Rsl-prefixed data types analogous to parts of RenderWare. The mapping below is useful when comparing reverse-engineering notes and code; it does not imply binary compatibility.
Familiar term	Leeds / Rsl term	Purpose
RwFrame	RslNode	Transform and hierarchy node
RpAtomic	RslElement	Renderable geometry attachment
RpClump	RslElementGroup	Group of frames and atomics
RwTexDictionary	RslTexList	Texture lookup/list
RpHAnim	RslTAnim	Animated hierarchy/tree


A full explanation of this relationship is available in [Grand Theft Wiki's Leeds Engine article](https://www.grandtheftwiki.com/Leeds_Engine).
File-family boundaries
Three separate layers are repeatedly called “MDL data” in tooling:
1. The outer file/container (dump header, relocations, method-table metadata, entry indices).
2. The engine objects (model class, clump, frames, atomics, texture list, geometry objects and material objects).
3. The geometry payload (tri-strip descriptors, PS2 VIF-like blocks, PSP arrays, or MH2 PC vertex/index buffers).
Distinguish these layers before applying any offset from the tables below. For example, a 0x20-byte tri-strip material descriptor and a separate engine material object are not interchangeable.
Platform and game coverage
The Leeds model family is not one single byte-for-byte format. The same object concepts recur across games, but the surrounding container, frame layout, material rows, geometry payloads, texture references, and animation/skinning data vary by game and platform.
Game	Platform	Model/container forms covered here	Main differences
Grand Theft Auto: Liberty City Stories	PSP	MDL, WRLD/LVZ-related model data	PSP geometry arrays, compact material rows, PSP-specific frame layout
Grand Theft Auto: Liberty City Stories	PS2	MDL, WRLD/LVZ-related model data	PS2 VIF-like tri-strip blocks, LCS-specific frame field positions, 22-byte WRLD material rows
Grand Theft Auto: Liberty City Stories	Android/iOS	Runtime-converted Leeds geometry	Mobile releases retain Leeds-derived data but convert console-oriented geometry for the mobile renderer at runtime; do not treat mobile assets as raw PSP/PS2 MDL files
Grand Theft Auto: Vice City Stories	PSP	MDL, WRLD/LVZ-related model data	PSP geometry arrays, VCS frame layout, 24-byte WRLD rows
Grand Theft Auto: Vice City Stories	PS2	MDL, WRLD/LVZ-related model data	PS2 VIF-like tri-strip blocks, VCS vehicle header and frame layout, 24-byte WRLD material rows
Grand Theft Auto: Chinatown Wars	PSP	Leeds-derived MDL/WBL model data	Uses Leeds-derived object and world formats; platform-specific structures must be parsed separately from Stories
Grand Theft Auto: Chinatown Wars	Nintendo DS	Leeds-derived model/world data	DS data is not layout-compatible with PSP Stories MDL; WBL/world and model data use DS-specific storage
Manhunt 2	PS2	Leeds-derived model data stored with .DFF extension	Leeds object model with PS2-specific geometry; not a normal RenderWare DFF
Manhunt 2	PSP	Leeds-derived model data stored with .DFF extension	Leeds object model with PSP-specific geometry; not a normal RenderWare DFF
Manhunt 2	PC	MDL-style Leeds model data	Explicit indexed geometry, per-vertex packed attributes, PC-specific header and material records
Manhunt 2	Wii	Leeds-derived model data	Wii-specific geometry and platform packing; do not reuse PC/PS2/PSP vertex readers


The extension alone is not enough to identify the binary layout. Game and platform must be known before parsing geometry.
Binary layout conventions
Unless a section states otherwise, offsets are relative to the start of the structure being described.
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
Stories and the documented Manhunt 2 PC structures use little-endian multi-byte values. Stories MDL files are relocatable dumps: pointer-bearing fields are listed in the relocation table and fixed by the loader after the dump is placed in memory.

An offset written as 0x14 is hexadecimal; a size such as 20 bytes is decimal unless prefixed with 0x. On disk, the 32-bit value 0x6C018000 is represented by the four bytes 00 80 01 6C in little-endian order. The raw bytes 6C 01 80 00 are not the same word.
Term	Meaning in this page
File offset	Absolute byte position from the beginning of the extracted file.
Relative offset	Byte displacement from an explicitly stated structure, table or payload base.
Pointer site	Location of a 32-bit pointer field, which can be listed in a relocation table.
Pointer target	Location that a resolved pointer references.
List link	Address of a next/previous link embedded within an object; may not point to the object's first byte.
Vertex index	Entry in a vertex array; not a byte offset or a bone ID.
Bone ID / skin index	Distinct possible identifiers: the frame's animation ID need not equal its position in a palette.


Identification and structure-size reference
Known structure sizes
The following sizes apply to the specific variants identified in the right column. They are not universal for the whole Leeds family.
Structure	Size	Notes
Stories MDL dump header	0x20 (32 bytes)	File-level header
Stories clump	0x10 (16 bytes)	Including linked-list head
Stories atomic	0x34 (52 bytes)	Two embedded doubly-linked-list nodes
LCS PS2 frame	0xAC (172 bytes)	Last documented field at 0xA8
LCS PSP / VCS PSP / VCS PS2 frame	0xB0 (176 bytes)	Last documented field at 0xAC
Stories texture-list header	0x20 (32 bytes)	Includes inverse-matrix pointer
Stories geometry payload header	0x40 (64 bytes)	Scale, translation, bounds, counts
Standard Stories MDL strip-material descriptor	0x20 (32 bytes)	Last two-byte field starts at 0x1E
LCS PS2 WRLD material row	22 bytes	Compact world descriptor
VCS PS2 / VCS PSP WRLD material row	24 bytes	Compact world descriptor
LCS PSP WRLD material row	10 or 24 bytes	Depends on material-list header
MH2 PC per-object geometry header	0xB4 (180 bytes)	Not the same as a Stories header
MH2 PC material range descriptor	0x2C (44 bytes)	Index ranges and bounding box


Corrected size: Older copies of this wiki describe the normal Stories MDL strip-material descriptor as 28 bytes, but their own field table ends at 0x1F; it is 32 bytes, not 28. Using 28 would desynchronise every descriptor following the first.
Legacy Stories section identifiers
Values used by the preserved [AK-73 MDL importer source](https://github.com/spicybung/MDL_importer) when recognising sections:
Object	LCS	VCS
Clump	0x00000002	0x0000AA02
Atomic (observed variants)	0x01050001, 0x01000001	0x0004AA01


These are recognition values, not a complete registry of possible section codes. Do not hard-fail on a previously unseen value without checking the game, version, and surrounding pointers.
Selecting a reader
1. Record game and platform from the archive/source the file came from; do not infer platform only from extension.
2. Check the raw signature and outer container. The Stories format described below reports ldm; MH2 PC has its own outer file header, documented separately.
3. Find the model class (simple, vehicle, ped, cutscene) from the surrounding resource metadata where available.
4. Select the matching frame layout and geometry decoder.
5. Only then follow materials, strips, bones, and texture references.
A plausible section ID or valid pointer by itself is not enough to establish the file variant.
Binary breakdown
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
Platform-specific geometry summary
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
Per-game notes
Liberty City Stories
LCS PSP and PS2 share the same high-level Leeds object model but use different geometry layouts. Do not pass PSP geometry through the PS2 block parser.

The LCS PS2 frame layout places the bone ID at 0x9C, bone-parameter pointer at 0xA0, frame-name pointer at 0xA4, and vehicle information-node ID at 0xA8.

The LCS PSP layout uses the later frame arrangement shared with VCS: 0x9C alignment/reserved, bone ID at 0xA0, bone-parameter pointer at 0xA4, frame-name pointer at 0xA8, and vehicle information-node ID at 0xAC.

LCS PS2 WRLD material rows are 22 bytes. LCS PSP WRLD rows are 10 or 24 bytes depending on the WRLD material-list header.
Vice City Stories
VCS PSP and PS2 use the later frame arrangement described above. VCS vehicle headers also differ from LCS: the primary recolor-material pointer array has 30 entries instead of 25.

VCS PS2 WRLD material rows are 24 bytes. The first 32-bit value contains strip size/count information and its low bit carries the current strip's backface-culling state.

VCS PSP WRLD rows are 24 bytes.
Chinatown Wars
Chinatown Wars uses Leeds-derived model and world data, including MDL/WBL-related structures, but it must not be parsed as LCS or VCS solely because names and high-level object concepts overlap.

The PSP version and Nintendo DS version require separate platform handlers. Their world/model geometry storage is platform-specific. Shared names such as frames, materials, model records, or world blocks do not imply matching field offsets or vertex payloads.

Where a Chinatown Wars field is not documented here, the parser should preserve the raw bytes and identify the game/platform rather than forcing a Stories structure over the data.
Manhunt 2
Manhunt 2 keeps the Leeds-style high-level object model but changes the model container and geometry storage by platform.

The PS2 and PSP versions use the .DFF extension for model files, but those files are not ordinary RenderWare DFFs. They belong to the Leeds-derived model family.

The PC version uses an indexed geometry layout with a 180-byte geometry header, 44-byte material rows, a 16-bit polygon-index table, and interleaved vertex records controlled by stride and vertex-parameter flags.

The Wii version has its own platform geometry and packing. Do not reuse the PC, PS2, or PSP vertex reader for Wii files.
General information
Early PSP MDL research is credited to J-Fox, whose private viewer reportedly read model structures, geometry, UVs and texture data from *.chk files. The original viewer and a byte-level specification are not included with this article; treat functionality described here as historical research context.

The PS2 version was researched by AK-73 (Alex), who released a 3ds Max/MaxScript importer for PS2 LCS/VCS MDL. Its preserved source documents several practical parsing decisions, including section identifiers, strip decoding, frame names, and packed skin values. The importer does not claim comprehensive PSP support.

MDL is a compact engine object dump rather than a simple mesh container. It stores linked objects, relocated pointers, clumps, frames, atomics, materials, geometry streams, texture references, and, for characters, skeleton and skinning data.
High-level structure
A normal MDL file is built from these major parts:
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
The exact order depends on platform and model class, but the same object concepts repeat:
Clump
  Frame hierarchy
  Atomic list
    Atomic
      Parent Frame
      Geometry
      Material list
      Tri-strip data
Static-object models contain one or more atomics and their geometry. For vehicles, the MDL also contains dummy frames, detachable parts, extra atomics, and material pointers for primary and secondary recoloring. For peds and cutscene models, the MDL contains frame/bone information, inverse bone matrices, and vertex skinning data.
Object relationships and linked lists
The clump/frame/atomic relationship is a graph, not one flat array. In typical Stories models:
Model class header
    |
    +-- Clump --------------------------+
    |      |                            |
    |      +-- root Frame               +-- Atomic list
    |               |                           |
    |               +-- child Frame             +-- Atomic
    |               |       |                        +-- parent Frame
    |               |       +-- attached Atomics      +-- Geometry
    |               +-- sibling Frame                      +-- materials
    |                                                      +-- geometry payload
    +-- texture / bone data (depending on model and class)
A frame owns zero or more atomics. A clump owns its own list of atomics. The same atomic is linked into both lists through different pairs of fields. Following clump links when reconstructing frame attachments, or treating an interior list-link pointer as an object-header pointer, will produce wrong geometry associations.
Embedded link offsets
List	Head or sentinel	Next/previous fields inside an atomic	Recover atomic base from link pointer
Frame → atomics	frame + 0x08	atomic + 0x08, atomic + 0x0C	link_address - 0x08
Clump → atomics	clump + 0x08	atomic + 0x1C, atomic + 0x20	link_address - 0x1C


The subtraction assumes the link pointer addresses the embedded next-link field, as described by the documented tables. Check both forward and backward links against a real file before changing them.
List traversal
For an empty list, its first and last links can point back to the list head. For a nonempty list:
head = clump_address + 0x08
link = read_pointer(head)
seen = empty set

while link != head:
    reject link if outside the model or already visited
    atomic_address = link - 0x1C
    read and validate the atomic at atomic_address
    link = read_pointer(atomic_address + 0x1C)
This is conceptual post-relocation pseudocode. The exact operation for converting stored pointer values to a file address must be established from the dump's relocation convention first. Real code should additionally verify that next.prev and prev.next agree and stop on cycles/invalid pointers.
Why source-object boundaries matter
A material pointer may point to a material object, a strip descriptor may contain a texture-list index, and a WRLD row may store a texture ID/hash. All three can eventually select a texture, but they are not the same kind of reference. Keep these distinctions in import/export data structures.
Dump-container header
Stories MDL files begin with a dump-container header. The reported stored signature is ldm (a byte-level variant of the MDL identifier). Validate the actual four bytes against samples from the targeted game; do not compare a reversed integer spelling without accounting for endianness and casing.
0x00  4b: signature "ldm"
0x04  4b: zero
0x08  4b: size of the MDL dump-container
0x0C  4b: size of the data inside the MDL container
0x10  4b: pointer to the pointer relocation table
0x14  4b: number of pointers in the pointer relocation table
0x18  4b: pointer to the methods table
0x1C  2b: number of pointers in the first methods-table section
0x1E  2b: number of pointers in the second methods-table section
Many fields in the dump are local pointer values rather than ordinary standalone file offsets. The loader fixes those pointer fields through the relocation table after the dump is loaded.
Pointer relocation and method tables
The pointer relocation table stores the locations of pointer fields inside the file. When the game loads the MDL, these fields are adjusted from file-local pointer values into global memory addresses.

The methods table is split into two sections:
Section 1: virtual methods
Section 2: rendering methods
Virtual methods are mostly associated with DTZ data. Rendering methods are present in MDL and DTZ data and are connected to the rendering method field inside Atomic.

The second methods-table section is especially relevant to atomics. Each atomic has a rendering method ID at offset 0x24. That value controls how the engine interprets and renders the atomic's geometry.
Relocation: reading, validating, rebuilding
Relocation is a list of pointer-field positions, not a list of every object and not necessarily a list of target offsets. Each listed site contains an address value that the loader fixes when the dump is placed in memory.
Inspecting a relocation table
A robust reader should record both the raw 32-bit pointer value and its resolved file offset (if resolvable). This allows unchanged portions of a model to be written back without destroying information.
read dump header
read relocation count and table location
validate: table_bytes = relocation_count * entry_width
for every relocation entry:
    obtain pointer-field location using the file's verified relocation base
    validate pointer-field location + 4 <= container boundary
    read original pointer value
    record (site, raw_value, resolved_target, pointer_base_rule)
entry_width and pointer_base_rule must be confirmed from a known sample or matching reader. The known header gives counts and table pointers, but does not by itself prove the address-origin rule for all builds. In particular, do not automatically add 0x20 or the runtime load base to every number.
Writing a relocated model
When a geometry buffer, frame, or string moves, two things can change: the pointer value stored at each referencing site and the relocation-table entry that identifies the pointer field. Conversely, numeric IDs, packed colors, indices, and ordinary strip counts are not relocation sites merely because they are 32-bit values.

Rebuilding should follow these invariants:
- The relocation table identifies exactly those pointer fields that require loader adjustment (including newly created links).
- Every non-null resolved pointer lands within its allowed target region and meets the target's alignment requirements.
- A frame/atomic/clump list uses link addresses, not simply object-header addresses.
- Moving an object does not invalidate any inbound pointer, sibling/child link, extra atomic, texture reference, or bone-pointer reference.
- Table size, counts, padding, container length, and model-size fields are regenerated coherently.
- The model remains readable without relying on identical object positions to the original file.
Method tables
The two method-table counts in the dump header refer to virtual-method and rendering-method entries. The Atomic + 0x24 rendering-method value is not a texture ID. Unknown entries must be preserved verbatim during edits. A plausible range or matching file size does not make a newly invented render-method ID valid.
Model-class headers
The structure immediately after the container/relocation setup depends on the model class. The model class is also tied to the IDE entry that references the MDL. A file containing a simple object is not arranged the same way as a vehicle, ped, or cutscene model.
Simple object header
Simple-object MDLs contain an array of pointers to model atomics. The count is not stored directly in this small header; it is defined by the model's IDE data.
0x00  Xb: array of pointers to model atomics
A simple object contains one or more atomics. Multiple atomics represent separate mesh parts under the same model definition.
Vehicle header
Vehicle MDLs contain a pointer to the main clump, a list of extras, and material pointer arrays used for car recoloring.
Liberty City Stories vehicle header
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  100b: 25 pointers to materials recolored by the primary color
0x70  100b: 25 pointers to materials recolored by the secondary color
Vice City Stories vehicle header
0x00  4b: pointer to Clump
0x04  4b: number of extras
0x08  4b: pointer to an array of pointers to extra model Atomics
0x0C  120b: 30 pointers to materials recolored by the primary color
0x84  100b: 25 pointers to materials recolored by the secondary color
The VCS header has a larger primary-color material array. Vehicle extras are separate atomics and do not belong to the main clump's normal atomic cycle.
Version	Primary array	Secondary array	Last documented header byte	Minimum documented size
LCS	25 × u32	25 × u32	0xD3	0xD4 (212)
VCS	30 × u32	25 × u32	0xE7	0xE8 (232)


The array slots hold material pointers, not RGB color values. Null slots and unused entries should be preserved, as should the order of extras, clump-linked atomics, and detachable-part nodes. These are documented minimum sizes, not proof that every vehicle file ends its class header at this boundary.
Ped header
Ped MDLs contain a collision pointer and a clump pointer.
0x00  4b: pointer to collision data, embedded in the MDL on standard ped files
0x04  4b: pointer to Clump
Peds use the clump frame hierarchy as a skeleton. Geometry is attached through atomics and animated through the skinning data in the geometry stream. Bone IDs, bone parameters, inverse bind matrices, and skin blocks must be interpreted together.
Cutscene ped and cutscene object header
Cutscene peds and cutscene objects use a compact header that directly stores or points into clump data.
0x00  16b: Clump data
Cutscene models use the same frame, bone, and skinning concepts as normal peds, with model-specific structure and bone sets.
Clump structure
The clump is the top-level scene object for a model. It owns the root frame and the list of atomics attached to the clump.
0x00  4b: section ID
0x04  4b: pointer or jump to the main frame / root frame

Clump-Atomic cycle:
0x08  4b: pointer to the Clump-Atomic link of the first Atomic
0x0C  4b: pointer to the Clump-Atomic link of the last Atomic
The clump-atomic cycle is a double-linked list. If no atomics are attached, the first and last atomic pointers point back to the cycle structure itself.

An equivalent clump-atomic link exists inside each atomic. This allows the engine to walk from the clump to each atomic and from each atomic back through the clump-owned list.

Vehicle extras are an exception. They are loaded separately and do not participate in the main model clump's clump-atomic cycle.
Frame structure
Frames form a model hierarchy. Static objects use frames as transforms; vehicles use them for mesh parts and dummy nodes; peds and cutscene models use them as bones. Each frame also owns an atomic-list head at +0x08.
Frame-layout comparison
Field	LCS PS2	LCS PSP / VCS PSP / VCS PS2
Section ID	0x00	0x00
Parent pointer	0x04	0x04
Atomic-list head	0x08	0x08
Local matrix	0x10	0x10
Global / second matrix	0x50	0x50
Child / sibling / root	0x90 / 0x94 / 0x98	Same
Reserved or bone ID	Bone ID 0x9C	Reserved 0x9C
Bone ID	0x9C	0xA0
Bone parameters	0xA0	0xA4
Name pointer	0xA4	0xA8
Vehicle node ID	0xA8	0xAC
Documented total size	0xAC	0xB0


Do not use one fixed offset for bone IDs and frame names across all Stories builds. A four-byte mistake here can turn a valid pointer into a spurious bone index or vice versa.
Frame hierarchy
Each frame stores links to its parent, child, sibling, root, and attached atomics.
Liberty City Stories PS2 frame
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
Liberty City Stories PSP, Vice City Stories PSP, and Vice City Stories PS2 frame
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
The frame-atomic cycle is a double-linked list. If no atomics are attached to a frame, the first and last links point back to the frame's own cycle structure.
Frame matrices
Each frame contains two matrices:
0x10: local matrix
0x50: global matrix
The local matrix transforms the frame relative to its parent. The global matrix is the accumulated transform after applying the parent hierarchy.

For ordinary static models and vehicle parts, both matrices can be meaningful. For skinned LCS models, the second matrix is often identity or not useful as a direct bind-pose matrix. This is one of the reasons ped MDL files cannot be interpreted only by reading the visible frame transforms. The frame hierarchy, bone IDs, inverse bone matrices, and skin block have to be considered together.

The general hierarchy rule is:
global_frame_matrix = parent_global_matrix * local_frame_matrix
Depending on the platform and the coordinate convention used by the file, matrix rows/columns and handedness must be interpreted consistently with the vertex stream and animation data.
Bone IDs and bone parameters
For simple objects and most vehicle frames, the bone ID field is unused and is usually -1 or 0, depending on game/platform.

For ped and cutscene models, the bone ID field connects a frame to animation channels and skinning influences. LCS commonly uses named body-frame order and numeric bone IDs. A common LCS body order is:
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
The documented LCS bone-ID mapping for that body order is (paired element-for-element with the names above):
0, 1, 2, 3, 4, 5,
31, 32, 33, 34, 35,
21, 22, 23, 24, 25,
41, 42, 43, 2000,
51, 52, 53, 2001
The special toe IDs 2000 and 2001 appear in the common foot/toe chain. Some models contain extra or different bones, including face or jaw-related frames.

The bone-parameter pointer links to additional per-bone data used by the engine for skinned models. The exact structure is tied to the inverse bone matrix table and animation system.
Vice City Stories common ped bone order
AK-73's preserved source also documents a VCS variant with a jaw bone. Unlike the LCS 24-entry order, this list contains 25 entries:
Index	Frame / bone name	Documented bone ID
0	Root	0
1	Pelvis	1
2	Spine	2
3	Spine1	3
4	Neck	4
5	Head	5
6	Jaw	8
7	Bip01 L Clavicle	31
8	L UpperArm	32
9	L Forearm	33
10	L Hand	34
11	L Finger	35
12	Bip01 R Clavicle	21
13	R UpperArm	22
14	R Forearm	23
15	R Hand	24
16	R Finger	25
17	L Thigh	41
18	L Calf	42
19	L Foot	43
20	L Toe0	2000
21	R Thigh	51
22	R Calf	52
23	R Foot	53
24	R Toe0	2001


This is a common naming/ID profile, not a rule that every VCS cutscene model has exactly 25 bones. The original importer includes various bone-name and channel-order arrays; their lengths must not be assumed identical. Resolve skin indices through the actual model's bone mapping, not by taking a numeric bone ID as a zero-based array index.
Bone-space validation
For a skinned model, check the frame tree and the inverse bone matrices together. A correct-looking frame hierarchy can still render the mesh in the wrong pose if the inverse bind palette or mesh-local bind correction is wrong. Store the original local transforms and bind matrices before converting them to Blender or another editor's coordinates.
Vehicle information-node IDs
Vehicle frames use information-node IDs to identify wheels, doors, bumpers, wings, bonnet, boot, windscreen, and other dummy nodes.
Liberty City Stories vehicle information-node IDs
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
Vice City Stories vehicle information-node IDs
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
Atomic structure
An atomic binds geometry to a frame and to a clump. It is the renderable object unit of the MDL.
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
The atomic participates in two separate double-linked lists:
Frame-Atomic cycle: links an atomic to the frame that owns it
Clump-Atomic cycle: links an atomic to the clump that owns it
These are related but not identical. A model can have several atomics attached to different frames while still belonging to the same clump.

The rendering method ID is part of the runtime rendering setup. It should not be treated as a material index or geometry flag. It selects a render path or render method known to the engine.
Atomic traversal checks
Before using the atomic's geometry pointer:
1. Verify Atomic + 0x04 points to a frame owned by the expected clump or permitted external parent.
2. Follow the frame list and the clump list independently; an atomic should not silently disappear from either traversal when attached to the clump.
3. Verify Atomic + 0x14 reaches the intended geometry object, not the middle of a packet.
4. Check render-method ID and the flags at +0x28/+0x2A without equating them to mesh material indices.
5. For a vehicle extra, validate its separate extra-atomic array rather than requiring it to appear in the main clump list.
The +0x10 and +0x30 fields are not fully characterised. Save their raw contents for round-trip writes.
Texture list structure
The texture list stores texture-name references and, for skinned models, points to the inverse bone matrix table. The presence of a name reference does not guarantee that the image pixels are embedded in the same MDL; texture data commonly comes from the game's separate texture resources.
0x00  4b: section type
0x04  4b: zero
0x08  4b: normally 1
0x0C  4b: pointer to Clump:TextureList:String
0x10  4b: number of textures
0x14  4b: number of textures, repeated
0x18  4b: pointer to inverse bone-matrix table
0x1C  4b: alignment, often AAAAAAAA
For static models, the inverse bone-matrix pointer is zero/unused. For peds and cutscene models, this pointer is important because the inverse matrices define the bind relationship between the skeleton and skinned vertices.

Texture references in standard MDL strip descriptors are indexes into this list. WRLD/LVZ records instead use texture IDs or hashes. These two resolution methods must not share a single unqualified lookup function.

To resolve a texture, follow the model's texture list/name reference, then search the correct CHK/XTX/TEX or other game/platform texture resource. Keep the original spelling and identifier alongside the resolved image so the editor can re-export without inventing a new name/hash.

The structure and number of inverse matrices is not defined by the texture count. Do not allocate one matrix per texture merely because both pointers appear in the same header.
Geometry header
The geometry header describes the bounds, material count, model size, vertex count, flags, tri-strip offset, and coordinate decode parameters.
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
The packed value at 0x10 combines size and material count:
material_count = packed_value & 0xFFF
model_size     = packed_value >> 12
The vertex-parameter flags describe which vertex sections are present, such as positions, UVs, normals, prelight, and skinning. The exact meaning of every bit varies by game and platform, but the flags should be interpreted as the geometry stream's declaration.

The bounding box uses the same coordinate decode method as vertex positions:
coord = signed_short / 32768.0 * scale + translate
Geometry-header sanity checks
A geometry reader should verify material_count = packed & 0xFFF, then use the correct material row size for that game and container. Do not assume the 20-bit model-size value is a byte count for every variant without comparing it against a valid sample. total_vertex_count is a u16 in this documented Stories header; the number of unique spatial positions may be less because tri-strip vertices can be repeated across strips.

A decoded bounding-box minimum must not exceed its corresponding maximum. A bounding sphere radius must be finite and non-negative. Scale and translation values should be checked for NaN/Infinity before constructing geometry. Bounds are useful for diagnosing endianness, wrong packing, or an off-by-one section offset.
Material list
MDL material rows
A standard MDL tri-strip material descriptor is 0x20 (32) bytes. The previous 28-byte figure was inconsistent with the listed fields: the texture index at 0x1E occupies two bytes, so the row ends at 0x20.
0x00  12b: three values (X, Y, Z); reported as point3; usage not established
0x0C  4b: U multiplier (interpretation needs variant verification)
0x10  4b: V multiplier (interpretation needs variant verification)
0x14  4b: material color, unused on normal files
0x18  4b: jump to the beginning of the tri-strips, relative to the geometry section
0x1C  2b: number of tri-strips in the material
0x1E  2b: texture number from TextureList
The material row links a texture to one or more tri-strips. The tri-strip jump is reported relative to the geometry section, not necessarily the start of the file. Confirm the concrete geometry-base address before applying that jump.

Terminology: This row describes material/strip placement. It is distinct from the engine's separate render-material object (which may contain color, texture and specular pointers). The [AK-73 MaxScript importer](https://github.com/spicybung/MDL_importer) follows a geometry material-pointer list to separate render-material objects. Do not decode those objects with this 32-byte strip-descriptor table.

For each row, validate texture_index < texture_count when the texture list exists; add all strip counts with overflow protection; ensure the strip jump resolves inside the geometry payload. A texture index of zero is a legitimate index and should not automatically be treated as a null pointer.
WRLD and LVZ material rows
WRLD/LVZ material rows are more compact than normal MDL material rows and store texture IDs or hashes instead of texture names.
PS2 WRLD material-list header
0x00  2b int: number of materials
0x02  2b int: size of the material section
PSP WRLD material-list header
0x00  4b int: number of materials
0x04  4b float: unknown, usually 0 for LODs
LCS PS2 WRLD material row, 22 bytes
0x00  2b int: texture ID
0x02  2b int: tri-strip size
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  12b: bounding box, 6 signed shorts
VCS PS2 WRLD material row, 24 bytes
0x00  4b int: tri-strip size
           integer divide by 2 to obtain size/count information
           odd remainder indicates backface culling for the current tri-strip
0x04  2b int: texture ID
0x06  2b half float: U multiplier
0x08  2b half float: V multiplier
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
LCS PSP WRLD material row, 10 or 24 bytes
The row size depends on the float in the PSP WRLD material-list header.

In the documented samples, a zero float usually selects a 10-byte row and a nonzero float usually selects 24 bytes. This is a format distinction observed in WRLD data, not a universal rule to reuse for ordinary MDL materials.
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown, only present in the longer row
0x0C  12b: bounding box, only present in the longer row
VCS PSP WRLD material row, 24 bytes
0x00  2b int: texture ID
0x02  2b int: vertex count in the tri-strip
           logical AND with 0x7FFF removes the backface-culling flag
0x04  2b half float: U multiplier
0x06  2b half float: V multiplier
0x08  2b: unknown, flags / unknown
0x0A  2b: unknown, flags / unknown
0x0C  12b: bounding box, 6 signed shorts
The bounding-box coordinates are decoded the same way as tri-strip coordinates:
coord = signed_short / 32768.0 * model_scale
The U and V multipliers are half-precision floating-point values in WRLD/LVZ rows.
World-material size and culling checks
Record	Stored count/size field	Interpreting its low flag bit
LCS PS2 WRLD	u16 at +0x02	raw & 0x7FFF; top bit is reported as a culling flag
VCS PS2 WRLD	u32 at +0x00	raw >> 1 extracts size/count portion; raw & 1 is reported as the culling state
LCS / VCS PSP WRLD	u16 at +0x02	raw & 0x7FFF; verify culling semantics for that build


The size/count portion is not universally a byte length. Establish whether a row stores vertex count, strip size in words, or another unit from the variant and sample. In particular, raw >> 1 should not be blindly interpreted as the number of vertices without checking the packet size.

If a world material references a texture by numeric ID/hash, preserve that exact ID when rebuilding. Do not substitute a name-based MDL texture-list index; the values can coincide accidentally without referring to the same resource.
DTZ-embedded MDL
DTZ can contain Leeds model objects or model references. Embedding does not automatically mean the inner object uses a different vertex format, but it does affect how its surrounding resource references, relocation base, IDE-style information and placement are resolved.

Treat the DTZ container as one layer and the embedded object as another. Do not apply an extracted standalone MDL's outer-header rule at an arbitrary DTZ offset until the enclosing record type and relocation scheme have been verified. Likewise, LVZ/IMG world sectors and DTZ object placement are related parts of the resource system, not a guarantee that every model resides in the same file.
Geometry layout
MDL geometry is divided into tri-strips. A tri-strip is a connected sequence of vertices used to generate triangles. This is different from a plain triangle list.

For each material, one or more tri-strips are read. Each tri-strip contains blocks for vertex positions, UV coordinates, vertex color/prelight, normals, skinning, and technical engine data. The block order is platform and flag dependent.
PS2 tri-strip stream
On PS2, the first tri-strip begins immediately after the material list. A tri-strip begins with this marker:
6C018000
After the marker, the vertex count is repeated twice. Then a technical block appears:
40404020
This technical block participates in the runtime packet; it does not directly describe visible mesh positions. The sequence is reported in the legacy reverse-engineering notes, not a promise that every platform uses the same commands.

Byte order examples (little-endian words):
Documented u32 word	Bytes in the file
0x6C018000	00 80 01 6C
0x40404020	20 40 40 40
0x14000006	06 00 00 14


These should be read as whole 32-bit words at the expected stream positions. Do not search-and-split blindly at every occurrence: these bytes can also occur inside vertex data.
Packet alignment and per-attribute counts
The PS2 packet includes technical words, command fields, count fields, and alignment. The legacy MaxScript reader reads a count for each attribute block and aligns byte/short payloads to a 4-byte boundary. Geometry, UV, prelight, normals and skin blocks can have separate command counts; a robust parser checks those counts instead of assuming an attribute is always present.

For a payload of N vertices and stride bytes per attribute, the minimum data length is N * stride. A block's next command often starts after padding; for 4-byte alignment:
raw_payload_bytes = N * stride
padded_bytes = (raw_payload_bytes + 3) & ~3
next_command = payload_start + padded_bytes
This is attribute payload alignment, not permission to skip arbitrary technical words. Respect the packet format and command order. The legacy importer has workarounds and special-case scanning; reproducing those workarounds as a writer can make structurally invalid exports.

The stream then contains the actual vertex-parameter blocks. The next tri-strip begins after the tri-strip end flag:
14000006
The total number of tri-strips is also represented through the material list and geometry/clump data.
PS2 block 79: geometry
Block 0x79 stores vertex positions.

Each coordinate is a signed short:
X: 2b signed short
Y: 2b signed short
Z: 2b signed short
The decoded coordinate is:
X = signed_short_X / 32768.0 * ScaleFactorX + TranslateFactorX
Y = signed_short_Y / 32768.0 * ScaleFactorY + TranslateFactorY
Z = signed_short_Z / 32768.0 * ScaleFactorZ + TranslateFactorZ
Block size:
4 bytes block header + 6 bytes * vertex_count
The documented position block is followed by technical word 0x50505020. A position payload with an odd number of s16 triplets needs padding to a four-byte boundary; never start the next command in the middle of that padding.
PS2 block 76: UV
Block 0x76 stores UV coordinates.

Each UV component is usually an unsigned byte:
U: 1b unsigned byte
V: 1b unsigned byte
For MDL data, UVs are commonly decoded by dividing by 128.0 and then applying the material UV multipliers. The historical AK-73 importer instead uses byte / 255.0 * 2.0 in one path, which is close to, but not numerically identical to, byte / 128.0. Preserve the original integer values in a writer and verify the actual variant's multiplier with a known texture-aligned model.

For WRLD/LVZ data, UVs are commonly decoded by dividing by 255.0 and then applying the material UV multipliers.

Block size:
4 bytes block header + 2 bytes * vertex_count
PS2 block 6F: Stories prelight
Block 0x6F stores vertex prelight data for GTA LCS and GTA VCS.

The color is stored as 16-bit RGBA 5551.
R: 5 bits
G: 5 bits
B: 5 bits
A: 1 bit
Block size (before alignment):
4 bytes block header + 2 bytes * vertex_count
For this RGBA5551 packing, the legacy importer interprets the low five bits as red, then green, blue, and the top bit as alpha:
red   = (packed_color & 0x001F) * 255 / 31
green = ((packed_color >> 5) & 0x001F) * 255 / 31
blue  = ((packed_color >> 10) & 0x001F) * 255 / 31
alpha = 255 if (packed_color & 0x8000) else 0
Using /31 maps the maximum five-bit channel to 255; historical code may approximate this with /32. Preserve the single alpha bit exactly when exporting, rather than replacing it with an arbitrary floating-point opacity.
PS2 block 6E: Manhunt 2 prelight
Block 0x6E stores vertex prelight data for Manhunt 2.

Each channel is one byte and should be read as BGRA.
B: 1b
G: 1b
R: 1b
A: 1b
Block size:
4 bytes block header + 4 bytes * vertex_count
PS2 block 6A: normals
Block 0x6A stores normal vectors.

Each normal component is a signed byte:
X: 1b signed byte
Y: 1b signed byte
Z: 1b signed byte
The decoded normal component is:
component = max(-1.0, signed_byte / 127.0)
Block size:
4 bytes block header + 3 bytes * vertex_count
Normals should be interpreted in the same coordinate convention as positions. The raw signed value -128 is representable in an s8 but gives less than -1 under /127.0; clamp before use. If the model space is converted, transform normals by the inverse-transpose of the linear transform when there is non-uniform scale, then renormalise. Do not apply position translation to normals.
PS2 block 6C: skinning
Block 0x6C carries the PS2 skinning payload in skinned peds and cutscene atomics. The documented stride is 16 bytes per vertex: four 4-byte influence records.
Offset in influence	Size	Interpretation from AK-73's PS2 reader
+0x00	u8	Packed bone-slot byte; importer uses bone_slot = value // 4
+0x01	u8	Reserved/unknown byte; importer skips it
+0x02	u16	Compact weight value; see conversion note below


For each vertex, read four consecutive records:
+0x00 influence 0 (4 bytes)
+0x04 influence 1 (4 bytes)
+0x08 influence 2 (4 bytes)
+0x0C influence 3 (4 bytes)
Block size, excluding any surrounding packet alignment:
4 bytes block header + vertex_count * 16 bytes
Important clarification about weights: The preserved AK-73 MaxScript source reads the last two bytes of each influence as u16 and passes that value through Short2Float. That function shifts the 16-bit word into the upper 16 bits of an IEEE-754 single-precision float. This is not the same conversion as IEEE-754 half precision (f16). Earlier versions of this wiki described all three non-ID bytes as unknown; that wording omitted a useful documented decoder.

For normal finite encoded weights, the historical importer performs the equivalent of:
import struct

def decode_packed_ps2_weight(raw_word):
    float_bits = raw_word << 16
    return struct.unpack('<f', struct.pack('<I', float_bits))[0]
The historical name Short2Float refers to 16 stored bits of a 32-bit float, not an IEEE half-float. The old implementation has its own handling of zero/subnormal encodings; test edge cases before assuming perfect equivalence for every possible bit pattern. For example, the stored word 0x3F80 maps to float 1.0 with this method, whereas IEEE f16 uses 0x3C00 for 1.0. Confirm this representation against actual ped bytes before assuming every console revision uses it.

A correct implementation must distinguish bone-slot index, frame bone ID, and palette index. A zero-weight influence may use a slot value whose meaning is irrelevant to deformation; validate nonzero influences before treating an apparent out-of-range index as fatal.

Exporting: Keep each influence's original reserved byte if its meaning is unknown. Encode the chosen weight representation, check that up to four weights have finite values, and verify the total is close to one before quantisation. Do not silently change the bone palette or reorder bones to make a Blender armature look correct.
PSP geometry
The PSP version stores geometry as arrays of tri-strips, UV coordinates, prelight, normals, and platform-specific vertex payloads. It is not identical to the PS2 VIF-like block stream.

The PSP reader must use the PSP-specific vertex/strip declaration, not the PS2 command words (0x79, 0x76, etc.) as a universal parser. No single PSP vertex-row layout for every model class is established by the supplied notes. Where a flag/stride is unknown, preserve the original bytes and report the unsupported variant rather than inventing vertex attributes.

The documented PSP geometry rules are:
Geometry is still organized by tri-strip.
Material rows provide texture and tri-strip information.
Coordinates are still quantized and require scale/decode values.
WRLD/LVZ versions use compact 10-byte or 24-byte rows.
WRLD geometry
WRLD geometry is a compact stream. In the documented variants, vertex-count or strip-size information is stored in the material row; the unit and flag interpretation depend on the game/platform. The first tri-strip begins immediately after the material list.
tri_strip_size = vertex_count * vertex_row_size
For WRLD, one common vertex row is 10 bytes:
0x00  2b: UV
0x02  2b: vertex color / prelight
0x04  2b: X coordinate
0x06  2b: Y coordinate
0x08  2b: Z coordinate
Coordinates are decoded with the WRLD scale values. UV and prelight are decoded similarly to the PS2 MDL/WRLD rules.

Each next tri-strip begins after the end of the previous one. Unlike the PS2 MDL stream, WRLD geometry is often more tightly packed and depends heavily on material-row sizes and counts.
Triangle strips, winding and degenerates
A triangle strip of N vertices usually yields at most N - 2 candidate triangles. Vertices are not indexed in the same manner as a PC MH2 triangle list. Each successive triangle reuses the previous two vertices and alternates its effective winding.

For strip indices 0, 1, 2, 3, 4, one common orientation convention is:
triangle 0: (0, 1, 2)
triangle 1: (2, 1, 3)   <-- opposite order of the two reused indices
triangle 2: (2, 3, 4)
This gives a consistent winding after alternating the order. Another renderer or import tool may use the inverse convention; compare face normals and culling with a known model, and reverse the entire strip orientation only when warranted, not by arbitrarily inverting random triangles.
Degenerate triangles
Strips may use repeated vertices to restart or connect segments without drawing visible faces. A triangle whose indices repeat, or whose three transformed points have zero area, is degenerate. It must not create a visible face. Still preserve the source strip's vertex sequence if you intend byte-accurate round trips, because removing repeated vertices can change parity and change which triangles face the camera.
def triangle_strip_faces(vertex_count):
    faces = []
    for index in range(2, vertex_count):
        if index % 2 == 0:
            faces.append((index - 2, index - 1, index))
        else:
            faces.append((index - 1, index - 2, index))
    return faces
This helper only constructs candidate index triples; it cannot detect zero-area triangles without positions. Some strips may also encode explicit skip/restart rules. Do not infer them solely from a culling flag in a WRLD material row.
Preserving per-corner attributes
Two triangles can share the same spatial position but differ in UV coordinates, prelight, normal, or skinning. When importing into a mesh editor, keep per-loop UV/normal/color information where available, rather than deduplicating vertices solely by (x, y, z). When exporting, split source vertices where attribute seams require it, then reconstruct the strip with the chosen game's vertex representation.
Skinning and animation-related data
Skinned MDL files store the bind relationship between vertices and bones. The important pieces are:
Frame hierarchy
Bone IDs on frames
Bone parameter pointers
Inverse bone matrix table from the texture-list structure
Skinning block in the geometry stream
Animation track IDs and/or compact channel order from ANIM data
The MDL itself does not generally contain the complete animation clips used by the described Stories workflow. Those clips are stored in associated animation resources such as .anim (and other game-specific animation banks). However, MDL stores the skeleton, bind-pose data, and skinning data needed for those animations to affect the mesh.

For LCS peds, animation channels can be resolved through bone IDs and, in some compact animation banks, through fixed channel order. A compact 22-track body animation can drive body, arms, and legs by order even when hash or explicit IDs are incomplete.

In tested LCS ped files, non-root body animation tracks require quaternion handedness to be interpreted in the MDL local basis. The skeleton frame basis therefore affects how ANIM rotations deform the mesh.

In structural terms:
MDL frame hierarchy = skeleton definition
MDL inverse matrices = bind correction / inverse bind pose
MDL skin block = vertex-to-bone influence table
ANIM tracks = animated local transforms applied to matching bones
For a skinned vertex, the conceptual deformation path is:
bind-space vertex
  -> influenced by up to four bones
  -> each bone uses frame transform and inverse bind matrix
  -> weighted result gives displayed vertex position
The exact runtime math is engine-specific, but all of these data pieces are part of the format relationship.
Coordinate and matrix notes
MDL stores quantized geometry and matrix-based frame transforms. The main coordinate rules are:
Vertex positions are signed shorts decoded using scale and translate values.
WRLD/LVZ bounding boxes are decoded with the same scale logic as positions.
Normals are signed bytes divided by 127.
UVs use byte-sized packed values and material UV multipliers.
For frame transforms, a model contains both local and global matrices. These should not be blindly treated as two interchangeable bind poses. Static objects and vehicle models often make direct use of both. LCS skinned models commonly have identity or otherwise unhelpful second matrices, so the real bind relationship must also use the inverse bone matrix table and skinning data.

Because the file is platform-specific, coordinate conversion must be done consistently across:
vertices
normals
frame matrices
inverse bone matrices
animation rotations
A mismatch between any of these spaces produces the usual visible failures: limbs attached to the wrong place, twisted skeletons, mirrored animation, broken legs, or mesh parts not following bones.
Converting a model for Blender or another editor
Keep source space and editor space separate. Record the conversion matrix C, the source local and global frame matrices, and the original inverse bind palette. Apply transformations coherently:
position_editor = C * position_source
normal_editor   = normal_matrix(C) * normal_source
frame_editor    = C * frame_source * inverse(C)     (basis-conjugation convention)
The frame expression is appropriate only when a transform matrix and its basis are being changed under a consistent column-vector convention; exporters using row vectors must use the corresponding order. The same basis change must be applied to inverse bind matrices and animation transforms. A handedness flip may also require a global triangle winding adjustment.

Do not:
- Reinterpret the frame's second matrix as an inverse bind pose solely because it is present.
- Multiply a skinned mesh by its rest-pose transform twice.
- Rename/move bones and then assume their original numeric palette indices are unchanged.
- Reorder or delete toe, jaw, face or helper bones without rebuilding every dependent table.
- Regenerate normals in editor space and forget to return them to source space before packing.
Mesh, skeleton and animation are separate concerns
A valid MDL can display correctly while its ANIM data deforms incorrectly. Conversely, the bone names and frame hierarchy may look correct even when vertex influences point to the wrong slots. Test static geometry, rest pose, inverse bind reconstruction, and animation playback as separate steps. This prevents fixing a skinning bug by corrupting the geometry or frame tables.
Manhunt 2 MDL version
The Manhunt 2 MDL version has a similar high-level object structure, but its geometry storage differs by platform. The PS2 and PSP versions use the .DFF extension even though the internal format is related to Leeds MDL rather than ordinary RenderWare DFF.

Manhunt 2 platform variants retain the higher-level model structure while changing geometry storage.
File structure
PC MH2 is not a Stories ldm dump. The published [Manhunt 2 PC MDL format specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) describes an outer 32-byte header, followed by a pointer to the first entry index at file offset 0x20. An example file starts with bytes 4D 44 4C 00 (MDL\0). The full meaning of the remainder of the outer header is not established.
Outer file header and entry list (documented PC variant)
File + 0x00  32b: outer header, beginning with "MDL\0" in example
File + 0x20   4b: file offset of first entry-index record

Entry-index record (12 bytes):
  +0x00  u32: next entry-index offset
  +0x04  u32: reserved/undocumented
  +0x08  u32: current model-entry offset
In the published sample traversal, the entry-index list terminates when the next pointer equals 0x20 (the index head/sentinel). Do not assume a zero pointer is the only possible end condition. Save a visited-offset set to reject a malformed cyclic list.
Per-entry clump/model record
The same reference documents a 36-byte model entry:
Offset	Size	Purpose
0x00	4	Root-bone pointer
0x04	16	Reserved/undocumented
0x14	4	Object-list index/head pointer
0x18	4	First object-info pointer
0x1C	4	Last object-info pointer
0x20	4	Reserved/undocumented


The name can be stored at root_bone_offset + 0x18 in the documented PC layout. The root bone begins a hierarchy of named bones and mesh attachments; it is not equivalent to a Stories 0xAC/`0xB0` frame.
Older 8-byte list-head notes
Some Leeds reverse-engineering notes describe an 8-byte pair of first/last model-search links and a 12-byte linked-list row with next, previous and current-model pointers. That description may refer to an internal list head or an alternate layout, rather than the outer file header. Because the supplied notes do not establish their equivalence, do not apply the 8-byte layout at file offset zero without first comparing the file signature, pointer at +0x20, and actual list node bytes.

A tool should record the layout it detected rather than silently merging two incompatible descriptions.
PC version geometry
Header
Header size: 180 bytes.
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
            triangle_count = index_count / 3 (if divisible by three)
0x34  16b: bounding sphere, X Y Z radius
0x44  12b: three floats, normally 1.0, 1.0, 1.0
0x50  4b: number of vertices in the model
0x54  12b: padding
0x60  4b: stride for one vertex
0x64  44b: unknown data
0x90  4b: vertex parameters
0x94  32b: unknown data
Material list
The material list follows the header. Each material row is 44 bytes.
0x00  24b: bounding box, 6 floats
0x18  2b: number of polygon indices for the current material
            triangle_count_for_material = index_count / 3 (if divisible by three)
0x1A  2b: texture ID
0x1C  2b: starting polygon-index offset / index count to skip (verify units)
0x1E  14b: unknown
Polygon indices
The polygon-index table follows the material list. Each index is 2 bytes (u16). The total index count is stored at object-header +0x30.

For a conventional triangle list, groups of three indices form faces. Validate every index against the actual vertex count and each material's index range against the global index count. Preserve the original material ranges; a writer that assigns all polygons to the first material is not reconstructing the source file.

Index count versus triangle count: Do not confuse the field's index_count with a triangle count. For a triangle list, triangle_count = index_count // 3, provided the count is divisible by three.
Vertex structure and attached parameters
Unlike DFF, where vertex parameters are usually stored in separate tables, PC Manhunt 2 MDL stores vertex parameters directly after the vertex coordinates in each vertex row.

The vertex-row size is controlled by the vertex-parameter flags and stride in the header.

Vertex parameter order:
12b: position, 3 floats X Y Z
20b: skinning, 4 float weights and 4 byte bone IDs
8b: normal, three signed 16-bit values (X,Y,Z) and 2 bytes padding
4b: vertex color, BGRA
8b: UV1, 2 floats
8b: UV2, 2 floats, used by some models for an additional overlay (e.g. body/blood effects)
PC vertex-format IDs and stride validation
The published [Manhunt 2 PC MDL specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) lists these vertex-format IDs:
Format ID	Meaning	Reported size in published table	Size implied by published field offsets
0x52	Position, packed normal, BGRA	20	24
0x152	Above + UV1	28	32
0x252	Above + UV1 + UV2	36	40
0x115E	Position, four weights and four IDs, normal, BGRA, UV1	44	52
0x125E	Above + UV2	52	60


These figures conflict within that published reference. For example, its 0x115E table places UV1 at +0x2C, eight bytes long, so the record would end at 0x34 (52 bytes), not 44 bytes. The discrepancy is not resolved here by assuming the larger or smaller column is universally correct.

The authoritative stride for a specific object is the u32 at its geometry header +0x60, verified against the actual byte span and the game's accepted file. Use the format ID at +0x90 to interpret attributes, but verify that all declared fields fit within the observed stride before reading them. If the ID and stride disagree, report the values and preserve the original buffer rather than forcing a guessed format.

The published decoding hints are:
format_id = read_u32(object_header + 0x90)
format_group = format_id >> 8
uv_layer_hint = format_group & 0x0F
has_skinning_hint = (format_group & 0x10) != 0
These are hints for documented IDs, not a complete decoder for unknown format values.
PC packed normals
The described packed-normal record is eight bytes:
+0x00  s16: X
+0x02  s16: Y
+0x04  s16: Z
+0x06  2b: padding / unknown
The documented conversion is:
normal = (signed_x, signed_y, signed_z) / 32768.0
Renormalise the resulting vector for rendering if required; preserve the packed original bytes for round trips. This is different from PS2 Stories' s8 normals, so do not share an unconditional normal decoder between the two systems.
PC materials, textures and second UVs
The 44-byte per-material row describes a range of triangle indices, a material/texture identifier and a bounding box. It is not the same as Stories' 32-byte strip descriptor. A second UV set must remain a separate set of per-corner UVs in editing tools; merging UV1 and UV2 can lose overlay mapping.
Model-to-model round-trip checks
PC MH2 exporters should compare original and rebuilt records at several levels:
1. File entry list: same model names and number of entries unless deliberately changed.
2. Object list: same attachment nodes and mesh-object count.
3. Bones: same hierarchy and mappings for unchanged armatures.
4. Geometry: vertex/index count and stride consistent with the written format ID.
5. Materials: every material range inside the index array; no dropped UV2 data.
6. Texture names and IDs: all references resolve to the intended resources.
7. Validation: reimport the rebuilt model in a separate reader or game runtime, not only the code that wrote it.
A smaller output file is not automatically an error—it can reflect padding or different encodings—but a large size difference accompanied by missing fields, changed vertex stride, fewer bones, dropped UV2, or altered object lists is a useful sign of incomplete reconstruction.
Recommended importer workflow
A working MDL importer should preserve the relationship among the file container, engine objects and geometry payload rather than treating a file as a bag of vertex coordinates.
Step 1 — Identify and check the container
Read a small header without dereferencing pointers. Record the input's game, platform, class and exact size. Check all count/offset fields against the file boundary using checked integer arithmetic. Reject truncated inputs with a useful diagnostic; do not scan every zero-filled region hoping to locate something plausible.
Step 2 — Build an object graph
Resolve the model-class header and obtain its root clump/atomic(s). Traverse the frame hierarchy using an explicit stack and a visited-pointer set. Traverse both frame-owned and clump-owned atomic lists, checking backlink consistency and list sentinels. For vehicles, separately traverse extras. For ped/cutscene objects, keep a stable map between frame addresses, bone IDs and skin palette slots.
Step 3 — Decode materials and textures
Identify whether a pointer reaches an engine material object, standard MDL strip descriptor, WRLD material row, or MH2 PC material range. Resolve associated texture references using the correct kind of identifier (name, list index, hash or platform-specific texture ID). Report missing textures without discarding geometry or silently assigning an unrelated texture.
Step 4 — Decode geometry by platform
For PS2 Stories, read the proper strip packet and each declared vertex-attribute block. For PSP, select the PSP-specific layout. For WRLD, use its compact material rows and stream lengths. For MH2 PC, read the object header, index array and interleaved vertex data using the verified stride. Retain both the original byte representation and decoded model-space values where practical.
Step 5 — Reconstruct transforms and skinning
Construct the frame hierarchy in source space, then apply a single consistent coordinate-space conversion to positions, normals, frame transforms, inverse bind matrices, and animation. Validate bind-pose reconstruction before applying animation. A guessed bone mapping should never overwrite the original model's bone IDs.
Step 6 — Validate the imported object
Check counts and bounds, then inspect UV seams, two-sided materials, frame ownership, detachable vehicle parts, bone movement and the correct texture resources. Produce explicit diagnostics for unsupported records. Retain unknown bytes if an export path is offered.
Reader limits
A “preview” importer that only shows a mesh is not necessarily a correct rebuilding importer. Export parity requires the full pointer graph, material assignments, texture identifiers, skin palette, bounds, class-specific data, and relevant geometry commands—not merely enough information to draw triangles.
Rebuilding and exporting MDL
Structures that must be regenerated
Changed property	What else must be updated
Vertex count / topology	Strip counts, attribute counts, indices, offsets, bounds, model size, geometry-size declarations
UVs or vertex colors	Encoded attributes, strip layout and packet alignment; sometimes vertex splitting at seams
Materials or textures	Strip-to-material assignments, texture list and name/ID records, material counts, pointers
Frame transforms / hierarchy	Parent/child/sibling links, local/global transforms, frame names/IDs when modified
Bone order or skinning	Bone slots, inverse bind matrices, palette/parameter structures, skin blocks, animation mappings
Added/removed atomics	Both atomic lists, frame ownership, clump ownership, extras and render-method references
Moved or resized records	All affected pointer sites, relocation entries, offsets, padding, lengths and alignment


Preserve byte-identical fields when possible
For undocumented fields, raw-byte retention is a feature. If the user edits only a mesh's UVs, the exporter should not overwrite unknown node flags, material values, method IDs, original names, or bone parameters with zeroes. This is particularly important for cutscene objects, animated peds and vehicle detachable parts.

A practical rebuild may proceed in two phases:
Phase A: prepare object graph and encoded payloads
    choose platform-specific layouts
    preserve existing unknown records
    determine all array lengths, alignments and packet sizes
    allocate records and assign new file offsets

Phase B: write and fix up references
    write record bytes and payloads
    write internal pointers and list links
    emit relocation entries for pointer-bearing fields
    write final header sizes/counts
    reparse and validate the finished binary
Keep a table such as (original_offset, new_offset, record_type) while rebuilding. That allows original cross-references and unknown pointer sites to be remapped consistently. Do not treat every 32-bit word that resembles an offset as a pointer; use the original relocation declarations and identified structure fields.
Vertex encoding and quantisation
For the documented Stories coordinate representation:
source = (decoded_position - translation) / scale * 32768.0
packed_s16 = round(source), with an explicitly checked signed-16-bit range
A real exporter must handle zero or tiny scale components, recompute bounds, use a consistent rounding rule, and verify that decoded positions remain within an acceptable error tolerance. Clamping every out-of-range coordinate without a warning silently distorts the mesh; adjust the scale/translation encoding when the format permits it.

For normals, check the target packed range and restore the correct source handedness. For UVs, respect the exact variant's multiplier and quantisation convention. For 5551 prelight, do not confuse a one-bit alpha channel with eight-bit alpha. For skin weights, preserve the supported 16-bit representation and ensure the engine-visible weights remain valid.
Why identical file size is not enough
An export matching the original byte count can still have broken pointers, strips, or bone indices. Conversely, an export with different padding can be valid if the loader accepts it and every record is correctly updated. Use semantic validation and binary comparison for unmodified model parts; treat size as one diagnostic, not the sole success criterion.
Validation and troubleshooting
Symptom	Likely first check	Why it matters
Model completely missing	Signature, class header, relocation sites, top-level clump/atomic pointer	Geometry may never be reached
Single mesh part missing	Both atomic-list cycles and source geometry pointer	List nodes may be linked to wrong parent
Geometry explodes or appears enormous	Signedness, s16 scale/translation, vertex count, byte order	Quantised positions decoded incorrectly
UVs shifted/tiling unexpectedly	MDL versus WRLD UV divisor and material multiplier	Different containers can use different UV rules
Every other strip face disappears	Strip parity, winding, backface-culling flag	Face orientation mismatches the renderer
Wrong colors or solid black	5551 channel order/alpha, BGRA versus RGBA	Console variants differ
All textures missing	Texture-list index versus WRLD ID/hash; correct CHK/XTX/TEX	Image data is usually external
Vehicle extras invisible	Extras array not traversed or wrong recolor material references	Extras are outside normal clump cycle
Wheel or door is in the wrong place	Wrong vehicle node IDs or frame basis	LCS and VCS use different ID tables
Ped in T-pose	Bind matrices, bone parameters, animation track association	Hierarchy alone is insufficient
Two stray bones / incorrect bone weights	Frame ID versus palette slot versus source index	IDs are not interchangeable indices
Ped twists or appears upside down	Double-applied transforms, wrong basis/handedness	Mesh, skeleton, animation must share coordinates
MH2 PC object corruption	Wrong +0x60 stride, index count or +0x90 format	Published size examples conflict
MH2 PC file unexpectedly small	Missing entry/object/material/UV2/skin data	Rebuilder may have dropped records
File opens in editor, fails in game	Relocation, method table, alignment, unknown fields overwritten	Previewing does not validate runtime parity


Suggested validation report
An importer/exporter can emit one record per object containing: source game/platform, container size, class, pointer count and invalid pointer sites, clump/frame/atomic totals, material/texture counts, strip/vertex/index totals, skin influences, known/unknown geometry commands, and round-trip differences. Keep offsets and raw words in diagnostic output. A plain “failed to read MDL” error is rarely useful for reverse engineering.
Acceptance tests for a rebuilt file
- Import the untouched original and record all identified structures.
- Export without edits, then reimport the result. The structure graph, mesh and IDs should remain equivalent.
- Edit one UV island, one vertex color, and one mesh part independently; verify the same counts and that unrelated records stay intact.
- Repeat with an LCS simple object, a VCS vehicle (including an extra/dummy), a standard ped with skinning, and a cutscene ped.
- Repeat separately for PS2, PSP, MH2 PC and other supported variants; passing a PS2 test is not evidence of PSP compatibility.
- When possible, test the rebuilt asset in the target game or runtime, including animation, rendering, collisions and material behavior.
Header-inspection example (Python)
The following read-only program inspects an extracted Stories ldm header, validates table placement under a stated local-file-offset assumption, and prints the raw values. It does not claim to recognise every game variant or resolve the relocated scene graph. It does not modify or write the input.
import argparse
import struct
from pathlib import Path


def read_u16(data, offset):
    if offset < 0 or offset + 2 > len(data):
        raise ValueError(f"u16 exceeds file boundary at 0x{offset:X}")
    return struct.unpack_from("<H", data, offset)[0]


def read_u32(data, offset):
    if offset < 0 or offset + 4 > len(data):
        raise ValueError(f"u32 exceeds file boundary at 0x{offset:X}")
    return struct.unpack_from("<I", data, offset)[0]


def inspect_stories_header(data):
    if len(data) < 0x20:
        raise ValueError("File is shorter than a Stories MDL header (0x20 bytes)")

    signature = data[0x00:0x04]
    reserved = read_u32(data, 0x04)
    dump_size = read_u32(data, 0x08)
    data_size = read_u32(data, 0x0C)
    relocation_value = read_u32(data, 0x10)
    relocation_count = read_u32(data, 0x14)
    methods_value = read_u32(data, 0x18)
    virtual_method_count = read_u16(data, 0x1C)
    render_method_count = read_u16(data, 0x1E)

    print(f"File bytes:           {len(data)}")
    print(f"Raw signature:        {signature!r} / {signature.hex(' ')}")
    print(f"Reserved:             0x{reserved:08X}")
    print(f"Declared dump size:   {dump_size} (0x{dump_size:X})")
    print(f"Declared data size:   {data_size} (0x{data_size:X})")
    print(f"Relocation value:     0x{relocation_value:08X}")
    print(f"Relocation count:     {relocation_count}")
    print(f"Methods value:        0x{methods_value:08X}")
    print(f"Virtual methods:      {virtual_method_count}")
    print(f"Rendering methods:    {render_method_count}")

    if dump_size != len(data):
        print("Note: declared dump size differs from extracted file length")

    if relocation_value < len(data) and relocation_count <= len(data) // 4:
        table_end = relocation_value + relocation_count * 4
        if table_end <= len(data):
            print(f"Relocation table candidate: 0x{relocation_value:X}..0x{table_end:X}")
        else:
            print("Relocation table candidate exceeds the file")
    else:
        print("Relocation value is not a plain file offset under this assumption")

    if methods_value >= len(data):
        print("Methods value is not a plain file offset under this assumption")


def main():
    parser = argparse.ArgumentParser(description="Inspect a Stories MDL header")
    parser.add_argument("mdl_file", type=Path, help="Path to the extracted MDL file")
    arguments = parser.parse_args()

    data = arguments.mdl_file.read_bytes()
    inspect_stories_header(data)


if __name__ == "__main__":
    main()
Run it with python mdl_header_inspector.py your_model.mdl after saving the fenced code as mdl_header_inspector.py. The signature is deliberately printed as raw bytes rather than forced into an assumed casing, and the relocation-table range is explicitly labelled a candidate because not all pointer-base conventions are established here.
Related Leeds formats
The surrounding file set changes by game and platform. Common Leeds-family extensions include:
Extension	Use
.mdl	Stories/Chinatown Wars model data and Leeds-derived model records
.dff	Manhunt 2 PS2/PSP model files; Leeds-derived, not ordinary RenderWare DFF
.wrld	Stories streamed world/model geometry
.lvz	Stories streamed world/level archive data
.wbl	Chinatown Wars world/block data
.bsp	Leeds-family world/scene data on supported titles/platforms
.chk, .xtx, .tex	Leeds texture containers, game/platform dependent
.anim	Leeds animation clips
.col2	Collision data
.dtz	Stories runtime-data archive containing model/resource metadata and embedded objects
.img, .dir	Archive/index pair used by GTA titles
.scm	GTA mission/script bytecode
.gxt	Text/localization database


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
Related tools and research programs include:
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
Undocumented fields
The following areas need additional byte-level samples and independently verified tests. A field marked unknown is not automatically padding, zero, or safe to discard.
Area	What remains to establish	Useful evidence
Stories relocation	Exact pointer-site entry width/base and loading adjustments for each build	Raw header, relocation table, loader disassembly or a round-trip sample
Stories method table	Full method entry structure and rendering-method ID meanings	Atomics with known render behavior, method-table values
PSP geometry	Complete per-class vertex declarations and byte layout	PSP simple/ped/vehicle/cutscene file pairs and decoded screenshots
Geometry flags	Complete bit meanings and how they select attributes	Same model across builds and controlled single-bit changes
PS2 command packets	Full command semantics, alignment and unusual block ordering	Raw aligned packet dumps plus an independent decoder
PS2 skinning	Reserved influence byte meaning, palette relationship, use of 16-bit weight encoding across all models	Unmodified ped bytes, known weights and frame palette
Bone parameters	Full per-bone record layout and inverse-bind linkage	Matched skeleton/ANIM samples
Frame semantics	Meaning of all second matrices in every model class	Static, ped and cutscene reference models
Vehicle / cutscene flags	All detachable-part, hierarchy and render flags	Same part in multiple states and retail behavior
CTW	CTW PSP/DS MDL/WBL variants and model/texture mappings	Extracted matching archive and rendered reference
MH2 PC vertex strides	Published format-ID stride contradictions	Actual geometry buffers with +0x60 and +0x90 values
MH2 PS2/PSP/Wii	Complete console model record structures and packing	Paired original models per platform
WRLD / LVZ	All material-size variations and exact culling/strip-size semantics	World sectors with verifiable strip boundaries
DTZ	Embedded object boundaries and pointer/resource mapping	Container entry plus extracted object data


How to contribute a verified field
For a new structure or a correction, provide game, platform, model class, byte offset, field width, endian, a raw hex sample, the decoded value, and a repeatable validation test. For an inferred field, explain the alternative interpretations and why the proposed one fits the sample. A patch that works on one ped or one vehicle is useful evidence, but should not be promoted to a universal format rule until tested more broadly.
Sources, research history and further reading
This article consolidates the previous [BLeeds MDL wiki](https://github.com/spicybung/BLeeds/wiki/MDL) notes and extends them with cross-checks and explicit cautions about incomplete or internally inconsistent layouts. Specific technical references:
- BLeeds MDL wiki — original Leeds MDL documentation; this revision preserves its primary offsets and scope while reorganising and correcting selected sections.
- [AK-73 / Alex's PS2 Stories MDL importer (source)](https://github.com/spicybung/MDL_importer) — early LCS/VCS PS2 importer; includes section markers, frame traversal, strip parsing, bone-ID arrays and the historical packed-weight decoder.
- [AK-73's original importer release](https://libertycity.net/files/gta-liberty-city-stories/48613-mdl-importer-for-3ds-max.html) — historical description of supported PS2 importing and its limitations.
- [Grand Theft Wiki — Leeds Engine](https://www.grandtheftwiki.com/Leeds_Engine) — RenderWare-to-Rsl object relationships and the Stories relocated-file design.
- [Manhunt 2 MDL Format — technical specification](https://sor3nt.github.io/MH2_MDL_Format_Documentation.html) — MH2 PC entry index, bone records, material/geometry headers and known vertex-format IDs. Note: its nominal vertex-size table and some field-offset tables disagree; this page does not hide that discrepancy.
- [Manhunt Wiki — MDL](https://manhuntgame.fandom.com/wiki/MDL) — PC MH2 model-file locations, examples and tool references.
- [MDL Viewer 0.2.3 (PSP Stories)](https://libertycity.net/files/gta-vice-city-stories/227199-mdl-viewer-0.2.3-public.html) — additional evidence of practical PSP VCS simple-object viewing and stated limitations for other model classes.
Research credit: J-Fox (early PSP work), AK-73/Alex (PS2 importer and format research), and the GTA Stories, Manhunt and broader modding communities who have preserved format information and tools. Attribution to research does not imply endorsement of unverified byte interpretations.