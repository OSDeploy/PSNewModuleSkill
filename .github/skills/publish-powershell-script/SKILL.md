---
name: publish-powershell-script
description: 'Scaffold a new PowerShell script with PSScriptInfo metadata and publish it to the PowerShell Gallery. Use when: publishing a script to PSGallery, creating a publishable script, adding PSScriptInfo, Publish-Script, New-ScriptFileInfo, script gallery metadata, PSGallery script, script file info.'
argument-hint: 'ScriptName'
---

# Publish PowerShell Script

Scaffolds a complete, PSGallery-ready `.ps1` script under `Scripts/`, validates it, and walks through publishing it to the PowerShell Gallery.

## When to Use

- Creating a new standalone PowerShell script intended for PSGallery
- Adding PSScriptInfo metadata to a script for Gallery submission
- Publishing an existing script to the PowerShell Gallery

---

## Step 1 — Gather Requirements

Use `vscode_askQuestions` to collect the core identity information. Skip any question whose answer was already provided in the user's request.

### Call 1 — Core identity (up to 3 questions)

```json
[
  {
    "header": "script_name",
    "question": "What is the script name?",
    "message": "PascalCase `Verb-Noun` format — e.g. `Get-ADUserReport`, `Invoke-OSDeploy`. Must be unique on PSGallery. No `.ps1` extension here."
  },
  {
    "header": "description",
    "question": "One-sentence description of what the script does.",
    "message": "Required for PSGallery. Appears in the Gallery listing. Example: \"Generates an HTML report of all Active Directory users.\""
  },
  {
    "header": "compatibility",
    "question": "Which PowerShell edition(s) must this script support?",
    "options": [
      { "label": "PS5.1 (Windows PowerShell + PS7)", "description": "Runs on Desktop 5.1 and Core 7+. Avoids PS7-only syntax." },
      { "label": "PS7 Core-only", "description": "Requires PowerShell 7.2+. Use modern syntax freely.", "recommended": true },
      { "label": "PS7 Cross-Platform (Windows + Linux + macOS)", "description": "Requires PS7.2+. Uses $IsWindows/$IsLinux/$IsMacOS guards and Join-Path for all paths." }
    ],
    "allowFreeformInput": false
  }
]
```

**Compatibility reference** (apply to every template generated):

| Answer | `#Requires -Version` | `#Requires -PSEdition` |
|--------|----------------------|------------------------|
| PS5.1 | `#Requires -Version 5.1` | _(omit)_ |
| PS7 Core-only | `#Requires -Version 7.2` | `#Requires -PSEdition Core` |
| PS7 Cross-Platform | `#Requires -Version 7.2` | `#Requires -PSEdition Core` |

**Syntax restrictions by compatibility choice:**
- **PS5.1**: avoid ternary `?:`, null-coalescing `??`, `??=`, `&&`, `ForEach-Object -Parallel`, `Clean` block
- **PS7 Core-only**: use any PS7 language features freely
- **PS7 Cross-Platform**: same as PS7 plus guard OS paths with `$IsWindows`/`$IsLinux`/`$IsMacOS`; use `Join-Path` for every path

### Call 2 — Gallery metadata (3–6 questions)

```json
[
  {
    "header": "author",
    "question": "Author name (e.g. Jane Smith)"
  },
  {
    "header": "company_name",
    "question": "Company or organisation name (e.g. Contoso Ltd)"
  },
  {
    "header": "version",
    "question": "Initial version number",
    "message": "Semantic versioning — e.g. `1.0.0`. Defaults to `1.0.0` if left blank."
  },
  {
    "header": "tags",
    "question": "PSGallery tags (comma-separated, e.g. OSD, Deployment, Windows)"
  },
  {
    "header": "license_uri",
    "question": "LicenseUri (e.g. https://opensource.org/licenses/MIT)"
  },
  {
    "header": "project_uri",
    "question": "ProjectUri (e.g. https://github.com/org/repo)"
  }
]
```

If `version` is left blank, default to `1.0.0`.

### Call 3 — API key readiness (1 question)

```json
[
  {
    "header": "api_key",
    "question": "Do you have a PSGallery NuGet API key ready to publish?",
    "options": [
      { "label": "Yes — I have my API key, publish after validation" },
      { "label": "No — scaffold and validate only, I'll publish later" },
      { "label": "I'll add it later — show me the commands to run" }
    ],
    "allowFreeformInput": false
  }
]
```

---

## Step 2 — Choose Script Style

After Step 1, present all four styles via `vscode_askQuestions`. No filtering is needed — all styles support all compatibility choices. Apply the compatibility syntax rules from Step 1 to whichever style is chosen.

