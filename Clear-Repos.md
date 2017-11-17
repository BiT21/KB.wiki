# PowerShell command to clear Visual Studio Git Repos 
The goal of this PowerShell command is help to reduce the size of a Visual studio project local repo clone as an evolution [JamesMontemagno blog post](https://montemagno.com/easily-clean-bin-obj-folders/)

## Install instructions
All PowerShell consoles has a `$Profile` file that is executed on start.
`$home\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`
Create this file and copy the following code into it. 
``` powshell
<#
    .SYNOPSIS
    Help find and clean the bin/obj folders from VisualStudio project repos tree.
    .DESCRIPTION
    Find the bin/obj folders from a repos tree. Display how much space will be cleared and make the clean.
    .PARAMETER Path
    Root path from which start searching for folders.
    .PARAMETER Commit
    Flag to allow the function to remove folders.
    .LINK
    https://montemagno.com/easily-clean-bin-obj-folders/
    .EXAMPLE
    Clear-Repos .
    Checks and display space to be freed from the actual folder.
    .EXAMPLE
    Clear-Repos c:\code\github -Commit
    Remove all bin/obj folders child from c:\code\github and display the freed spaces.
#>
Function Clear-Repos
{
param (
        [parameter(mandatory=$true)][string] $Path,
        [parameter(mandatory=$false)][switch]$Commit
      )

    $folders = Get-ChildItem $Path -include bin,obj -Recurse 
    $folders | ft FullName
    
    $files = $folders | foreach($_) {Get-ChildItem  $_.FullName -Recurse }

    if($Commit)
    {
        $folders | foreach { remove-item $_.fullname -Force -Recurse }
    }

    $mo = ($files | Measure-Object -Property length -sum)    
    $mo.Count.ToString("0,0 Files - ") + ("{0:N2}" -f ($mo.sum / 1MB) + " MB")  
     
}
```
Next time you start a PowerShell command you will have `Clear-Repos` cmdlet available.

```
PS C:\Users\raulg> gcm Clear-Repos

CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Function        Clear-Repos
```

# CommandLet Parameters
For parameter details check commandlet help
```
PS C:\code\github\bit21> help Clear-Repos

NAME
    Clear-Repos

SYNOPSIS
    Help find and clean the bin/obj folders from VisualStudio project repos tree.


SYNTAX
    Clear-Repos [-Path] <String> [-Commit] [<CommonParameters>]


DESCRIPTION
    Find the bin/obj folders from a repos tree. Display how much space will be cleared and make the clean.


RELATED LINKS
    https://montemagno.com/easily-clean-bin-obj-folders/

REMARKS
    To see the examples, type: "get-help Clear-Repos -examples".
    For more information, type: "get-help Clear-Repos -detailed".
    For technical information, type: "get-help Clear-Repos -full".
    For online help, type: "get-help Clear-Repos -online"
```
## Run the Commandlet
Run the commandlet and specify the root folder of your Visual Studio solution and the output will show all the `bin` and `obj` folders in the solution with the calculated size of them. Running from the root folder will allow to use the `.` as root folder parameter.

```
PS C:\code\github\bit21\FileServicePlugin> Clear-Repos .

FullName
--------
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Abstractions\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Abstractions\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Android\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Android\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.iOS\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.iOS\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.NET\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.NET\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.UWP\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.UWP\obj
C:\code\github\bit21\FileServicePlugin\src\FileServiceTest\Plugin.FileService.NET.Test\bin
C:\code\github\bit21\FileServicePlugin\src\FileServiceTest\Plugin.FileService.NET.Test\obj


170 Files - 6,16 MB
PS C:\code\github\bit21\FileServicePlugin>
```
To remove this folders to reduce the size of your repro add the switch `-Commit` to the command.

```
PS C:\code\github\bit21\FileServicePlugin> Clear-Repos . -Commit

FullName
--------
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Abstractions\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Abstractions\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Android\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.Android\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.iOS\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.iOS\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.NET\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.NET\obj
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.UWP\bin
C:\code\github\bit21\FileServicePlugin\src\FileService\Plugin.FileService.UWP\obj
C:\code\github\bit21\FileServicePlugin\src\FileServiceTest\Plugin.FileService.NET.Test\bin
C:\code\github\bit21\FileServicePlugin\src\FileServiceTest\Plugin.FileService.NET.Test\obj

170 Files - 6,16 MB
PS C:\code\github\bit21\FileServicePlugin> 
```
Running the command again will show no folders and a size recovery of `0,00MB`
```
PS C:\code\github\bit21\FileServicePlugin> Clear-Repos .

00 Files - 0,00 MB
PS C:\code\github\bit21\FileServicePlugin>
```
Hope it's useful.