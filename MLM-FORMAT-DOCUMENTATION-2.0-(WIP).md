*THIS IS WIP AND IT REFERS TO THE ALPHA 2.0 BRANCH*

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
  * [SSG Instrument Structure](#ssg-instrument-structure)
  * [MLM Macro initialization data](#mlm-macro-initialization-data)
  * [Control Macro initialization data](#control-macro-initialization-data)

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
Each event begins with a byte to specify the type of event. If said byte0s most significant bit is set then the event is a note, else it's a command.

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
A command can be of variable lengths. Often times a command has arguments, or the argument might be embedded in the first identifying byte to save space.<br>
[**MLM Command Reference**](https://github.com/GbaCretin/Mezz-Estate-NeoGeo-Audio-Driver/wiki/MLM-Command-Reference)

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

### SSG Instrument structure

if a macro pointer is $0000, the macro will be disabled.<br/>
(None: 0, Tone: 1, Noise: 8, Tone and Noise: 9)

offset | description                        | bytes
-------|------------------------------------|------
$0000  | Mixing                             | 1
$0001  | EG Enable                          | 1
$0002  | Volume envelope period fine tune   | 1
$0003  | Volume envelope period coarse tune | 1
$0004  | Volume envelope shape              | 1
$0005  | Padding                            | 27

### MLM Macro initialization data
offset | description                        | bytes
-------|------------------------------------|------
$0000  | Command                            | 1
$0001  | Delay                              | 1
$0002  | Control Macro init. data           | 1..258

The delay value defines how many additional ticks should be waited
inbetween each time the macro is updated.
The control macro is assumed to be a byte macro.

### Control Macro initialization data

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