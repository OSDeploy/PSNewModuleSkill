# Style Templates

Exact file content templates for each script style. Replace all `<Placeholder>` values with the actual values collected in Step 1.

**Substitution reference:**

| Placeholder | Source |
|-------------|--------|
| `<ScriptName>` | `script_name` from Call 1 |
| `<Version>` | `version` from Call 2 (default `1.0.0`) |
| `<GUID>` | Fresh GUID from `[System.Guid]::NewGuid().ToString()` |
| `<Author>` | `author` from Call 2 |
| `<CompanyName>` | `company_name` from Call 2 |
| `<Tags>` | `tags` from Call 2 (space-separated, no commas, no quotes) |
| `<LicenseUri>` | `license_uri` from Call 2 |
| `<ProjectUri>` | `project_uri` from Call 2 |
| `<Description>` | `description` from Call 1 |

---

## Shared: PSScriptInfo Block

The `<#PSScriptInfo ... #>` block is **identical** across all styles. Only the `#Requires` directives below it differ by compatibility choice. Place this block as the **very first content** in every generated `.ps1` file.

```powershell
<#PSScriptInfo

.VERSION <Version>

.GUID <GUID>

.AUTHOR <Author>

.COMPANYNAME <CompanyName>

.COPYRIGHT (c) 2026 <Author>. All rights reserved.

.TAGS <Tags>

.LICENSEURI <LicenseUri>

.PROJECTURI <ProjectUri>

.ICONURI

.EXTERNALMODULEDEPENDENCIES

.REQUIREDSCRIPTS

.EXTERNALSCRIPTDEPENDENCIES

.RELEASENOTES
## <Version>
- Initial release

#>
```

---

## Shared: #Requires Directives

Place these on the lines **immediately after** the PSScriptInfo block (after one blank line).

**PS5.1 (Windows PowerShell + PS7):**
```powershell
#Requires -Version 5.1
```

**PS7 Core-only:**
```powershell
#Requires -Version 7.2
#Requires -PSEdition Core
```

**PS7 Cross-Platform:**
```powershell
#Requires -Version 7.2
#Requires -PSEdition Core
```

---

## BasicScript

File: `Scripts/<ScriptName>/<ScriptName>.ps1`

The recommended style. `[CmdletBinding()]` at the script level with a straightforward `param` block and direct logic. Suitable for most PSGallery scripts.

```powershell
<#PSScriptInfo

.VERSION <Version>

.GUID <GUID>

.AUTHOR <Author>

.COMPANYNAME <CompanyName>

.COPYRIGHT (c) 2026 <Author>. All rights reserved.

.TAGS <Tags>

.LICENSEURI <LicenseUri>

.PROJECTURI <ProjectUri>

.ICONURI

.EXTERNALMODULEDEPENDENCIES

.REQUIREDSCRIPTS

.EXTERNALSCRIPTDEPENDENCIES

.RELEASENOTES
## <Version>
- Initial release

#>

#Requires -Version 5.1

<#
.SYNOPSIS
    One-line summary of what the script does.

.DESCRIPTION
    <Description>

.PARAMETER Name
    The name to process.

.EXAMPLE
    PS> .\<ScriptName>.ps1 -Name 'Example'

    Processes the value 'Example' and returns the result.

.NOTES
    Author: <Author>
    Version: <Version>
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory, ValueFromPipeline)]
    [ValidateNotNullOrEmpty()]
    [string]$Name
)

begin {
    Write-Verbose "[$($MyInvocation.MyCommand)] Starting"
}

process {
    Write-Verbose "[$($MyInvocation.MyCommand)] Processing: $Name"

    [PSCustomObject]@{
        Name      = $Name
        Processed = $true
        Timestamp = Get-Date
    }
}

end {
    Write-Verbose "[$($MyInvocation.MyCommand)] Finished"
}
```

> **PS7 Core-only / Cross-Platform:** replace `#Requires -Version 5.1` with the appropriate PS7 directives from the Shared section above. For Cross-Platform, guard any OS-specific paths:
> ```powershell
> if ($IsWindows) {
>     $configPath = Join-Path $env:APPDATA '<ScriptName>'
> } elseif ($IsLinux -or $IsMacOS) {
>     $configPath = Join-Path $HOME '.<ScriptName>'
> }
> ```

---

## AdvancedScript

File: `Scripts/<ScriptName>/<ScriptName>.ps1`

Full `ShouldProcess` support, structured `try/catch/finally`, and rich verbose/debug output. Use when the script modifies state (files, registry, services, remote resources).