### Call 4 — Style selection

```json
[
  {
    "header": "style",
    "question": "Which script style would you like to scaffold?",
    "allowFreeformInput": false,
    "options": [
      { "label": "BasicScript", "description": "Recommended. [CmdletBinding()] at script level, simple param block, direct logic.", "recommended": true },
      { "label": "AdvancedScript", "description": "Full ShouldProcess, try/catch/finally, verbose and debug output throughout." },
      { "label": "PipelineScript", "description": "Internal function with ValueFromPipeline, begin/process/end blocks." },
      { "label": "MultiHelperScript", "description": "Multiple internal helper functions plus one main entry-point function." }
    ]
  }
]
```

---

## Step 3 — Create Folder Structure

Create the script's folder before creating any files:

```
Scripts/<ScriptName>/
```

All four styles use this single folder. No subfolders are needed for standalone scripts.

---

## Step 3.5 — Pre-creation Confirmation

Before creating any files, show a plain-text file tree of **everything** that will be created (core `.ps1` plus any optional files the user may add in Step 4.5). Then ask:

### Call 5 — Confirm creation

```json
[
  {
    "header": "confirm_create",
    "question": "Proceed with creating the files shown above?",
    "options": [
      { "label": "Yes — create all files", "recommended": true },
      { "label": "No — go back and choose a different style" }
    ],
    "allowFreeformInput": false
  }
]
```

If the user chooses "No", loop back to Step 2.

---

## Step 4 — Create Script File

See [style-templates.md](./references/style-templates.md) for the exact file content for every style.

### Critical file ordering (PSGallery enforces this)

The content of the `.ps1` file **must** follow this exact order:

1. `<#PSScriptInfo ... #>` block — **MUST be the very first content in the file**, before everything else
2. Blank line
3. `#Requires` directives (version and edition, from the compatibility table in Step 1)
4. Blank line
5. Comment-based help block (`<# .SYNOPSIS / .DESCRIPTION / .PARAMETER / .EXAMPLE / .NOTES #>`) — `.DESCRIPTION` is **required** for PSGallery
6. `[CmdletBinding()]` + `param(...)` block (or internal function definition for `PipelineScript` / `MultiHelperScript`)
7. Script body

### PSScriptInfo fields

Generate a fresh GUID with `[System.Guid]::NewGuid().ToString()` and substitute `<GUID>`.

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

Leave `.ICONURI`, `.EXTERNALMODULEDEPENDENCIES`, `.REQUIREDSCRIPTS`, and `.EXTERNALSCRIPTDEPENDENCIES` empty (blank after the field name) unless the user supplied values.

Apply the compatibility settings from Step 1:
- Substitute the correct `#Requires` directives below the PSScriptInfo block
- For PS5.1: omit `#Requires -PSEdition Core`; write PS5.1-safe syntax only
- For PS7 Cross-Platform: guard OS paths with `$IsWindows`/`$IsLinux`/`$IsMacOS`; use `Join-Path` for every path

---

## Step 4.5 — Optional Scaffold Files

After the core `.ps1` is created, offer additional files via `vscode_askQuestions`.

### Call 6 — Optional files

```json
[
  {
    "header": "optional_files",
    "question": "Which optional scaffold files would you like to add?",
    "multiSelect": true,
    "options": [
      { "label": "README.md", "description": "Script overview, usage examples, parameter table, and PSGallery install command." },
      { "label": "CHANGELOG.md", "description": "Keep-a-Changelog format with an initial version entry." },
      { "label": ".gitignore", "description": "PowerShell-specific: excludes TestResults/, Artifacts/, .pester.cache, and build outputs." }
    ]
  }
]
```

See [style-templates.md](./references/style-templates.md) for the exact content of each optional file.

---

## Step 5 — Validate

Run these checks after creating all files. Fix any `Error` or `Warning` severity findings before continuing to Step 6.

```powershell
# 1. Validate PSScriptInfo metadata — must pass before publishing
Test-ScriptFileInfo -Path .\Scripts\<ScriptName>\<ScriptName>.ps1

# 2. Lint with PSScriptAnalyzer (PSGallery ruleset)
Invoke-ScriptAnalyzer -Path .\Scripts\<ScriptName>\<ScriptName>.ps1 -Settings PSGallery
```

**Common validation failures and fixes:**

