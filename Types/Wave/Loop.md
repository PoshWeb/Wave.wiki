# Loop
## Loop a Wave
### Loops a Wave `-LoopCount` number of times.


### Outputs
audio/wav


A loop is just a repeat of the wave data, or a copy of the array.







<details><summary>Parameters</summary>


#### LoopCount


The Loop Count.  If no loop count is specified, will loop twice.


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|UInt16|1|false|false||


</details>
<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Loop a Wave
.DESCRIPTION
    Loops a Wave `-LoopCount` number of times.
.NOTES
    A loop is just a repeat of the wave data, or a copy of the array.
#>
[OutputType('audio/wav')]
param(
# The Loop Count.  If no loop count is specified, will loop twice.
[uint16]
$LoopCount
)

if (-not $LoopCount) { $LoopCount = 2 }

[byte[]]$data = $this.Data
# We can do this very easily in PowerShell,
# as multiplying a list by an integer duplicates the list.
# So we just `*` our existing data.
$waveFormat = $this.WaveFormat
return wave @waveFormat -PCM ($Data * $LoopCount)
~~~
</details>