```powershell
<#PSScriptInfo

.VERSION <Version>

.GUID <GUID>

.AUTHOR <Author>

.COMPANYNAME <CompanyName>

.COPYRIGHT (c) 2026 <Author>. All rights reserved.

.TAGS <Tags>

.LICENSEURI <LicenseUri>

.PROJECTURI <ProjectUri>

.ICONURI

.EXTERNALMODULEDEPENDENCIES

.REQUIREDSCRIPTS

.EXTERNALSCRIPTDEPENDENCIES

.RELEASENOTES
## <Version>
- Initial release

#>

#Requires -Version 5.1

<#
.SYNOPSIS
    One-line summary of what the script does.

.DESCRIPTION
    <Description>

.PARAMETER Name
    The target name to act on.

.PARAMETER Force
    Suppresses confirmation prompts.

.EXAMPLE
    PS> .\<ScriptName>.ps1 -Name 'Target'

    Performs the operation on 'Target' with confirmation.

.EXAMPLE
    PS> .\<ScriptName>.ps1 -Name 'Target' -Force

    Performs the operation without prompting.

.NOTES
    Author: <Author>
    Version: <Version>
#>

[CmdletBinding(SupportsShouldProcess, ConfirmImpact = 'Medium')]
param(
    [Parameter(Mandatory, ValueFromPipeline, ValueFromPipelineByPropertyName)]
    [ValidateNotNullOrEmpty()]
    [string]$Name,

    [Parameter()]
    [switch]$Force
)

begin {
    Write-Verbose "[$($MyInvocation.MyCommand)] Starting — Version <Version>"
    Write-Debug  "[$($MyInvocation.MyCommand)] Parameters: Name=$Name, Force=$Force"

    if ($Force -and -not $PSBoundParameters.ContainsKey('Confirm')) {
        $ConfirmPreference = 'None'
    }
}

process {
    Write-Verbose "[$($MyInvocation.MyCommand)] Processing: $Name"

    if ($PSCmdlet.ShouldProcess($Name, '<ScriptName>')) {
        try {
            Write-Debug "[$($MyInvocation.MyCommand)] Executing operation on: $Name"

            # --- script logic here ---
            $result = [PSCustomObject]@{
                Name    = $Name
                Success = $true
            }

            Write-Output $result
        }
        catch {
            Write-Error "[$($MyInvocation.MyCommand)] Failed to process '$Name': $_"
        }
        finally {
            Write-Verbose "[$($MyInvocation.MyCommand)] Completed processing: $Name"
        }
    }
}

end {
    Write-Verbose "[$($MyInvocation.MyCommand)] Finished"
}
```

---

## PipelineScript

File: `Scripts/<ScriptName>/<ScriptName>.ps1`

Defines an internal function with `ValueFromPipeline` and `begin/process/end` blocks, then calls it at the script level. Use when the script is designed to sit in the middle of a pipeline.

```powershell
<#PSScriptInfo

.VERSION <Version>

.GUID <GUID>

.AUTHOR <Author>

.COMPANYNAME <CompanyName>

.COPYRIGHT (c) 2026 <Author>. All rights reserved.

.TAGS <Tags>

.LICENSEURI <LicenseUri>

.PROJECTURI <ProjectUri>

.ICONURI

.EXTERNALMODULEDEPENDENCIES

.REQUIREDSCRIPTS

.EXTERNALSCRIPTDEPENDENCIES

.RELEASENOTES
## <Version>
- Initial release

#>

#Requires -Version 5.1

<#
.SYNOPSIS
    One-line summary of what the script does.

.DESCRIPTION
    <Description>

.PARAMETER InputObject
    One or more objects to process through the pipeline.

.PARAMETER Property
    The property name to extract from each input object.

.EXAMPLE
    PS> Get-Process | .\<ScriptName>.ps1 -Property Name

    Processes each Process object through the pipeline and returns the Name property.

.NOTES
    Author: <Author>
    Version: <Version>
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory, ValueFromPipeline)]
    [object]$InputObject,

    [Parameter()]
    [string]$Property = 'Name'
)

function Invoke-<ScriptName>Item {
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [object]$InputObject,

        [Parameter(Mandatory)]
        [string]$Property
    )

    begin {
        Write-Verbose "[$($MyInvocation.MyCommand)] Starting"
    }

    process {
        Write-Verbose "[$($MyInvocation.MyCommand)] Processing: $InputObject"

        $value = if ($InputObject.PSObject.Properties[$Property]) {
            $InputObject.$Property
        }
        else {
            $null
        }

        [PSCustomObject]@{
            InputObject = $InputObject
            Property    = $Property
            Value       = $value
        }
    }

    end {
        Write-Verbose "[$($MyInvocation.MyCommand)] Finished"
    }
}

$input | Invoke-<ScriptName>Item -Property $Property -Verbose:$VerbosePreference
```

> **Note:** Replace `$input` with the actual pipeline variable. In a script the automatic `$input` variable holds all piped objects when `ValueFromPipeline` is used at the script level.

---

## MultiHelperScript

File: `Scripts/<ScriptName>/<ScriptName>.ps1`

