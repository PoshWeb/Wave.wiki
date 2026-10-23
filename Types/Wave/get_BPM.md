# get_BPM
## Gets Wave BPM
### Gets a cached BPM value from a wave.

If no BPM has been provided, returns nothing.







<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Gets Wave BPM
.DESCRIPTION
    Gets a cached BPM value from a wave.

    If no BPM has been provided, returns nothing.
#>
if ($this.'#BPM') {
    return $this.'#BPM'
}
~~~
</details>

