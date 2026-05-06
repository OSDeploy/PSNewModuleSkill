# Style Templates

Exact file content templates for each module style. Replace `<ModuleName>` with the actual module name and `<GUID>` with a freshly generated GUID.

---

## Shared: Manifest (.psd1) — PS7 / PS7 Cross-Platform

Used by all styles **except** `SimpleScriptModule` when targeting PS7 or PS7 Cross-Platform.

```powershell
# <ModuleName>.psd1

@{
    ModuleVersion        = '1.0.0'
    GUID                 = '<GUID>'
    Author               = '<Author>'
    CompanyName          = '<CompanyName>'
    Copyright            = '(c) 2026 <Author>. All rights reserved.'
    Description          = '<One-line description>'

    PowerShellVersion    = '7.2'
    CompatiblePSEditions = @('Core')

    RootModule           = '<ModuleName>.psm1'

    FunctionsToExport    = @(
        'Get-<ModuleName>'
    )

    CmdletsToExport      = @()
    VariablesToExport    = @()
    AliasesToExport      = @()

    PrivateData          = @{
        PSData = @{
            Tags         = @('Demo', 'Sample')
            LicenseUri   = '<LicenseUri>'
            ProjectUri   = '<ProjectUri>'
            ReleaseNotes = '## 1.0.0
- Initial release'
        }
    }
}
```

## Shared: Manifest (.psd1) — PS5.1 Compatible

Use when the module must run on **Windows PowerShell 5.1** (and also PS7).

```powershell
# <ModuleName>.psd1

@{
    ModuleVersion        = '1.0.0'
    GUID                 = '<GUID>'
    Author               = '<Author>'
    CompanyName          = '<CompanyName>'
    Copyright            = '(c) 2026 <Author>. All rights reserved.'
    Description          = '<One-line description>'

    # Minimum version: 5.1 (Windows PowerShell minimum)
    PowerShellVersion    = '5.1'

    # Both editions: Desktop (5.1) and Core (7+)
    CompatiblePSEditions = @('Desktop', 'Core')

    RootModule           = '<ModuleName>.psm1'

    FunctionsToExport    = @(
        'Get-<ModuleName>'
    )

    CmdletsToExport      = @()
    VariablesToExport    = @()
    AliasesToExport      = @()

    PrivateData          = @{
        PSData = @{
            Tags         = @('Demo', 'Sample', 'PS51', 'Compatible', 'WindowsPowerShell')
            LicenseUri   = '<LicenseUri>'
            ProjectUri   = '<ProjectUri>'
            ReleaseNotes = '## 1.0.0
- Initial release'
        }
    }
}
```

---

## Shared: Public Starter Function

Used by `BarrelPatternModule`, `ClassBasedModule`, and `PesterTestedModule` styles.  
File: `Public/Get-<ModuleName>.ps1`

```powershell
function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .DESCRIPTION
        Get-<ModuleName> returns a PSCustomObject describing the design and
        characteristics of this module.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>

        Returns a PSCustomObject with module information.

    .LINK
        <ProjectUri>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    [PSCustomObject]@{
        Name        = '<ModuleName>'
        Version     = (Get-Module -Name '<ModuleName>').Version.ToString()
        Description = '<One-line description>'
        PSVersion   = $PSVersionTable.PSVersion.ToString()
        LoadedAt    = (Get-Date).ToString('u')
    }
}
```

---

## BarrelPatternModule — psm1

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Barrel Loader Pattern (Private + Public folders)

# 1. Load Private functions (available within the module, not exported)
$privateFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Private') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $privateFiles) {
    Write-Verbose "Loading private: $($file.Name)"
    . $file.FullName
}

# 2. Load Public functions (exported to callers)
$publicFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Public') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $publicFiles) {
    Write-Verbose "Loading public: $($file.Name)"
    . $file.FullName
}

Export-ModuleMember -Function ($publicFiles | Select-Object -ExpandProperty BaseName)
```

---

## ClassBasedModule — psm1

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Class-Based Module
# Load order: Classes -> Private -> Public

# 1. Load classes FIRST (functions may depend on these types)
$classFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Classes') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $classFiles) {
    Write-Verbose "Loading class: $($file.Name)"
    . $file.FullName
}

# 2. Load Private functions
$privateFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Private') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $privateFiles) {
    Write-Verbose "Loading private: $($file.Name)"
    . $file.FullName
}

# 3. Load Public functions
$publicFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Public') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $publicFiles) {
    Write-Verbose "Loading public: $($file.Name)"
    . $file.FullName
}

Export-ModuleMember -Function ($publicFiles | Select-Object -ExpandProperty BaseName)
```