Multiple internal private helper functions plus one public entry-point function, all defined within the script. Use when the logic is complex enough to warrant decomposition but a full module is unnecessary.

```powershell
<#PSScriptInfo

.VERSION <Version>

.GUID <GUID>

.AUTHOR <Author>

.COMPANYNAME <CompanyName>

.COPYRIGHT (c) 2026 <Author>. All rights reserved.

.TAGS <Tags>

.LICENSEURI <LicenseUri>

.PROJECTURI <ProjectUri>

.ICONURI

.EXTERNALMODULEDEPENDENCIES

.REQUIREDSCRIPTS

.EXTERNALSCRIPTDEPENDENCIES

.RELEASENOTES
## <Version>
- Initial release

#>

#Requires -Version 5.1

<#
.SYNOPSIS
    One-line summary of what the script does.

.DESCRIPTION
    <Description>

.PARAMETER Name
    The name to process.

.PARAMETER Detailed
    Returns additional detail in the output object.

.EXAMPLE
    PS> .\<ScriptName>.ps1 -Name 'Example'

    Runs the main operation against 'Example'.

.EXAMPLE
    PS> .\<ScriptName>.ps1 -Name 'Example' -Detailed

    Runs the main operation and returns detailed output.

.NOTES
    Author: <Author>
    Version: <Version>
#>

#region Private Helpers

function Get-<ScriptName>Info {
    [CmdletBinding()]
    [OutputType([hashtable])]
    param(
        [Parameter(Mandatory)]
        [string]$Name
    )

    Write-Verbose "[$($MyInvocation.MyCommand)] Gathering info for: $Name"

    @{
        Name      = $Name
        Length    = $Name.Length
        Uppercase = $Name.ToUpper()
    }
}

function Format-<ScriptName>Output {
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory)]
        [hashtable]$Info,

        [Parameter()]
        [switch]$Detailed
    )

    Write-Verbose "[$($MyInvocation.MyCommand)] Formatting output"

    $output = [PSCustomObject]@{
        Name    = $Info.Name
        Success = $true
    }

    if ($Detailed) {
        $output | Add-Member -NotePropertyName Length    -NotePropertyValue $Info.Length
        $output | Add-Member -NotePropertyName Uppercase -NotePropertyValue $Info.Uppercase
    }

    $output
}

#endregion Private Helpers

#region Main Entry Point

function Invoke-<ScriptName> {
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory, ValueFromPipeline, ValueFromPipelineByPropertyName)]
        [ValidateNotNullOrEmpty()]
        [string]$Name,

        [Parameter()]
        [switch]$Detailed
    )

    begin {
        Write-Verbose "[$($MyInvocation.MyCommand)] Starting — Version <Version>"
    }

    process {
        Write-Verbose "[$($MyInvocation.MyCommand)] Processing: $Name"

        $info = Get-<ScriptName>Info -Name $Name
        Format-<ScriptName>Output -Info $info -Detailed:$Detailed
    }

    end {
        Write-Verbose "[$($MyInvocation.MyCommand)] Finished"
    }
}

#endregion Main Entry Point

# --- Script Entry Point ---
[CmdletBinding()]
param(
    [Parameter(Mandatory, ValueFromPipeline)]
    [ValidateNotNullOrEmpty()]
    [string]$Name,

    [Parameter()]
    [switch]$Detailed
)

Invoke-<ScriptName> -Name $Name -Detailed:$Detailed -Verbose:$VerbosePreference
```

---

## Optional Files

### README.md

File: `Scripts/<ScriptName>/README.md`

```markdown
# <ScriptName>

<Description>

## Requirements

- PowerShell 5.1+ (Windows PowerShell or PowerShell 7+)

## Installation

Install from the PowerShell Gallery:

```powershell
Install-Script -Name <ScriptName>
```

Or clone and dot-source locally:

```powershell
. .\Scripts\<ScriptName>\<ScriptName>.ps1
```

## Usage

```powershell
# Basic usage
.\<ScriptName>.ps1 -Name 'Example'
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `Name` | `string` | Yes | The name to process. |

## Links

- [PowerShell Gallery](https://www.powershellgallery.com/packages/<ScriptName>)
- [Project Repository](<ProjectUri>)
- [License](<LicenseUri>)
```

---

### CHANGELOG.md

File: `Scripts/<ScriptName>/CHANGELOG.md`

```markdown
# Changelog

All notable changes to `<ScriptName>` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [<Version>] - 2026-05-06

### Added

- Initial release
```

---

### .gitignore

File: `Scripts/<ScriptName>/.gitignore`

```
# Build outputs
Artifacts/
Release/
*.zip

# Test results
TestResults/
*.xml
.pester.cache

# Editor
.history/
.vs/
*.user

# OS
Thumbs.db
.DS_Store
```
