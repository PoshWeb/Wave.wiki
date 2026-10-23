# get_WaveLength
## Gets the Wave Length
### Gets the length of the Wave.  

This should be the length of the stream.







<details><summary>View Source</summary>


~~~PowerShell
<#
.SYNOPSIS
    Gets the Wave Length
.DESCRIPTION
    Gets the length of the Wave.  
    
    This should be the length of the stream.
#>
$null = $this.Seek(4, 'Begin')
[IO.BinaryReader]::new($this).ReadUInt32() + 8
~~~
</details>