## ClassBasedModule — Starter Enum

File: `Classes/<ModuleName>Style.ps1`

```powershell
enum <ModuleName>Style {
    Simple
    Barrel
    ClassBased
    PesterTested
}
```

---

## PesterTestedModule — psm1

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Module with Pester v5 Tests

$privateFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Private') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $privateFiles) { . $file.FullName }

$publicFiles = Get-ChildItem -Path (Join-Path $PSScriptRoot 'Public') -Filter '*.ps1' -ErrorAction SilentlyContinue
foreach ($file in $publicFiles) { . $file.FullName }

Export-ModuleMember -Function ($publicFiles | Select-Object -ExpandProperty BaseName)
```

## PesterTestedModule — Module Tests

File: `tests/<ModuleName>.Module.Tests.ps1`

```powershell
#Requires -Modules @{ ModuleName = 'Pester'; ModuleVersion = '5.0.0' }
# <ModuleName>.Module.Tests.ps1 - Module-level smoke tests

BeforeAll {
    $modulePath = Join-Path $PSScriptRoot '..' '<ModuleName>.psd1'
    Import-Module $modulePath -Force
}

AfterAll {
    Remove-Module -Name '<ModuleName>' -ErrorAction SilentlyContinue
}

Describe '<ModuleName> Module' {

    It 'imports without error' {
        { Import-Module (Join-Path $PSScriptRoot '..' '<ModuleName>.psd1') -Force } | Should -Not -Throw
    }

    It 'exports at least one function' {
        $exported = (Get-Module -Name '<ModuleName>').ExportedFunctions.Keys
        $exported.Count | Should -BeGreaterThan 0
    }
}
```

## PesterTestedModule — Function Tests

File: `tests/Public/Get-<ModuleName>.Tests.ps1`

```powershell
#Requires -Modules @{ ModuleName = 'Pester'; ModuleVersion = '5.0.0' }
# Get-<ModuleName>.Tests.ps1

BeforeAll {
    $modulePath = Join-Path $PSScriptRoot '..' '..' '<ModuleName>.psd1'
    Import-Module $modulePath -Force
}

AfterAll {
    Remove-Module -Name '<ModuleName>' -ErrorAction SilentlyContinue
}

Describe 'Get-<ModuleName>' {

    Context 'Return type and structure' {

        It 'returns a PSCustomObject' {
            $result = Get-<ModuleName>
            $result | Should -BeOfType [PSCustomObject]
        }

        It 'has a Name property equal to <ModuleName>' {
            $result = Get-<ModuleName>
            $result.Name | Should -Be '<ModuleName>'
        }

        It 'has a non-null Version property' {
            $result = Get-<ModuleName>
            $result.Version | Should -Not -BeNullOrEmpty
        }
    }

    Context 'CmdletBinding' {

        It 'supports -Verbose without error' {
            { Get-<ModuleName> -Verbose 4>&1 } | Should -Not -Throw
        }
    }
}
```

---

## SimpleScriptModule — psm1

No `#Requires` directives. No manifest. All functions auto-exported.

```powershell
# <ModuleName>.psm1
#
# Style: Simple Script Module (.psm1 only)
# Import: Import-Module .\<ModuleName>\<ModuleName>.psm1

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .DESCRIPTION
        Get-<ModuleName> returns a PSCustomObject describing this module.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    [PSCustomObject]@{
        Name        = '<ModuleName>'
        Style       = 'SimpleScriptModule'
        Description = '<One-line description>'
    }
}
```

---

## PS51Module — psm1

No `#Requires -PSEdition` or `#Requires -Version 7`. No PS7-only syntax.

```powershell
# <ModuleName>.psm1
#
# Style: PowerShell 5.1 / Windows PowerShell Compatible Module
#
# Targets Windows PowerShell 5.1 (Desktop) and PowerShell 7+ (Core).
# Avoids PS7-only syntax: ternary ?:, null-coalescing ??, ??=, &&, ForEach-Object -Parallel, Clean block.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .DESCRIPTION
        Get-<ModuleName> returns a PSCustomObject describing this module.
        Compatible with Windows PowerShell 5.1 and PowerShell 7+.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    # PS5.1-safe: use if/else instead of ternary operator
    $edition = if ($PSVersionTable.PSEdition) { $PSVersionTable.PSEdition } else { 'Desktop' }

    [PSCustomObject]@{
        Name        = '<ModuleName>'
        Style       = 'PS51Module'
        Description = '<One-line description>'
        PSVersion   = $PSVersionTable.PSVersion.ToString()
        PSEdition   = $edition
        LoadedAt    = (Get-Date).ToString('u')
    }
}
```

