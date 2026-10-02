# ANIM

**ANIM** is a Rockstar Leeds animation format used by **Grand Theft Auto: Liberty City Stories**, **Grand Theft Auto: Vice City Stories**, and **Manhunt 2**.

ANIM stores animation clips, per-bone transform tracks, compressed keyframes, timing, bone identifiers, and relocation data. The skeleton itself is stored in the model file. ANIM supplies transforms that are matched to the model's frame/bone hierarchy.

The format is not RenderWare IFP. Leeds games can use IFP alongside ANIM, but the two formats have different containers, track structures, compression, and bone mapping.

## Contents

1. [Game and platform coverage](#game-and-platform-coverage)
2. [Binary conventions](#binary-conventions)
3. [High-level structure](#high-level-structure)
4. [Container header](#container-header)
5. [Animation pointer table](#animation-pointer-table)
6. [Animation entry](#animation-entry)
7. [Bone track table](#bone-track-table)
8. [Bone track flags](#bone-track-flags)
9. [Compressed keyframes](#compressed-keyframes)
10. [Frame stride](#frame-stride)
11. [Timing](#timing)
12. [Bone identifiers](#bone-identifiers)
13. [LCS and VCS ped mapping](#lcs-and-vcs-ped-mapping)
14. [22-track body animations](#22-track-body-animations)
15. [Root translation](#root-translation)
16. [ANIM and MDL relationship](#anim-and-mdl-relationship)
17. [Platform notes](#platform-notes)
18. [Manhunt 2](#manhunt-2)
19. [Related animation formats](#related-animation-formats)
20. [Undocumented fields](#undocumented-fields)

## Game and platform coverage

| Game | Platform | ANIM status |
|---|---|---|
| Grand Theft Auto: Liberty City Stories | PSP | Leeds ANIM/CAnimBlendTree animation data |
| Grand Theft Auto: Liberty City Stories | PS2 | Leeds ANIM/CAnimBlendTree animation data |
| Grand Theft Auto: Vice City Stories | PSP | Leeds ANIM/CAnimBlendTree animation data |
| Grand Theft Auto: Vice City Stories | PS2 | Leeds ANIM/CAnimBlendTree animation data |
| Manhunt 2 | PS2 | Leeds animation data; game-specific track/bone handling |
| Manhunt 2 | PSP | Leeds animation data; game-specific track/bone handling |
| Manhunt 2 | PC | Leeds-derived animation data and game-specific animation banks |
| Manhunt 2 | Wii | Leeds-derived animation data; platform-specific storage |

The same extension does not guarantee the same binary layout across LCS, VCS, and Manhunt 2. The game and target platform should be known before parsing.

## Binary conventions

Unless stated otherwise:

```text
1b   = 1 byte
2b   = 2 bytes
4b   = 4 bytes
6b   = 6 bytes
8b   = 8 bytes
12b  = 12 bytes
24b  = 24 bytes

u16  = unsigned 16-bit integer
u32  = unsigned 32-bit integer
f16  = IEEE-754 half-precision float
f32  = IEEE-754 single-precision float
ptr  = 32-bit file-local/relocated pointer
```

Documented Stories ANIM data is little-endian.

Quaternions are written here as:

```text
X, Y, Z, W
```

Translations and scales are written as:

```text
X, Y, Z
```

## High-level structure

A Stories ANIM file contains:

```text
ANIM container header
Animation pointer table
Animation entries
Bone track tables
Compressed keyframe data
Relocation table
```

Binary overview:

```text
ANIM
|
+-- 0x00  container header                    0x20 bytes
|
+-- 0x20  animation pointer table             variable
|   +-- ptr animation 0
|   +-- ptr animation 1
|   +-- ...
|   +-- 0 terminator
|
+-- animation entry 0                         0x24 bytes
|   +-- bone-track table pointer
|   +-- name[24]
|   +-- bone-track count
|   +-- unknown u16
|   +-- total animation time
|
+-- animation entry 1
+-- ...
|
+-- bone-track table(s)                       12 bytes per track
|   +-- flags
|   +-- keyframe count
|   +-- keyframe-data pointer
|   +-- bone key
|
+-- compressed keyframes                      variable
|
+-- relocation table                         4 bytes per entry
```

## Container header

Stories ANIM begins with the byte sequence:

```text
mina
```

This is the little-endian form of the ANIM identifier.

The currently documented 0x20-byte header is:

```text
0x00  4b   signature / ident
0x04  4b   reserved / shrink field
0x08  4b   logical file size
0x0C  4b   relocation-table offset
0x10  4b   relocation-table offset, repeated
0x14  4b   number of relocation entries
0x18  4b   container-specific field
0x1C  4b   allocated-memory / container field
```

Known parser checks:

```text
signature == "mina"
logical file size >= 0x20
relocation table lies inside the file
animation pointer table begins at 0x20
```

The values at `0x0C` and `0x10` normally identify the same relocation-table offset.

ANIM belongs to the same Leeds relocatable-object family as MDL. Pointer-bearing fields are stored as file-local values and are fixed when loaded into memory.

## Animation pointer table

The animation pointer table begins at:

```text
0x20
```

Each entry is a 32-bit pointer/offset to one animation entry:

```text
0x20  4b  pointer to animation 0
0x24  4b  pointer to animation 1
0x28  4b  pointer to animation 2
...
```

The table terminates with a zero pointer.

A valid animation pointer should lead to a structure containing:

```text
bone-track table pointer
printable animation name
bone-track count
animation duration
```

The number of animations is therefore derived from the pointer table rather than a separate count field in the documented header.

## Animation entry

One animation entry is 36 bytes:

```text
0x00  4b   pointer to bone-track table
0x04  24b  animation name, NUL-terminated ASCII
0x1C  2b   number of bone tracks
0x1E  2b   unknown
0x20  4b   total animation time, f32
```

Example layout:

```text
+0x00  boneTable
+0x04  "WEAPON_AK_body\0..."
+0x1C  trackCount
+0x1E  unknown
+0x20  totalTime
```

Animation names are stored directly in the entry and occupy a fixed 24-byte field.

One ANIM file can contain multiple animation clips.

## Bone track table

Each animation entry points to an array of 12-byte bone-track records.

```text
0x00  2b   flags
0x02  2b   keyframe count
0x04  4b   pointer to compressed keyframe data
0x08  4b   bone key
```

Record size:

```text
12 bytes
```

The number of records is stored in the parent animation entry.

The bone key can be used in more than one way. Some tracks contain a direct bone ID. Other tracks use the complete key or its upper 16 bits as a lookup value.

Useful decomposition:

```text
low16  = bone_key & 0xFFFF
hash16 = bone_key >> 16
```

When flag `0x0010` is set:

```text
direct_bone_id = low16
```

Do not use raw table order as a replacement for a valid bone ID when direct IDs or keyed mappings are available.

## Bone track flags

The documented track flags include:

```text
0x0001  rotation present
0x0002  translation present
0x0004  scale present
0x0010  low 16 bits of bone key contain a direct bone ID
```

The first three flags directly control the compressed frame layout.

Examples:

```text
flags = 0x0001
rotation + time

flags = 0x0003
rotation + time + translation

flags = 0x0007
rotation + time + translation + scale

flags = 0x0013
rotation + time + translation + direct bone ID
```

Other flag bits are not fully documented.

## Compressed keyframes

ANIM keyframes use half-precision floating-point storage.

A keyframe is assembled from the fields selected by the bone-track flags.

Field order:

```text
rotation, if present
delta time
translation, if present
scale, if present
```

### Rotation

Rotation is stored as four half floats:

```text
X  f16
Y  f16
Z  f16
W  f16
```

Size:

```text
8 bytes
```

Decoded form:

```text
quat = (X, Y, Z, W)
```

### Delta time

Every keyframe contains a half-float delta time:

```text
deltaTime  f16
```

Size:

```text
2 bytes
```

This field is always present even when the track contains no translation or scale.

### Translation

When flag `0x0002` is set:

```text
X  f16
Y  f16
Z  f16
```

Size:

```text
6 bytes
```

### Scale

When flag `0x0004` is set:

```text
X  f16
Y  f16
Z  f16
```

Size:

```text
6 bytes
```

Default values for fields omitted by the flags are:

```text
rotation    = (0, 0, 0, 1)
translation = (0, 0, 0)
scale       = (1, 1, 1)
```

## Frame stride

The keyframe size is calculated directly from the track flags.

Base size:

```text
2 bytes
```

The base is the mandatory delta-time field.

Additional fields:

```text
+8 bytes   if rotation is present
+6 bytes   if translation is present
+6 bytes   if scale is present
```

Formula:

```text
stride = 2

if flags & 0x0001:
    stride += 8

if flags & 0x0002:
    stride += 6

if flags & 0x0004:
    stride += 6
```

Common sizes:

| Flags | Data | Stride |
|---|---|---:|
| `0x0001` | rotation + time | 10 bytes |
| `0x0002` | time + translation | 8 bytes |
| `0x0003` | rotation + time + translation | 16 bytes |
| `0x0004` | time + scale | 8 bytes |
| `0x0005` | rotation + time + scale | 16 bytes |
| `0x0006` | time + translation + scale | 14 bytes |
| `0x0007` | rotation + time + translation + scale | 22 bytes |

`0x0010` changes bone-key interpretation and does not add bytes to the frame.

## Timing

Keyframe time is stored as a sequence of half-float deltas.

Absolute track time is reconstructed by accumulation:

```text
absolute_time = 0

for frame in track:
    absolute_time += frame.delta_time
```

The animation entry also contains a 32-bit total duration:

```text
animation.total_time
```

Track key counts can differ. Each track advances using its own delta-time sequence.

A tested Stories file contained:

```text
file size: 6144 bytes
clips: 2
tracks: 22
frames: 22
duration: 0.80 seconds
```

The active clip in that test was:

```text
WEAPON_AK_body
```

## Bone identifiers

ANIM does not contain the complete skeleton. It identifies the target bones used by an MDL skeleton.

A track can be resolved using:

```text
direct bone ID
full 32-bit bone key
upper 16-bit hash/key
known compact track order
```

Direct bone IDs should be preferred when present.

For a direct-ID track:

```text
flags & 0x0010 != 0
bone_id = bone_key & 0xFFFF
```

The upper 16 bits should not be discarded globally. Hash/keyed animations use them for track matching.

## LCS and VCS ped mapping

Common Stories body bone IDs include:

```text
0   root
1   pelvis
2   spine
3   spine1
4   neck
5   head

21  left upper arm
22  left forearm
23  left hand
24  left finger
25  left thumb

31  right upper arm
32  right forearm
33  right hand
34  right finger
35  right thumb

41  left thigh
42  left calf
43  left foot

51  right thigh
52  right calf
53  right foot
```

The model's frame list is not guaranteed to be stored in this numeric order.

For VCS ped models, bone frames can be physically allocated in a different sequence from the animation ID sequence. Track matching must therefore use the model's real bone/frame metadata rather than:

```text
animation_track_index == frame_array_index
```

That assumption produces crossed limbs, swapped arms or legs, and incorrect hierarchy transforms.

VCS models can contain additional frames such as a jaw. A model may therefore contain more skeleton frames than a compact body animation contains tracks.

## 22-track body animations

Stories contains compact body animations with 22 coherent animation tracks.

A 22-track animation does not mean that the target MDL contains only 22 bones.

A VCS ped can contain a 25-frame/bone skeleton while the active animation drives only the main body tracks.

Typical compact-body coverage includes:

```text
pelvis / torso chain
head
left arm
right arm
left leg
right leg
```

Extra frames can remain in bind pose or follow their parent when the clip does not contain a matching track.

For compact tracks, a known channel order can be used when explicit IDs are absent, but explicit direct IDs remain the stronger mapping source.

The compact track table should not be applied by blindly taking the first 22 MDL frames.

## Root translation

Root translation and root rotation are separate channels.

A clip can contain:

```text
root rotation
root translation
both
neither
```

Some gameplay clips require root translation to be suppressed when previewed on a stationary character. That is an application rule, not a change to the stored ANIM data.

The raw ANIM translation should still be decoded and retained.

For layered weapon animation, the lower body can remain under another animation while upper-body tracks are applied from the weapon clip. This again belongs to animation blending rather than the binary ANIM format.

## ANIM and MDL relationship

The MDL contains:

```text
frame hierarchy
bone IDs
bone names
bind/local matrices
inverse bind matrices
skinning influences
```

ANIM contains:

```text
animation clip names
target bone keys/IDs
key counts
compressed rotation
compressed translation
compressed scale
key timing
```

The relationship is:

```text
ANIM track
    -> resolve bone key / bone ID
    -> matching MDL frame/bone
    -> decode local transform keys
    -> combine with parent hierarchy
    -> apply skinning through the MDL inverse-bind data
```

The ANIM track index is not the skeleton hierarchy index.

The MDL bind pose should not be discarded when a channel is missing. Missing rotation, translation, or scale components use the model/bind state required by the animation solver.

## Relocation table

The relocation table contains 32-bit entries identifying pointer-bearing locations in the ANIM object dump.

Container fields provide:

```text
relocation-table offset
relocation count
```

Entries are four bytes each:

```text
relocation_table[i]  u32
```

When loaded, the Leeds runtime resolves the local pointers into memory addresses.

The relocation table is part of the serialized object structure. It should be preserved or rebuilt when writing a modified ANIM file.

## Platform notes

### Liberty City Stories PSP

LCS PSP uses Leeds ANIM data tied to the PSP model skeleton.

The MDL and ANIM must be matched through their Leeds bone mapping rather than assumed file order.

PSP ANIM should not be converted into PS2 MDL frame order as an intermediate representation.

### Liberty City Stories PS2

LCS PS2 uses the same Leeds animation concepts:

```text
CAnimBlendTree clips
bone tracks
compressed half-float transforms
relocated pointers
MDL bone mapping
```

The PS2 model layout differs from PSP, so the same ANIM-side bone identifier can resolve to a differently laid-out MDL structure.

### Vice City Stories PSP

VCS PSP uses the VCS skeleton/bone scheme and can contain compact body tracks.

Model frame allocation order is separate from animation ID order.

### Vice City Stories PS2

VCS PS2 uses the VCS skeleton scheme with PS2 MDL data.

A tested VCS ped model contained:

```text
25 RslTAnim/RslNode frame-bone entries
24 resolved parent links
24/25 direct animation bone IDs
```

A tested attached ANIM contained:

```text
2 clips
22 tracks
22 frame records in the active compact clip
0.80 second duration
```

This is a normal example of an animation driving fewer tracks than the model contains bones.

### Cross-platform rule

Do not map ANIM by physical MDL frame order.

Use:

```text
game
platform
bone ID/key
frame metadata
known skeleton mapping
```

before falling back to compact track order.

## Manhunt 2

Manhunt 2 uses the Leeds animation system but has game-specific animation data and bone naming.

The PS2, PSP, PC, and Wii versions should be treated as separate platform targets.

Manhunt 2 animation handling encountered in Leeds tooling includes both ANIM-style data and IFP/ANPK-family animation banks. These are separate parsers.

Do not identify an ANPK/IFP structure as Leeds ANIM only because both ultimately contain bone transforms.

Common Manhunt animation-bank identifiers include structures such as:

```text
ANPK
SEQU
SEQT
```

Those belong to the IFP/animation-bank side and are not the `mina` Stories ANIM container described above.

The Leeds ANIM importer should therefore identify the container before reading tracks:

```text
"mina" -> Leeds ANIM parser

ANPK / SEQU / SEQT
    -> Manhunt/IFP animation-bank parser
```

Manhunt bone IDs and channel order should be taken from the Manhunt skeleton rather than GTA Stories fallback maps.


## Related animation formats

### IFP

IFP is a separate RenderWare-era animation container used by GTA and Manhunt titles.

It can contain animation packages, sequences, bone tracks, rotations, translations, and timing, but its binary structures are not interchangeable with Leeds ANIM.

### ANPK

`ANPK` is an animation-package identifier used by IFP-family files.

It is not the Stories `mina` ANIM header.

### SEQU and SEQT

`SEQU` and `SEQT` are sequence-related structures found in IFP/Manhunt animation-bank handling.

They should not be parsed as CAnimBlendTree ANIM entries.

### MDL

MDL supplies the skeleton and skinning target used by ANIM.

An ANIM file without its matching model can still be decoded structurally, but correct bone names, hierarchy placement, and final mesh deformation require the target skeleton.

## Undocumented fields

The following parts still require complete binary documentation:

```text
ANIM header field at 0x04
ANIM header fields at 0x18 and 0x1C
animation-entry field at 0x1E
all bone-track flag bits beyond 0x0001, 0x0002, 0x0004, and 0x0010
complete hash/key generation rules for non-direct-ID tracks
all LCS/VCS animation classes outside the currently decoded CAnimBlendTree layout
all Manhunt 2 platform-specific Leeds ANIM variants
runtime interpolation rules for every track type
runtime blending rules between full-body, partial-body, weapon, facial, and cutscene tracks
```

These fields should be preserved by writers when their meaning is not known.

## Binary reference

### Container

```text
ANIM container
size: 0x20 bytes

0x00  u32  ident                         bytes "mina"
0x04  u32  reserved / shrink
0x08  u32  logical file size
0x0C  u32  relocation table offset
0x10  u32  relocation table offset copy
0x14  u32  relocation entry count
0x18  u32  unknown/container field
0x1C  u32  allocated-memory/container field
```

### Animation pointer table

```text
starts at 0x20

0x00  ptr  animation entry
0x04  ptr  animation entry
...
0xXX  u32  0 terminator
```

### Animation entry

```text
size: 0x24 bytes

0x00  ptr   bone-track table
0x04  char  name[24]
0x1C  u16   bone-track count
0x1E  u16   unknown
0x20  f32   total animation time
```

### Bone track

```text
size: 0x0C bytes

0x00  u16  flags
0x02  u16  keyframe count
0x04  ptr  keyframe data
0x08  u32  bone key
```

### Keyframe

```text
variable size

if flags & 0x0001:
    0x00  f16[4]  quaternion X Y Z W

always:
    f16           delta time

if flags & 0x0002:
    f16[3]        translation X Y Z

if flags & 0x0004:
    f16[3]        scale X Y Z
```

### Bone-key direct-ID rule

```text
if flags & 0x0010:
    direct_bone_id = bone_key & 0xFFFF

hash16 = bone_key >> 16
low16  = bone_key & 0xFFFF
```

### Keyframe stride

```text
stride = 2
stride += 8 if rotation flag is set
stride += 6 if translation flag is set
stride += 6 if scale flag is set
```

ANIM is therefore a relocatable Leeds animation object containing one or more named clips, an array of target-bone tracks for each clip, and compact half-float transform keys. Correct playback depends on matching those tracks to the correct MDL skeleton rather than treating track order as skeleton order.