# MLM FORMAT DOCUMENTATION

The MLM format is a format made to store score data for multiple (max 256) songs and sound effects.
Specifics such as channel count, instrument and SFX format depend on the driver that plays back the file.
This wiki assumes the MZS NeoGeo Audio Driver is used, with a YM2610.

* [**MLM Header**](#mlm-header)
* [**Songs**](#songs)
* [**Event Lists and Events**](#event-list-and-events)
  * [Timing](#timing)
  * [Notes](#notes)
  * [Commands](#commands)
* [**Instruments and Other Data**](#instruments-and-other-data)
  * [ADPCM-A Instrument Structure](#adpcm-a-instrument-structure)
  * [FM Instrument Structure](#fm-instrument-structure)
  * [SSG Instrument Structure and macro data](#ssg-instrument-structure-and-macro-data)

## MLM Header
An MLM data section always starts with the following header

|offsets | description                              | bytes 
|--------|------------------------------------------|-------
|$0000   | ADPCM-A SFX table offset                 | 2
|$0002   | Song count                               | 1
|$0003   | Song 0 bank                              | 1
|$0004   | Song 0 offset                            | 2
|$0006   | Song 0 padding                           | 1
|...     | ...                                      |
|$03FE   | [Song 255 bank]                          | 1
|$03FF   | [Song 255 offset]                        | 2
|$0401   | [Song 255 padding]                       | 1

## Songs
Each song is a collection of event lists (one for each supported channel), instruments, and song timing data.
Each song always starts with the following header:

offsets | description                  | bytes
--------|------------------------------|------
$0000   | Channel 0 Event List offset  | 2
...     | ...                          |
$001A   | Channel 12 Event List offset | 2
$001C   | Timer A counter              | 2
$001E   | Base time                    | 1
$001F   | Instrument offset            | 2

## Event List and Events
An event list  is an array of events.
An Event is either a note or a command. Notes contain pitch and timing information, commands do anything else needed in music
playback, ranging from pitch slides to ending the event list itself.
Each event begins with a byte to specify the type of event. If said byte is bigger than 127 the event is a note, else it's a command.

### Timing
Events might specify their own timing. Timing refers to how many ticks will be waited before executing the next event. Just
how long a tick is depends on the TMA Counter and Base Time specified in the header. 
The length of each tick is equal to `72 * (1024 - N) / 8000000 * B` seconds, where N is the Timer A Counter and B is the base time.
Often times events have no specified timer; it is implied they set the timing to 0 and thus execute the event next to them immediately after.

### Notes
Each note is 2 bytes long and it contains pitch and timing information. The way the data is structured is channel dependent.

|channel | format                                  | info                                                                        |
|--------|-----------------------------------------|-----------------------------------------------------------------------------|
|ADPCM-A | 1TTTTTTT'SSSSSSSS (Timing; Sample)      | The sample is an index to the currently selected ADPCM-A sample list        |
|FM      | 1TTTTTTT'-OOONNNN (Timing; Octave; Note)| The note specifies the pitch from C (0) to B (11), together with the octave |
|SSG     | 1TTTTTTT'NNNNNNNN (Timing; Note)        | The note is equal to `(octave-2) * 12 + note` (note is C to B, 0 to 11)     |

To play a C#3 and then wait 39 ticks, you'd encode the note in the following way:
* PA: `{$A7, $01}` (ADPCM-A has no pitch, what you'd usually do is have multiple samples for each pitch. this implies sample $00 is a C#3)
* FM: `{$A7, $31}`
* SSG: `{$A7, $0D}`

### Commands
A command can be of variable lengths. Often times a command has arguments, or the argument might be embedded in the first identifying byte to save space.

<details>
<summary>Command List</summary>

#### Command 0: End of event list
**format: `$00`**

this command ends the playback for the current channel

#### Command 1: Note off
**format: `$01 %TTTTTTTT (Timing)`**

#### Command 2: Change instrument
**format: `$02 %IIIIIIII (Instrument)`**

#### Command 3: Wait ticks (byte)
**format: `$03 %TTTTTTTT (Timing-1)`**

This command's range is 1\~256

#### Command 5: Set channel volume
**format: `$05 %VVVVVVVV (Volume)`**

#### Command 6: Set panning
**format: `$06 %LRTTTTTT (Left on; Right on; Timing)`**

*ADPCM-A and FM only*

#### Command 7: Set master volume
**format: `$07 %VVVVVVTT (Volume; Timing)`**

*ADPCM-A only*

#### Command 8: Set base time
**format: `$08 %BBBBBBBB (Base Time)`**

#### Command 9: Jump to sub-event list
**format `$09 %AAAAAAAA (Address LSB) %AAAAAAAA (Address MSB)`**

Does NOT allow nesting. Do not use this command in a sub event list.
Additionally, each sub event list will start with a standard volume 
($FF) and instrument ($00)

#### Command 10: Small position jump
**format: `$0A %OOOOOOOO (Offset)`**

Offset = destination addr. - (current event addr. + 1 + current event argc)

#### Command 11: Big position jump
**format: `$0B %AAAAAAAA (Address LSB) %AAAAAAAA (Address MSB)`**

#### Command 12: Portamento slide (Still not implemented)
**format: `$0C %SSSSSSSS (Signed pitch offset per tick) %TTTTTTTT (Timing)`**

#### Command 13: YM2610 Port A write
**format: `$0D %AAAAAAAA (Address) %DDDDDDDD (Data)`**

#### Command 14: YM2610 Port B write
**format: `$0E %AAAAAAAA (Address) %DDDDDDDD (Data)`**

#### Command 15: Set timer A frequency
**format: `$0F %AAAAAAAA (timer A MSB) %TTTTTTAA (Timing; timer A LSB)`**

#### Command 16\~31: Wait ticks (nibble)
**format: `$1T (Timing-1)`**

This command will wait 1\~16 ticks, since the timing used
is incremented by one. this means that if a 0 is specified, 
one tick will be waited.

#### Command 32: Return from sub event list
**format: `$20`**

#### Command 33: Pitch Upward slide
**format: `$21 $OO (unsigned pitch Offset per tick)`**

#### Command 34: Pitch Downward slide
**format: `$22 $OO (unsigned pitch Offset per tick)`**

#### Command 35: Reset pitch slide
**format: `$23`**

#### Command 40~43: Set positive pitch ofs
**format: `%001010PP (Pitch offset MSB) %PPPPPPPP (Pitch offset LSB)`**
Also resets the pitch slide in the channel it is used in.

#### Command 44~47: Set negative pitch ofs
**format: `%001011PP (Pitch offset MSB) %PPPPPPPP (Pitch offset LSB)`**
The pitch offset is UNSIGNED, it is assumed to be negative.
It also resets the pitch slide in the channel it is used in.

#### Command 48~63: Set Volume (byte)

FM, ADPCM:
	**format: `%0011SOOO (Sign bit; Offset)`**

The sign bit signifies whether the offset is positive (cleared) or negative (set). The offset is incremented (if positive) or decremented (if negative) by one; Thus the range is -8\~-1 and 1\~8.
The offset operates based on the YM2610 volume range ($00\~$7F for FM, $00\~$1F for ADPCMA), not the MLM range, this is done by shifting the offset to the left once for FM and thrice for ADPCMA. This is done after the offset is incremented.
WARNING: The volume isn't clamped, it can overflow and underflow! just know that it's stored in a single byte.

SSG:
	**format: `%0011VVVV (Volume)`**

In the case of SSG channels, the volume is set directly. The volume
range is the oned used in SSG registers, 0\~15
</details>


## Instruments and other data
An instrument is a 32 byte long sector of data that contains parameters that influence the sound of the channel.
An instrument's structure depends on its type. Often times an instrument contains pointers to data that can be located
anywhere in the MLM data section, that'll be referred as "other [instrument] data".
Instruments are stored consecutively, and pointed at by song headers. 

### ADPCM-A Instrument structure

offset | description            | bytes
-------|------------------------|------
$0000  | Pointer to sample list | 2
$0002  | Padding                | 30

### FM Instrument structure
check the [neogeodev wiki FM page](https://wiki.neogeodev.org/index.php?title=FM) for more information

offset | description                              | bytes
-------|------------------------------------------|------
$0000  | Feedback (FB) and Algorithm (ALGO)       | 1
$0001  | AM Sense (AMS), and PM Sense (PMS)       | 1
$0002  | OP enable                                | 1
$0003  | FM operator 1 data                       | 7
$000A  | FM operator 2 data                       | 7
$0011  | FM operator 3 data                       | 7
$0018  | FM operator 4 data                       | 7
$001F  | Padding                                  | 1

**OPERATOR DATA**
offset | description                              | bytes
-------|------------------------------------------|------
$0002  | Detune (DT) and Multiple (MUL)           | 1
$0003  | Total Level (Volume)                     | 1
$0004  | Key Scale (KS) and Attack Rate (AR)      | 1
$0005  | AM On (AM) and Decay Rate (DR)           | 1
$0006  | Sustain Rate (SR)                        | 1
$0007  | Sustain Level (SL) and Release Rate (RR) | 1
$0008  | Envelope generator                       | 1

### SSG Instrument structure and macro data

if a macro pointer is $0000, the macro will be disabled.
Mixing: 0 = None, 1 = Tone, 2 = Noise, 3 = Tone & Noise

offset | description                        | bytes
-------|------------------------------------|------
$0000  | Mixing                             | 1
$0001  | EG Enable                          | 1
$0002  | Volume envelope period fine tune   | 1
$0003  | Volume envelope period coarse tune | 1
$0004  | Volume envelope shape              | 1
$0005  | Pointer to mix macro               | 2
$0007  | Pointer to volume macro            | 2
$0009  | Pointer to arpeggio macro          | 2
$000A  | Padding                            | 21

#### Macro structure

offset | description                        | bytes
-------|------------------------------------|------
$0000  | Macro length - 1                   | 1
$0001  | Macro loop point                   | 1
$0002  | Macro data                         | 1..128/256

There are two kinds of macros, nibble macros and byte macros.
Nibble macros store two values per byte, they're used for mixing, noise tune and volume macros.
Byte macros store one value per byte, they're used for arpeggios.
Nibble macros can be up to 128 bytes big, Byte macros can instead reach 256 bytes of length.
The length of a macro is the count of how many values it contains.
Values in nibble macros are ordered in such a way that the sequence {0; 1; 2; 3} would be encoded as {$10; $32}.