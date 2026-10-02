# SCM

`main.scm` is the compiled game script used by GTA III, GTA Vice City, GTA San Andreas, Liberty City Stories, and Vice City Stories.

The file contains the script header, the main script body, mission code, and, in San Andreas, references to external scripts stored in `script.img`.

A decompiled SCM source is arranged in the same order:

```text
header
main
missions
external scripts, San Andreas
```

## Contents

1. [File layout](#file-layout)
2. [Header](#header)
   1. [Object block](#object-block)
   2. [Mission block](#mission-block)
   3. [External-script block](#external-script-block)
   4. [Unknown San Andreas header fields](#unknown-san-andreas-header-fields)
3. [Main script](#main-script)
4. [Threads](#threads)
5. [Opcodes](#opcodes)
6. [Expressions](#expressions)
7. [Labels and jumps](#labels-and-jumps)
   1. [Unconditional jumps](#unconditional-jumps)
   2. [Gosub and return](#gosub-and-return)
   3. [Conditional jumps](#conditional-jumps)
8. [Missions](#missions)
9. [External scripts](#external-scripts)
10. [San Andreas script.img](#san-andreas-scriptimg)
11. [Source-only compiler constructs](#source-only-compiler-constructs)
12. [Binary/source relationship](#binarysource-relationship)

---

## File layout

A normal decompiled `main.scm` source is arranged as:

```text
HEADER

MAIN

MISSION 0
MISSION 1
MISSION 2
...

EXTERNAL SCRIPT 0
EXTERNAL SCRIPT 1
...
```

External scripts are only part of the San Andreas source layout.

The header describes data that the compiler places before the main executable script code.

The main section runs the persistent game threads.

Mission bodies follow the main section in the same order listed in the mission header.

San Andreas external scripts follow the mission section.

---

## Header

The decompiled header is written with `DEFINE` statements.

Common header blocks are:

```text
DEFINE OBJECTS
DEFINE OBJECT ...
DEFINE MISSIONS
DEFINE MISSION ...
```

San Andreas adds:

```text
DEFINE EXTERNAL_SCRIPTS
DEFINE SCRIPT ...
DEFINE UNKNOWN_EMPTY_SEGMENT
DEFINE UNKNOWN_THREADS_MEMORY
```

A stripped source without mission or external-script tables can omit the normal header.

## Object block

The imported-object block starts with:

```text
DEFINE OBJECTS 389
```

The number after `OBJECTS` is the number of object entries that follow.

Valid values are:

```text
0
positive integer
```

The object list follows immediately:

```text
DEFINE OBJECT INFO
DEFINE OBJECT SOME_MODEL
DEFINE OBJECT ANOTHER_MODEL
```

Imported objects are addressed by their position in the object table rather than by the normal IDE model ID.

Example:

```text
DEFINE OBJECT INFO
```

The same model can later appear as:

```text
0213: $PICKUP_INFO_HOSPITAL = create_pickup #INFO type 3 at 2027.77 -1420.52 16.49
```

or as its imported-object index:

```text
0213: $PICKUP_INFO_HOSPITAL = create_pickup -1 type 3 at 2027.77 -1420.52 16.49
```

`INFO` is the model name.

The first imported-object slot is unused by the game, which is why the first visible imported model is referenced as `-1`.

Models already defined through IDE data can be referenced by their normal model ID and do not need an imported-object entry.

If imported objects are omitted from source, Sanny Builder can generate entries for model names that are used by the script but not present in loaded IDE data.

## Mission block

The mission block starts with:

```text
DEFINE MISSIONS 135
```

The value is the number of mission entries.

Exactly that number of `DEFINE MISSION` entries must follow.

Example:

```text
DEFINE MISSION 0 AT @INITIAL
DEFINE MISSION 1 AT @INTRO_1
DEFINE MISSION 2 AT @MISSION_TWO
```

Format:

```text
DEFINE MISSION <index> AT @<label>
```

Fields:

```text
MISSION
    declares a mission entry

index
    mission number used by start_mission

AT
    begins the mission start-label field

@label
    label where the mission body begins
```

Example:

```text
DEFINE MISSION 0 AT @INITIAL
```

Mission number `0` starts at:

```text
:INITIAL
```

The mission order in the source must match the mission order in the header.

The mission count must match the number of mission definitions.

## External-script block

San Andreas adds external-script definitions.

Header:

```text
DEFINE EXTERNAL_SCRIPTS 78
```

The value is the number of external scripts compiled into `script.img`.

Each external script is declared with:

```text
DEFINE SCRIPT PLAYER_PARACHUTE AT @PLCHUTE
```

Format:

```text
DEFINE SCRIPT <name> AT @<label>
```

Fields:

```text
name
    script name stored in script.img

label
    source label where the script body begins
```

External-script ordinal numbers are used by script opcodes.

Example:

```text
08A9: load_external_script 0
```

External script `0` corresponds to the first defined external script.

### AAA script

San Andreas reserves the `AAA` external script.

The compiler can generate it automatically for compatibility with the original file layout.

Header behavior:

```text
DEFINE EXTERNAL_SCRIPTS 0
```

still produces the `AAA` script.

To suppress `script.img` generation:

```text
DEFINE EXTERNAL_SCRIPTS -1
```

Sanny Builder 3 also allows a custom `AAA` external script to be supplied by defining a script with that name.

External scripts are placed after all mission bodies in the decompiled source.

## Unknown San Andreas header fields

San Andreas sources can contain:

```text
DEFINE UNKNOWN_EMPTY_SEGMENT 0

DEFINE UNKNOWN_THREADS_MEMORY 574
```

These values belong to the San Andreas header.

Their exact runtime purpose is not documented in the supplied material.

---

## Main script

The main section begins immediately after the header.

Decompiler output commonly marks it with:

```text
//-------------MAIN---------------
```

The first automatically running thread is the `MAIN` thread.

It begins with:

```text
03A4: name_thread 'MAIN'
```

`MAIN` creates the other game threads during a new game.

Thread creation opcodes include:

```text
004F
00D7
```

`004F` can pass parameters to the new thread.

When loading a save, already-created threads are restored from the save data rather than created again from the beginning of `MAIN`.

The main section ends where Mission 0 begins.

---

## Threads

A script thread is a sequence of script instructions executed by the SCM virtual machine.

A thread contains:

```text
opcodes
expressions
labels
jumps
local variables
global variables
conditions
```

Example:

```text
03A4: name_thread 'MAIN'

:MAIN_LOOP
0001: wait 0
0002: jump @MAIN_LOOP
```

A thread runs until it is stopped or reaches an ending opcode.

Mission code and external scripts use the same basic execution model.

---

## Opcodes

An opcode is a numeric SCM instruction.

Example:

```text
0001: wait 0
```

`0001` is the opcode.

`wait` is the textual command name.

`0` is its parameter.

An opcode tells the game's script interpreter which operation to execute and how to interpret the following parameters.

Example:

```text
0001: wait 1000
```

This pauses the current thread for 1000 milliseconds.

Sanny Builder resolves opcode numbers and parameter definitions through its opcode INI data.

Opcode syntax in decompiled source generally follows:

```text
<opcode>: <command> <parameters>
```

Example:

```text
03A4: name_thread 'MAIN'
```

---

## Expressions

Sanny Builder can display some opcodes as expressions.

Examples:

```text
$var += 1
10 < 5@
&10 = 0
```

Expressions represent arithmetic, assignment, or comparison operations.

Examples include:

```text
assignment
addition
subtraction
comparison
logical checks
```

Expressions compile back into SCM opcodes and parameters.

A source expression is therefore syntax used by the compiler/decompiler, not a separate runtime bytecode class.

---

## Labels and jumps

A label marks a bytecode position.

Source label:

```text
:MAIN_177
```

Reference to the label:

```text
@MAIN_177
```

A label name must be unique within the source namespace used by the compiler.

During compilation, label references become script offsets.

The offset is relative to the relevant script block, such as the main script or a mission body.

## Unconditional jumps

An unconditional jump transfers execution directly to another label.

Example:

```text
jump @MAIN_177
```

Execution resumes at:

```text
:MAIN_177
```

Typical unconditional control-flow commands include:

```text
jump
goto
gosub
```

## Gosub and return

`gosub` jumps to a label while keeping a return point.

Example:

```text
gosub @MAIN_177
$var += 1

:MAIN_177
$var = 1
return
```

Execution order:

```text
gosub @MAIN_177

:MAIN_177
$var = 1
return

$var += 1
```

`return` resumes execution immediately after the most recent `gosub`.

`gosub` is used for reusable script subroutines.

## Conditional jumps

SCM conditions set the current condition result.

`jump_if_false` transfers execution when that result is false.

Example:

```text
00D6: if
08AB:   external_script 75 loaded
004D: jump_if_false @MAIN_4492
0913: run_external_script 75
```

Execution:

```text
08AB
    checks whether external script 75 is loaded

condition = true
    004D does not jump
    0913 runs external script 75

condition = false
    004D jumps to @MAIN_4492
```

`004D` is the normal `jump_if_false` opcode used by SCM conditions.

The basic pattern is:

```text
if
    condition
jump_if_false @FAIL

success path

:FAIL
```

---

## Missions

Mission code begins after the main section.

Mission 0 begins at the label declared for mission 0 in the header.

Example header:

```text
DEFINE MISSION 0 AT @INITIAL
```

Mission body:

```text
:INITIAL
```

Decompiler output often inserts comments such as:

```text
//-------------Mission 0---------------
```

Only one mission runs at a time.

`start_mission` loads the selected mission body into a separate mission memory area.

After loading, the mission executes as a script thread.

Mission code uses the same elements as main-script code:

```text
opcodes
expressions
labels
conditions
jumps
local variables
```

A mission ends with an ending opcode such as:

```text
end_thread
```

Mission bodies must appear in the same order as their `DEFINE MISSION` entries.

Mission code must remain contiguous. One mission cannot be split around another mission body.

---

## External scripts

San Andreas stores some scripts outside `main.scm` in:

```text
script.img
```

Each entry in `script.img` is a small SCM script.

External scripts do not have their own full `main.scm` header.

When Sanny Builder decompiles a complete San Andreas script set, the external script bodies are appended after the missions.

Example marker:

```text
//-------------External script 0 (PLAYER_PARACHUTE)---------------
```

The script begins at the label declared in the header:

```text
DEFINE SCRIPT PLAYER_PARACHUTE AT @PLCHUTE
```

Body:

```text
:PLCHUTE
```

An external script is a normal SCM thread with:

```text
opcodes
expressions
labels
conditions
jumps
```

It is loaded into a separate script memory area.

---

## San Andreas script.img

`script.img` contains the compiled external SCM scripts.

The main script references them by external-script index.

Relevant commands include:

```text
load_external_script
external_script ... loaded
run_external_script
```

Example:

```text
08A9: load_external_script 0
```

A condition can test whether an external script has finished loading:

```text
08AB: external_script 75 loaded
```

It can then be executed:

```text
0913: run_external_script 75
```

The index used by these opcodes corresponds to the order of `DEFINE SCRIPT` entries in the header.

---

## Source-only compiler constructs

Sanny Builder source can contain higher-level constructs that do not exist as separate structures in compiled SCM bytecode.

Examples:

```text
VAR
...
END

CONST
...
END

FOR
...
END
```

It can also contain compiler directives and macros.

These constructs are converted during compilation into normal SCM data:

```text
opcodes
parameters
labels
jumps
variables
```

Examples such as `headsa` and `headvc` are editor/compiler macros used to insert standard header templates.

They are not stored in the compiled `main.scm`.

---

## Binary/source relationship

The decompiled source is a readable representation of the compiled SCM.

Source:

```text
:MAIN_LOOP
0001: wait 0
0002: jump @MAIN_LOOP
```

Compiled form contains:

```text
opcode
typed parameters
encoded label offset
```

The source label name itself is not stored as the textual string `MAIN_LOOP`.

It becomes an address or offset used by the jump opcode.

The same applies to many compiler conveniences:

```text
symbolic model names
labels
expressions
macros
high-level source blocks
```

The compiled SCM contains the binary values required by the script interpreter.

The source file is therefore organized to reproduce:

```text
header metadata
main bytecode
mission bytecode
external-script definitions
external-script bytecode
```

in the order expected by the game.
