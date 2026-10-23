# Reverse
## Reverses waves.
### Reverses a wave, backmasking the audio.


### Outputs
Wave


This will reverse the samples in the wave, which will play the sound backwards





~~~PowerShell
wave note cafe reverse play
~~~


<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Reverses waves.
.DESCRIPTION
    Reverses a wave, backmasking the audio.
.NOTES
    This will reverse the samples in the wave, which will play the sound backwards
.LINK
    https://en.wikipedia.org/wiki/Backmasking
.EXAMPLE
    wave note cafe reverse play
#>
[OutputType('Wave')]
param()

$waveFormat = $this.WaveFormat
return wave @waveFormat -Samples (
    [Linq.Enumerable]::Reverse([double[]]$this.Samples)
)

~~~
</details>

