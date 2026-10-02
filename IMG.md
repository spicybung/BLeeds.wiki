# IMG Archive

GTA uses `*.img` archives to store game resources such as models, textures, collision files, binary IPL files, vehicle and pedestrian paths, animations, and external scripts.

Several IMG formats are used across the series. GTA III, Vice City, Liberty City Stories, and Vice City Stories use the Version 1 layout. Liberty City Stories and Vice City Stories also use a directory-less variant referred to here as Version 1A. San Andreas uses Version 2. GTA IV uses Version 3.

## Contents

1. [Version 1: GTA III, Vice City, LCS, VCS](#version-1-gta-iii-vice-city-lcs-vcs)
   1. [IMG and DIR files](#img-and-dir-files)
   2. [Sector alignment](#sector-alignment)
   3. [DIR structure](#dir-structure)
   4. [Stories Version 1 archives](#stories-version-1-archives)
   5. [GTA3PS2.IMG, GTA3PSP.IMG, and GTA3PSPHR.IMG](#gta3ps2img-gta3pspimg-and-gta3psphrimg)
   6. [Additional archives](#additional-archives)
2. [Version 1A: GTA LCS and GTA VCS](#version-1a-gta-lcs-and-gta-vcs)
   1. [Master and Slave WRLD streaming](#master-and-slave-wrld-streaming)
   2. [Extracting Version 1A archives](#extracting-version-1a-archives)
   3. [Building a DIR](#building-a-dir)
3. [Version 2: GTA San Andreas](#version-2-gta-san-andreas)
   1. [Header](#header)
   2. [Entry](#entry)
   3. [Archive expansion](#archive-expansion)
   4. [Additional archives](#additional-archives-gta-san-andreas)
4. [Version 3: GTA IV](#version-3-gta-iv)
   1. [Header](#version-3-header)
   2. [Archive directory](#archive-directory)
   3. [File descriptors](#file-descriptors)
   4. [File names](#file-names)
   5. [Encrypted archives](#encrypted-archives)

---

## Version 1: GTA III, Vice City, LCS, VCS

Version 1 uses two files:

```text
IMG
    Resource archive containing the file data.
    Extension: .img

DIR
    Directory containing the archive file table.
    Extension: .dir
```

### IMG and DIR files

The IMG contains the archived data. The DIR contains one fixed-size entry for each archived file.

Files are stored in 2048-byte blocks.

The IMG data is generally:

```text
unsorted
uncompressed
stored sequentially
not arranged as a directory tree
```

### Sector alignment

Version 1 uses 2048-byte sectors.

All file offsets in the DIR are expressed in sectors rather than bytes.

All file sizes in the DIR are also expressed in sectors.

A file smaller than one sector still occupies one complete sector in the archive.

Example:

```text
actual file size:       218 bytes
stored sector count:    1
space occupied in IMG:  2048 bytes
```

Byte offset:

```text
byte_offset = sector_offset * 2048
```

Allocated byte size:

```text
allocated_size = sector_count * 2048
```

The format's internal `CDIMAGE` naming comes from this sector-based archive system.

### DIR structure

A Version 1 DIR contains an array of 32-byte entries.

Entry count:

```text
entry_count = dir_file_size / 32
```

Each entry:

```text
Offset  Size  Type       Description
0x00    4     DWORD      File offset in IMG, in 2048-byte sectors
0x04    4     DWORD      File size in IMG, in 2048-byte sectors
0x08    24    CHAR[24]   File name
```

Binary layout:

```text
struct ImgDirEntry
{
    uint32 sectorOffset;
    uint32 sectorCount;
    char   fileName[24];
};
```

The file name field occupies exactly 24 bytes.

### Stories Version 1 archives

In Liberty City Stories and Vice City Stories, the following archives use the Version 1 layout:

```text
CUTS.IMG
MOCAP.IMG
GTA3PS2.IMG
GTA3PSP.IMG
GTA3PSPHR.IMG
```

Other Stories IMG archives use the Version 1A streaming layout described below.

The Version 1 format is also used by other Rockstar titles, including Bully: Scholarship Edition.

### GTA3PS2.IMG, GTA3PSP.IMG, and GTA3PSPHR.IMG

These archives do not use one visible external DIR file in the same way as a normal Version 1 archive.

The game accesses their contents through several directory tables, including separate tables for:

```text
animation objects
dynamic objects
textures
```

The IMG data itself remains sector-aligned.

### Additional archives

GTA III and Vice City can attach additional IMG archives through `gta.dat` or `gta_vc.dat`.

Syntax:

```text
CDIMAGE MODELS\FOO.IMG
```

The IMG and DIR use the same base name.

Example:

```text
MODELS\FOO.IMG
MODELS\FOO.DIR
```

Both files are stored under the game's `models` directory.

---

## Version 1A: GTA LCS and GTA VCS

Version 1A is used by Liberty City Stories and Vice City Stories for streamed world archives.

It keeps the 2048-byte sector alignment of Version 1 but removes the normal external DIR file.

The archive is indexed through WRLD/LVZ world-streaming data rather than a conventional 32-byte DIR table.

### Sector layout

Files remain aligned to:

```text
2048 bytes
```

Offsets are sector-based.

A subordinate resource begins at:

```text
byte_offset = sector_offset * 2048
```

### Master and Slave WRLD streaming

The master world resource is stored as an LVZ.

The LVZ contains the Master WRLD.

The Master WRLD contains tables describing subordinate streamed world resources.

The subordinate resources are Slave WRLD files.

The relationship is:

```text
LVZ
    Master WRLD
        -> Slave WRLD table
        -> radar texture table
        -> streamed resource references

IMG
    Slave WRLD data
    radar texture data
    other subordinate resources
```

Slave WRLD data contains a 32-byte global header.

The header includes a continuation offset into the IMG archive associated with the LVZ.

The Master WRLD tables are used to determine:

```text
where each Slave WRLD begins
which world group it belongs to
which subordinate radar texture belongs to it
where the next streamed resource begins
```

### Extracting Version 1A archives

The Master WRLD must first be obtained from the LVZ.

The LVZ can be decompressed with a zlib-compatible decompressor.

Stories WRLD Tool includes LVZ decompression and WRLD extraction support.

After the Master WRLD is available, its subordinate resource tables can be read.

The relevant tables include:

```text
Slave WRLD start table
radar texture start table
world-group information
IMG continuation offsets
```

Each Slave WRLD begins with a 32-byte global WRLD header.

The header contains the offset or continuation position for the related IMG data.

Automatic extraction is implemented by the `unimg` utility.

Stories WRLD Tool can:

```text
extract WRLD files from IMG archives
open WRLD files
view WRLD resources
extract WRLD resources
```

GTA Stories Texture Explorer can view and edit textures stored through the WRLD resource system.

### Building a DIR

A Version 1A archive has no normal external DIR file, but a synthetic DIR can be built.

Two approaches are documented:

```text
1. Extract a file table from game.dtz.

2. Scan for resource headers and create a nameless DIR.
```

YAIE can be used for header-based archive scanning.

A generated DIR does not change the original Version 1A streaming system. It provides a conventional sector table for tools that expect Version 1-style archive metadata.

---

## Version 2: GTA San Andreas

San Andreas uses Version 2 IMG archives.

Version 2 combines the archive directory and file data in the same `.img` file.

The directory is stored at the beginning of the archive.

File data remains aligned to 2048-byte sectors.

Offsets are measured from the beginning of the IMG file.

### Version 2 header

Header size:

```text
8 bytes
```

Layout:

```text
Offset  Size  Type      Description
0x00    4     CHAR[4]   Signature: "VER2"
0x04    4     DWORD     Number of directory entries
```

Binary structure:

```text
struct ImgV2Header
{
    char   signature[4];   // "VER2"
    uint32 entryCount;
};
```

### Entry

Each directory entry is 32 bytes.

Layout:

```text
Offset  Size  Type       Description
0x00    4     DWORD      File offset in archive, in 2048-byte sectors
0x04    4     DWORD      File size, in 2048-byte sectors
0x08    24    CHAR[24]   File name
```

Binary structure:

```text
struct ImgV2Entry
{
    uint32 sectorOffset;
    uint32 sectorCount;
    char   fileName[24];
};
```

The full directory size is:

```text
directory_size = entry_count * 32
```

The first file data normally begins after the header and directory, aligned to the archive's sector rules.

### Archive expansion

The Version 2 directory occupies space at the beginning of the IMG.

Adding more directory entries increases the size of the directory.

If the directory grows far enough to overlap the first archived file, the affected file data must be moved farther into the archive.

This is why expanding a Version 2 IMG can require relocating the first stored files.

### Additional archives, GTA San Andreas

San Andreas can attach additional IMG archives through `gta.dat`.

Syntax:

```text
IMG MODELS\FOO.IMG
```

The game supports 8 IMG archives by default.

Five additional archives can be attached through `gta.dat`.

IMG Limit Adjuster can increase this limit.

---

## Version 3: GTA IV

GTA IV uses Version 3 IMG archives.

The file format differs substantially from the older sector-table layouts, although file data is still aligned around 2048-byte sectors.

The archive directory can be encrypted.

## Version 3 header

Header size:

```text
20 bytes
```

Layout:

```text
Offset  Size  Type   Description
0x00    4     DWORD  Identifier: 0xA94E2A52
0x04    4     DWORD  Version: 3
0x08    4     DWORD  Object count
0x0C    4     DWORD  Directory size in bytes
0x10    2     WORD   Directory entry size, must be 0x10
0x12    2     WORD   Unknown
```

Binary structure:

```text
struct ImgV3Header
{
    uint32 identifier;
    uint32 version;
    uint32 objectCount;
    uint32 directorySize;
    uint16 directoryEntrySize;
    uint16 unknown;
};
```

Expected values:

```text
identifier          = 0xA94E2A52
version             = 3
directoryEntrySize  = 0x10
```

If the identifier does not equal `0xA94E2A52`, the archive directory header is encrypted.

## Archive directory

The Version 3 archive directory has two parts:

```text
1. file descriptors
2. file names
```

The descriptor array comes first.

The names follow in descriptor order.

## File descriptors

Each descriptor is 16 bytes.

The meaning of some fields depends on whether the archived file is an RSC resource.

The highest bit of `dwLength` identifies the descriptor form.

```text
dwLength high bit = 1  -> RSC file
dwLength high bit = 0  -> non-RSC file
```

Descriptor layout:

```text
Offset  Size  Field           RSC file                          Non-RSC file
0x00    4     dwLength        RSC header flags                  Object size
0x04    4     dwVersion       RSC header version                Unused
0x08    4     dwOffset        Offset in IMG, in blocks          Offset in IMG, in blocks
0x0C    2     wSectorCount    On-disk block count               On-disk block count
0x0E    2     wPaddingSize    PaddingSize + bit 13 set          PaddingSize
```

Binary structure:

```text
struct ImgV3Entry
{
    uint32 dwLength;
    uint32 dwVersion;
    uint32 dwOffset;
    uint16 wSectorCount;
    uint16 wPaddingSize;
};
```

### RSC descriptors

For an RSC entry:

```text
dwLength
    contains the flags field from the RSC header

dwVersion
    contains the version field from the RSC header

dwOffset
    contains the archive offset in blocks

wSectorCount
    contains the on-disk block count

wPaddingSize
    contains PaddingSize with bit 13 set
```

The descriptor stores memory/page information required by the RSC resource loader rather than only a simple file length.

### Non-RSC descriptors

For a non-RSC entry:

```text
dwLength
    total object size

dwVersion
    unused

dwOffset
    archive offset in blocks

wSectorCount
    on-disk block count

wPaddingSize
    unused bytes in the final block
```

### PaddingSize

`PaddingSize` is the unused area at the end of the final stored block.

For non-RSC files:

```text
wPaddingSize = PaddingSize
```

For RSC files:

```text
wPaddingSize = PaddingSize with bit 13 set
```

## File names

The file-name table follows the descriptor array.

Names are stored as null-terminated strings:

```text
filename.ext\x00
filename2.ext\x00
filename3.ext\x00
...
```

The name order matches the descriptor order.

Descriptor `n` uses file name `n`.

## Encrypted archives

A Version 3 archive is treated as encrypted when the header identifier does not initially equal:

```text
0xA94E2A52
```

Reading procedure:

```text
1. Read the 20-byte archive header.

2. Decrypt only the first 16 bytes of the header.

3. Check the identifier again.

4. Read the directory size from the decrypted header.

5. Read the directory.

6. Round the decrypt length down to a multiple of 16 bytes.

7. Decrypt that portion of the directory.
```

Example:

```text
directory size:      259 bytes
AES block size:       16 bytes
bytes decrypted:     256 bytes
bytes left as-is:      3 bytes
```

The encryption used by GTA IV IMG archives is AES.

The first 16 bytes of the header are encrypted because AES operates on 16-byte blocks.

The final 4 bytes of the 20-byte header are not included in that first decrypted block.

For the directory:

```text
decrypt_size = directory_size & ~0xF
```

Equivalent:

```text
decrypt_size = (directory_size // 16) * 16
```

Only `decrypt_size` bytes are decrypted.

Any remaining bytes after that aligned length remain outside the AES operation.