---

## PwshCrossPlatformModule — psm1

Requires Core + 7.2. Uses `$IsWindows`/`$IsLinux`/`$IsMacOS` guards.

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Cross-Platform Module (Windows / Linux / macOS)
#
# Uses $IsWindows / $IsLinux / $IsMacOS automatic variables (PS 6+) and
# Join-Path for platform-safe path construction.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .DESCRIPTION
        Get-<ModuleName> returns a PSCustomObject describing this cross-platform module.
        Detects the current OS via $IsWindows, $IsLinux, $IsMacOS.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    # Platform detection — $IsWindows/$IsLinux/$IsMacOS only exist in PS 6+ Core
    $platform = if ($IsWindows) { 'Windows' }
                elseif ($IsLinux) { 'Linux' }
                elseif ($IsMacOS) { 'macOS' }
                else { 'Unknown' }

    # Platform-safe home/config directory resolution
    $homeDir   = if ($IsWindows) { $env:USERPROFILE } else { $env:HOME }
    $configDir = if ($IsWindows) {
        Join-Path $env:APPDATA '<ModuleName>'
    } else {
        Join-Path $env:HOME '.config' '<ModuleName>'
    }

    [PSCustomObject]@{
        Name        = '<ModuleName>'
        Style       = 'PwshCrossPlatformModule'
        Description = '<One-line description>'
        Platform    = $platform
        HomeDir     = $homeDir
        ConfigDir   = $configDir
        PSVersion   = $PSVersionTable.PSVersion.ToString()
        LoadedAt    = (Get-Date).ToString('u')
    }
}
```

---

## ManifestModule — psm1

Inline functions with a manifest. Applies compatibility settings from Step 1. No subfolder organisation.

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Manifest Module
# Inline functions — no barrel loader, no subfolders.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .DESCRIPTION
        Get-<ModuleName> returns a PSCustomObject describing this module.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>

    .LINK
        <ProjectUri>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    [PSCustomObject]@{
        Name        = '<ModuleName>'
        Style       = 'ManifestModule'
        Description = '<One-line description>'
        PSVersion   = $PSVersionTable.PSVersion.ToString()
        LoadedAt    = (Get-Date).ToString('u')
    }
}
```

> **PS5.1 note:** For PS5.1 compatibility, remove `#Requires -PSEdition Core` and `#Requires -Version 7.2` from the top of the file.

---

## PipelineModule — psm1

Requires Core + 7.2. Demonstrates `begin`/`process`/`end`, `ValueFromPipeline`, and PassThru.

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Pipeline-Friendly Module
#
# Demonstrates: ValueFromPipeline, ValueFromPipelineByPropertyName,
# begin/process/end blocks, PassThru pattern, OutputType declarations.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    [PSCustomObject]@{
        Name      = '<ModuleName>'
        Style     = 'PipelineModule'
        PSVersion = $PSVersionTable.PSVersion.ToString()
        LoadedAt  = (Get-Date).ToString('u')
    }
}

