# FullSine
## Full Sine Generator
### Generates a Polyphinic Full Sine Wave of a `-Frequency`, for `-Duration`, at `-Volume`

This sound does not have a normal envelope, 
and will sound quite strong because it does not slope over time.


### Outputs
Wave




Generates a full sine wave of A4.
This will be louder than A4 in an envelope.
~~~PowerShell
wave fullsine 440
~~~
Generates a full sine wave of A4
and puts it in an envelope.
~~~PowerShell
wave fullsine 440 envelope
~~~


<details><summary>Parameters</summary>


#### Frequency


The frequency


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Object|1|false|false||


#### Duration


The duration to generate.


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|TimeSpan|2|false|false||


#### Volume


The volume.
If the current wave has set a `volume`, 
will use that volume.
Otherwise, will default to 1/([Math]::pi * 2)


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Double|3|false|false||


#### Time


The start time.


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Object|4|false|false||


#### SampleRate


The sample rate.
Will default to the `.SampleRate` of `$this` wave.
If there is no `$this` wave, will default to 44100


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|UInt32|5|false|false||


#### channelCount


The channel count.
Will default to the `.ChannelCount` of `$this` wave.
If there is no `$this` wave, will default to 1 (mono).


|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|UInt16|6|false|false||


</details>
<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Full Sine Generator
.DESCRIPTION
    Generates a Polyphinic Full Sine Wave of a `-Frequency`, for `-Duration`, at `-Volume`

    This sound does not have a normal envelope, 
    and will sound quite strong because it does not slope over time.
.EXAMPLE
    # Generates a full sine wave of A4.
    # This will be louder than A4 in an envelope.
    wave fullsine 440 
.EXAMPLE
    # Generates a full sine wave of A4
    # and puts it in an envelope.
    wave fullsine 440 envelope
#>
[OutputType('Wave')]
param(
# The frequency
[Alias('Hz')]
$Frequency = 440,

# The duration to generate.
[Timespan]$Duration = $(
    if ($this.BPM -is [TimeSpan]) {$this.BPM} 
    else { [TimeSpan]::FromSeconds(60/128) }
),

# The volume.
# If the current wave has set a `volume`, 
# will use that volume.
# Otherwise, will default to 1/([Math]::pi * 2)
[double]$Volume = $(
    if ($this.Volume) { $this.Volume } else { 1/([Math]::pi * 2) }
),

# The start time.
$Time,

# The sample rate.
# Will default to the `.SampleRate` of `$this` wave.
# If there is no `$this` wave, will default to 44100
[uint32]$SampleRate = $(
    if ($this.SampleRate) { $this.SampleRate } else { 44100 }
),

# The channel count.
# Will default to the `.ChannelCount` of `$this` wave.
# If there is no `$this` wave, will default to 1 (mono).
[uint16]$channelCount = $(
    if ($this.ChannelCount) { $this.ChannelCount } else { 1 }
)
)

$currentWave = $this
if (-not $currentWave) { $currentWave = wave }

# Calculate the number of samples
$numberOfSamples = [Math]::Round(
    $Duration.TotalSeconds * $SampleRate * $channelCount
)

$angles = $currentWave.MeasureAngle($Frequency, $SampleRate, $channelCount)

$waveFormat = $wave.WaveFormat

[double[]]$Samples =@(
    foreach ($t in 0..($numberOfSamples - 1)) {
        #region Polysine
        [double]$Sample = 0.0
        # Each successive angle will have a weighted volume
        # starting at full volume
        $angleWeight = 1.0
        # Take each of our angles and Add it Up
        foreach ($angle in $angles) {
            # Get the sine of the times and multiply by the weight.
            $Sample += [Math]::Sin($angle * $t) * $angleWeight
            # Then half the weight               
            $angleWeight/=2
        }
        $sample * $volume
        #endregion Polysine
    }        
)

# If we have not been provided a time
if (-not $time) {
    # add it to the end.
    $time = $this.Duration
}

if ($Time) {
    return $this.Add($samples, $time)
}
else {
    $waveFormat = $this.WaveFormat
    if (-not $waveFormat) {
        $waveFormat = @{}
    }
    return wave @waveFormat -Samples $Samples
}
~~~
</details>

