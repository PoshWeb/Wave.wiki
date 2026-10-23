# FrequencyToMidiNote
## Frequency to Midi Note
### Converts a Frequency to a Midi Note







<details><summary>Parameters</summary>


#### Frequency





|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Object|1|false|false||


</details>
<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Frequency to Midi Note
.DESCRIPTION
    Converts a Frequency to a Midi Note
.LINK
    https://en.wikipedia.org/wiki/MIDI_tuning_standard
#>
param($Frequency)

$midiNote = 69 + 12 * [Math]::Log($Frequency / 440,2)
$midiNote.pstypenames.add('MidiNote')
$midiNote
~~~
</details>