function Invoke-<ModuleName>Item {
    <#
    .SYNOPSIS
        Processes items from the pipeline.

    .DESCRIPTION
        Demonstrates begin/process/end blocks and ValueFromPipeline.

    .PARAMETER InputObject
        The object(s) to process. Accepts pipeline input.

    .PARAMETER PassThru
        If specified, forwards the input object downstream after processing.

    .OUTPUTS
        PSCustomObject (or the original InputObject when -PassThru is used)

    .EXAMPLE
        'alpha','beta','gamma' | Invoke-<ModuleName>Item

    .EXAMPLE
        'alpha','beta' | Invoke-<ModuleName>Item -PassThru
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [object] $InputObject,

        [switch] $PassThru
    )

    begin {
        Write-Verbose 'Invoke-<ModuleName>Item: begin'
        $results = [System.Collections.Generic.List[PSCustomObject]]::new()
    }

    process {
        Write-Verbose "Processing: $InputObject"
        $result = [PSCustomObject]@{
            Input     = $InputObject
            Processed = $true
            ProcessedAt = (Get-Date).ToString('u')
        }
        $results.Add($result)

        if ($PassThru) { Write-Output $InputObject }
        else           { Write-Output $result }
    }

    end {
        Write-Verbose "Invoke-<ModuleName>Item: end — processed $($results.Count) item(s)"
    }
}
```

> **FunctionsToExport for PipelineModule:** This style exports two functions. In the `.psd1` manifest set:
> ```powershell
> FunctionsToExport = @(
>     'Get-<ModuleName>',
>     'Invoke-<ModuleName>Item'
> )
> ```

---

## PwshModule — psm1

Requires Core + 7.2. Actively uses modern PS7 language features.

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Modern PowerShell 7.x Module (Core Edition Only)
#
# Demonstrates: ternary ?:, null-coalescing ??, null-conditional ??=,
# pipeline chain operators &&, ForEach-Object -Parallel, Clean block.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    # Ternary operator (PS7+)
    $edition = $PSVersionTable.PSEdition ?? 'Unknown'

    [PSCustomObject]@{
        Name      = '<ModuleName>'
        Style     = 'PwshModule'
        PSVersion = $PSVersionTable.PSVersion.ToString()
        PSEdition = $edition
        LoadedAt  = (Get-Date).ToString('u')
    }
}

function Invoke-<ModuleName>Parallel {
    <#
    .SYNOPSIS
        Processes a list of items in parallel using ForEach-Object -Parallel.

    .PARAMETER Items
        The items to process.

    .PARAMETER ThrottleLimit
        Maximum number of parallel threads. Default: 5.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Invoke-<ModuleName>Parallel -Items 1..10
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory)]
        [object[]] $Items,

        [ValidateRange(1, 20)]
        [int] $ThrottleLimit = 5
    )

    $Items | ForEach-Object -Parallel {
        [PSCustomObject]@{
            Item        = $_
            ThreadId    = [System.Threading.Thread]::CurrentThread.ManagedThreadId
            ProcessedAt = (Get-Date).ToString('u')
        }
    } -ThrottleLimit $ThrottleLimit
}
```

---

## ErrorHandlingModule — psm1

Requires Core + 7.2. Demonstrates terminating vs non-terminating errors.

```powershell
#Requires -PSEdition Core
#Requires -Version 7.2
# <ModuleName>.psm1
#
# Style: Error Handling Module
#
# Demonstrates: terminating vs non-terminating errors, Try/Catch/Finally,
# Write-Error, Throw, $PSCmdlet.ThrowTerminatingError(), -ErrorAction, ShouldProcess.

function Get-<ModuleName> {
    <#
    .SYNOPSIS
        Returns descriptive information about <ModuleName>.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Get-<ModuleName>
    #>
    [CmdletBinding()]
    [OutputType([PSCustomObject])]
    param()

    [PSCustomObject]@{
        Name      = '<ModuleName>'
        Style     = 'ErrorHandlingModule'
        PSVersion = $PSVersionTable.PSVersion.ToString()
        LoadedAt  = (Get-Date).ToString('u')
    }
}

function Invoke-<ModuleName>SafeOperation {
    <#
    .SYNOPSIS
        Demonstrates Try / Catch / Finally error handling.

    .PARAMETER Path
        A file path to attempt to read.

    .OUTPUTS
        PSCustomObject

    .EXAMPLE
        Invoke-<ModuleName>SafeOperation -Path 'C:\file.txt'
    #>
    [CmdletBinding(SupportsShouldProcess)]
    [OutputType([PSCustomObject])]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string] $Path
    )

    try {
        if ($PSCmdlet.ShouldProcess($Path, 'Read file')) {
            $content = Get-Content -Path $Path -ErrorAction Stop
            [PSCustomObject]@{
                Path    = $Path
                Success = $true
                Lines   = $content.Count
            }
        }
    }
    catch [System.IO.FileNotFoundException] {
        Write-Error "File not found: $Path"
    }
    catch {
        $PSCmdlet.ThrowTerminatingError($_)
    }
    finally {
        Write-Verbose "Invoke-<ModuleName>SafeOperation: complete for $Path"
    }
}
```

> **FunctionsToExport for ErrorHandlingModule:** This style exports two functions. In the `.psd1` manifest set:
> ```powershell
> FunctionsToExport = @(
>     'Get-<ModuleName>',
>     'Invoke-<ModuleName>SafeOperation'
> )
> ```

---

## README.md Template

```markdown
# <ModuleName>

> Style: **<StyleName>**

<One-line description>

## Import

```powershell
Import-Module .\<ModuleName>.psd1 -Force
```

## Functions

| Function | Description |
|----------|-------------|
| `Get-<ModuleName>` | Returns module information |

## Style Notes

<Brief note about what makes this style distinctive — copy from the style table in SKILL.md>

<!-- ClassBasedModule only: add the following note -->
<!-- > **Type completion:** Callers who need class type completion in their own scripts must use `using module .\<ModuleName>\<ModuleName>.psd1` instead of `Import-Module`. -->
```

