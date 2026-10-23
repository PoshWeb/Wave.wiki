# MidiNoteToFrequency
## Midi Note to Frequency
### Converts a Midi Note to a Frequency







<details><summary>Parameters</summary>


#### midiNote


The midi note


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Double|1|false|false||


</details>
<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Midi Note to Frequency 
.DESCRIPTION
    Converts a Midi Note to a Frequency
.LINK
    https://en.wikipedia.org/wiki/MIDI_tuning_standard
#>
param(
# The midi note
[double]
$midiNote
)

$frequency = 440.0 * [Math]::Pow(
    2,
    (($MidiNote - 69)/12)
)
$frequency.pstypenames.add('Frequency')
$frequency
~~~
</details>