| Error | Fix |
|-------|-----|
| `PSScriptInfo is not the first block` | Move `<#PSScriptInfo ... #>` to line 1 of the file |
| `Missing .DESCRIPTION` | Add a non-empty `.DESCRIPTION` to the comment-based help block |
| `Missing .PROJECTURI or .LICENSEURI` | Add at least one URI to `PSScriptInfo` |
| `PSScriptAnalyzer: PSUseDeclaredVarsMoreThanAssignments` | Remove or use any unused variables |
| `PSScriptAnalyzer: PSAvoidUsingWriteHost` | Replace `Write-Host` with `Write-Output` or `Write-Verbose` |

---

## Step 6 — Publish

### If api_key = "Yes — I have my API key"

```powershell
# Set your API key as an environment variable — NEVER hardcode it in the script
$env:PSGALLERY_API_KEY = 'your-api-key-here'  # set once per session

# Publish using PowerShellGet
Publish-Script -Path .\Scripts\<ScriptName>\<ScriptName>.ps1 -NuGetApiKey $env:PSGALLERY_API_KEY

# Verify the script is live on the Gallery (may take a few minutes to index)
Find-Script -Name '<ScriptName>'
```

**PSResourceGet alternative** (if `Microsoft.PowerShell.PSResourceGet` is installed):

```powershell
Publish-PSResource -Path .\Scripts\<ScriptName>\<ScriptName>.ps1 -ApiKey $env:PSGALLERY_API_KEY
```

### If api_key = "No" or "I'll add it later"

To get a NuGet API key:

1. Sign in or create an account at [https://www.powershellgallery.com](https://www.powershellgallery.com)
2. Go to **Account Settings → API Keys**
3. Click **Create** and set a key name, expiration, and allowed packages glob (e.g. `<ScriptName>`)
4. Copy the key immediately — it is only shown once

When you are ready to publish:

```powershell
$env:PSGALLERY_API_KEY = 'your-api-key-here'

Publish-Script -Path .\Scripts\<ScriptName>\<ScriptName>.ps1 -NuGetApiKey $env:PSGALLERY_API_KEY

Find-Script -Name '<ScriptName>'
```

**Ensure `PowerShellGet` is up to date:**

```powershell
Install-Module -Name PowerShellGet -Force -AllowClobber
```

---

## Step 7 — Summary

Report back to the user with a **conditional** summary based on the choices made:

### Always include

- Full list of files created with their relative paths
- Validation command:
  ```powershell
  Test-ScriptFileInfo -Path .\Scripts\<ScriptName>\<ScriptName>.ps1
  ```
- Dot-source command to load the script locally:
  ```powershell
  . .\Scripts\<ScriptName>\<ScriptName>.ps1
  ```
- Next steps: add logic to the script body, update `.VERSION` in PSScriptInfo and `CHANGELOG.md` before each new publish

### Include only if api_key = "Yes" and publishing succeeded

> Verify the live Gallery listing:
> ```powershell
> Find-Script -Name '<ScriptName>'
> ```
> Or browse to: `https://www.powershellgallery.com/packages/<ScriptName>`

### Include only if api_key = "No" or "I'll add it later"

> When ready to publish:
> ```powershell
> $env:PSGALLERY_API_KEY = 'your-api-key-here'
> Publish-Script -Path .\Scripts\<ScriptName>\<ScriptName>.ps1 -NuGetApiKey $env:PSGALLERY_API_KEY
> ```
> Get your API key at: [https://www.powershellgallery.com/account/apikeys](https://www.powershellgallery.com/account/apikeys)

---

## Constraints

- `<#PSScriptInfo ... #>` **MUST be the very first content in the file** — before `#Requires`, before comment-based help, before everything. PSGallery rejects scripts where it is not first.
- Comment-based help `.DESCRIPTION` is **required** for PSGallery acceptance — an empty or missing description causes `Test-ScriptFileInfo` to fail
- NuGetApiKey **MUST NOT be hardcoded** anywhere — always use `$env:PSGALLERY_API_KEY` or a secure credential store
- PSGallery requires at least one of `LicenseUri` or `ProjectUri` to be present in PSScriptInfo
- PS5.1: avoid ternary `?:`, null-coalescing `??`, `??=`, `&&`, `ForEach-Object -Parallel`, `Clean` block
- PS7 Cross-Platform: guard OS-specific paths with `$IsWindows` / `$IsLinux` / `$IsMacOS`; use `Join-Path` for all path construction
- GUID must be unique per script — generate with `[System.Guid]::NewGuid().ToString()`
- `PowerShellGet` must be installed: `Install-Module -Name PowerShellGet -Force -AllowClobber`
- Every script must have `[CmdletBinding()]` to support `-Verbose`, `-Debug`, `-WhatIf` (where applicable)