---

## CHANGELOG.md Template

File: `<ModuleName>/CHANGELOG.md`  
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) + [Semantic Versioning](https://semver.org/)

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - <yyyy-MM-dd>

### Added
- Initial release of `<ModuleName>`
- `Get-<ModuleName>` — returns module information
```

---

## .gitignore Template

File: `<ModuleName>/.gitignore`

```gitignore
# PowerShell module build outputs
Artifacts/
Release/
*.zip

# Test results
TestResults/
.pester.cache

# VS Code local history
.history/

# PowerShell project user files
*.psproj.user
*.psprojs

# PSScriptAnalyzer cache
.PSScriptAnalyzerSettings.psd1.cache

# Temporary files
*.tmp
*.bak
```

---

## build.ps1 Template

File: `<ModuleName>/build.ps1`

Requires [InvokeBuild](https://github.com/nightroman/Invoke-Build). Install with:
`Install-Module -Name InvokeBuild -Scope CurrentUser`

```powershell
#Requires -Modules @{ ModuleName = 'InvokeBuild'; ModuleVersion = '5.0.0' }
# build.ps1 — Invoke-Build task runner for <ModuleName>

$ModuleName   = '<ModuleName>'
$ModuleRoot   = $PSScriptRoot
$ManifestPath = Join-Path $ModuleRoot "$ModuleName.psd1"
$ArtifactsDir = Join-Path $ModuleRoot 'Artifacts'

# Synopsis: Remove build artifacts
task Clean {
    if (Test-Path $ArtifactsDir) {
        Remove-Item -Path $ArtifactsDir -Recurse -Force
        Write-Build Green "Cleaned: $ArtifactsDir"
    }
}

# Synopsis: Run PSScriptAnalyzer lint checks
task Lint {
    if (-not (Get-Module -Name PSScriptAnalyzer -ListAvailable)) {
        Write-Warning 'PSScriptAnalyzer is not installed. Run: Install-Module -Name PSScriptAnalyzer -Scope CurrentUser'
        return
    }
    $results = Invoke-ScriptAnalyzer -Path $ModuleRoot -Recurse -Settings PSGallery
    if ($results) {
        $results | Format-Table -AutoSize
        throw "PSScriptAnalyzer found $($results.Count) issue(s)."
    }
    Write-Build Green 'Lint: no issues found.'
}

# Synopsis: Run Pester tests
task Test {
    $testsPath = Join-Path $ModuleRoot 'tests'
    if (-not (Test-Path $testsPath)) {
        Write-Warning 'No tests/ folder found — skipping Pester.'
        return
    }
    if (-not (Get-Module -Name Pester -ListAvailable | Where-Object { $_.Version -ge '5.0.0' })) {
        Write-Warning 'Pester 5+ is not installed. Run: Install-Module -Name Pester -Scope CurrentUser -Force'
        return
    }
    $config = New-PesterConfiguration
    $config.Run.Path = $testsPath
    $config.Output.Verbosity = 'Detailed'
    $config.TestResult.Enabled = $true
    $config.TestResult.OutputPath = Join-Path $ModuleRoot 'TestResults' 'Pester.xml'
    Invoke-Pester -Configuration $config
}

# Synopsis: Full build — clean, lint, then test
task Build Clean, Lint, Test

# Default task
task . Build
```

---

## .vscode/settings.json Template

File: `<ModuleName>/.vscode/settings.json`

```json
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "ms-vscode.powershell",

    "files.associations": {
        "*.psm1": "powershell",
        "*.psd1": "powershell",
        "*.ps1": "powershell"
    },

    "powershell.codeFormatting.preset": "OTBS",
    "powershell.codeFormatting.addWhitespaceAroundPipe": true,
    "powershell.codeFormatting.autoCorrectAliases": true,
    "powershell.codeFormatting.trimWhitespaceAroundPipe": true,
    "powershell.codeFormatting.useConstantStrings": true,
    "powershell.codeFormatting.useCorrectCasing": true,
    "powershell.codeFormatting.whitespaceBetweenParameters": true,

    "powershell.scriptAnalysis.enable": true,
    "powershell.scriptAnalysis.settingsPath": "./.vscode/PSScriptAnalyzerSettings.psd1",

    "[powershell]": {
        "editor.tabSize": 4,
        "editor.insertSpaces": true,
        "editor.rulers": [120]
    }
}
```
