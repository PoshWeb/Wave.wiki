# set_Volume
## Sets BPM
### Sets a common BPM used by the wave.







<details><summary>Parameters</summary>


#### Volume





|required|type|position|pipeline|wildcard|aliases|
|-|-|-|-|-|-|
|false|Double|1|false|false||


</details>
<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Sets BPM
.DESCRIPTION
    Sets a common BPM used by the wave.
#>
param(
[double]
$Volume = $(1/[Math]::PI)
)

$this | 
    Add-Member NoteProperty '#Volume' $Volume -Force
return

~~~
</details>

