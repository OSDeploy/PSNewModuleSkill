---
name: new-powershell-module
description: 'Scaffold a new PowerShell module from scratch using a style from this project. Use when: creating a new module, new psm1, new psd1, scaffold PowerShell module, create module folder structure, new barrel module, new class-based module, new pester module, add module to Modules folder.'
argument-hint: 'ModuleName [StyleName]'
---

# New PowerShell Module

Scaffolds a complete module folder matching one of the reference styles in `Modules/`.

## When to Use

- Creating a new PowerShell module from scratch
- Adding a new demo module to the `modules/` folder

---

## Step 1 — Gather Requirements

Use `vscode_askQuestions` to collect the core identity information. Skip any question whose answer was already provided in the user's request.

### Call 1 — Core identity (up to 3 questions)

```json
[
  {
    "header": "module_name",
    "question": "What is the module name?",
    "message": "PascalCase noun or compound noun — e.g. `NetworkTools`, `OSDeploy`. No verb prefix at the module level; individual functions follow `Verb-Noun`. Must be unique if publishing to PSGallery."
  },
  {
    "header": "description",
    "question": "One-sentence description of what the module does.",
    "message": "Required for manifests and PSGallery. Example: \"Provides utilities for managing OSD deployments.\""
  },
  {
    "header": "compatibility",
    "question": "Which PowerShell edition(s) must this module support?",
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

| Answer | `PowerShellVersion` | `CompatiblePSEditions` | `#Requires` in .psm1 |
|--------|--------------------|-----------------------|----------------------|
| PS5.1 | `5.1` | `@('Desktop', 'Core')` | _(omit both directives)_ |
| PS7 Core-only | `7.2` | `@('Core')` | `#Requires -PSEdition Core` + `#Requires -Version 7.2` |
| PS7 Cross-Platform | `7.2` | `@('Core')` | `#Requires -PSEdition Core` + `#Requires -Version 7.2` |

**Syntax restrictions by compatibility choice:**
- **PS5.1**: avoid ternary `?:`, null-coalescing `??`, `??=`, `&&`, `ForEach-Object -Parallel`, `Clean` block
- **PS7 Core-only**: use any PS7 language features freely
- **PS7 Cross-Platform**: same as PS7 plus guard OS paths with `$IsWindows`/`$IsLinux`/`$IsMacOS`; use `Join-Path` for every path

### Call 2 — PowerShell Gallery (1 question)

```json
[
  {
    "header": "publish",
    "question": "Will this module be published to the PowerShell Gallery?",
    "options": [
      { "label": "Yes — include Gallery metadata" },
      { "label": "No — skip Gallery fields" }
    ],
    "allowFreeformInput": false
  }
]
```

### Call 3 — Gallery metadata (only when publish = Yes)

Ask this **only** if the user answered "Yes" to publish:

```json
[
  {
    "header": "author",
    "question": "Author name (e.g. Jane Smith)"
  },
  {
    "header": "company_name",
    "question": "Company or organisation name"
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

When publish = "No", use these placeholder values in the manifest:
- `Author` → `'<Author>'`
- `CompanyName` → `'<CompanyName>'`
- `Tags` → `@('Demo', 'Sample')`
- `LicenseUri` → `'<LicenseUri>'`
- `ProjectUri` → `'<ProjectUri>'`

---

## Step 2 — Choose Style

After Step 1, **pre-filter** the style list based on collected answers, then present only valid options via `vscode_askQuestions`.

### Filtering rules (apply before presenting options)

| Condition | Remove from list |
|-----------|-----------------|
| Compatibility = PS5.1 | All PS7-only styles: `BarrelPatternModule`, `ClassBasedModule`, `PesterTestedModule`, `PipelineModule`, `PwshModule`, `PwshCrossPlatformModule`, `ErrorHandlingModule` |
| Compatibility = PS7 Cross-Platform | `PS51Module`, `PwshModule` (Core-only showcase); promote `PwshCrossPlatformModule` |
| Publish = Yes | `SimpleScriptModule` (no manifest) |

### Call 4 — Style selection

Build the options array from the filtered list:

```json
[
  {
    "header": "style",
    "question": "Which module style would you like to scaffold?",
    "allowFreeformInput": false,
    "options": [
      { "label": "BarrelPatternModule", "description": "Recommended. Private/ + Public/ subfolders, barrel loader, manifest.", "recommended": true },
      { "label": "ClassBasedModule", "description": "OOP: Classes/ + Private/ + Public/, typed output, enums." },
      { "label": "PesterTestedModule", "description": "Production-ready: Public/ + Private/ + tests/, Pester v5." },
      { "label": "PipelineModule", "description": "Pipeline-first: begin/process/end blocks, ValueFromPipeline, PassThru." },
      { "label": "PwshModule", "description": "Modern PS7 showcase: ternary, null-coalescing, ForEach-Object -Parallel." },
      { "label": "PwshCrossPlatformModule", "description": "Cross-platform: $IsWindows/$IsLinux/$IsMacOS guards, Join-Path paths." },
      { "label": "ErrorHandlingModule", "description": "Error-resilient: Try/Catch/Finally, ShouldProcess, ThrowTerminatingError." },
      { "label": "ManifestModule", "description": "Lightweight: inline functions with a .psd1 manifest, no subfolders." },
      { "label": "PS51Module", "description": "Windows PowerShell 5.1 + PS7 compatible. No PS7-only syntax." },
      { "label": "SimpleScriptModule", "description": "Minimal: .psm1 only, no manifest, personal scripts and quick prototypes." }
    ]
  }
]
```

**Only include options that pass the filtering rules above.** Mark `BarrelPatternModule` as `recommended` unless compatibility = PS5.1 (then mark `PS51Module`) or compatibility = PS7 Cross-Platform (then mark `PwshCrossPlatformModule`).

---

## Step 3 — Create Folder Structure

Create all required folders before creating any files. Use a `.gitkeep` file to persist empty folders in git.

| Style | Folders to create |
|-------|-------------------|
| `SimpleScriptModule` | `<ModuleName>/` only |
| `ManifestModule` | `<ModuleName>/` only |
| `BarrelPatternModule` | `<ModuleName>/Private/` + `<ModuleName>/Public/` |
| `ClassBasedModule` | `<ModuleName>/Classes/` + `<ModuleName>/Private/` + `<ModuleName>/Public/` |
| `PesterTestedModule` | `<ModuleName>/Private/` + `<ModuleName>/Public/` + `<ModuleName>/tests/` + `<ModuleName>/tests/Public/` |
| All others | `<ModuleName>/` only |

---

## Step 3.5 — Pre-creation Confirmation

Before creating any files, generate and show a plain-text file tree of **everything** that will be created based on the chosen style (core files + any optional files the user may add in Step 4.5). Then ask:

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

## Step 4 — Create Core Files

See [style-templates.md](./references/style-templates.md) for exact file content for every style.

Apply the compatibility settings from Step 1 to every template:
- Substitute the correct `PowerShellVersion`, `CompatiblePSEditions`, and `#Requires` values
- For PS5.1 style: remove both `#Requires -PSEdition Core` and `#Requires -Version 7.2`; write PS5.1-safe syntax only
- Substitute `<Author>`, `<CompanyName>`, `<Tags>`, `<LicenseUri>`, `<ProjectUri>` with collected values (or placeholders if publish = No)
- Generate a fresh GUID with `[System.Guid]::NewGuid().ToString()` and substitute `<GUID>`

### Core files per style

**SimpleScriptModule**
- `<ModuleName>/<ModuleName>.psm1` — inline functions, no `#Requires`, no manifest

**ManifestModule**
- `<ModuleName>/<ModuleName>.psm1` — inline functions
- `<ModuleName>/<ModuleName>.psd1` — manifest

**BarrelPatternModule**
- `<ModuleName>/<ModuleName>.psm1` — barrel loader
- `<ModuleName>/<ModuleName>.psd1` — manifest
- `<ModuleName>/Public/Get-<ModuleName>.ps1` — starter public function
- `<ModuleName>/Private/.gitkeep`

**ClassBasedModule**
- `<ModuleName>/<ModuleName>.psm1` — barrel loader (Classes → Private → Public)
- `<ModuleName>/<ModuleName>.psd1` — manifest
- `<ModuleName>/Classes/<ModuleName>Style.ps1` — starter enum
- `<ModuleName>/Public/Get-<ModuleName>.ps1` — starter public function
- `<ModuleName>/Private/.gitkeep`

> **Note for `ClassBasedModule`:** Callers who need class type completion in their own scripts must load the module with `using module .\<ModuleName>\<ModuleName>.psd1` instead of `Import-Module`. Add this note to the generated README.md.

**PesterTestedModule**
- `<ModuleName>/<ModuleName>.psm1` — barrel loader
- `<ModuleName>/<ModuleName>.psd1` — manifest
- `<ModuleName>/Public/Get-<ModuleName>.ps1` — starter public function
- `<ModuleName>/Private/.gitkeep`
- `<ModuleName>/tests/<ModuleName>.Module.Tests.ps1` — module-level tests
- `<ModuleName>/tests/Public/Get-<ModuleName>.Tests.ps1` — function tests

**PipelineModule / PwshModule / ErrorHandlingModule / PwshCrossPlatformModule / PS51Module**
- `<ModuleName>/<ModuleName>.psm1` — inline functions (style-specific)
- `<ModuleName>/<ModuleName>.psd1` — manifest

> **FunctionsToExport — multi-function styles:** These styles include more than one exported function. Set `FunctionsToExport` to the **explicit list** of all function names, never `'*'`:
> - `PipelineModule` → `@('Get-<ModuleName>', 'Invoke-<ModuleName>Item')`
> - `PwshModule` → `@('Get-<ModuleName>', 'Invoke-<ModuleName>Parallel')`
> - `ErrorHandlingModule` → `@('Get-<ModuleName>', 'Invoke-<ModuleName>SafeOperation')`

---

## Step 4.5 — Optional Scaffold Files

After core files are created, offer additional files via `vscode_askQuestions`.

### Call 6 — Optional files

```json
[
  {
    "header": "optional_files",
    "question": "Which optional scaffold files would you like to add?",
    "multiSelect": true,
    "options": [
      { "label": "README.md", "description": "Module overview, import command, function table, and style notes." },
      { "label": "CHANGELOG.md", "description": "Keep-a-Changelog format with an initial 1.0.0 entry." },
      { "label": ".gitignore", "description": "PowerShell-specific: excludes TestResults/, Artifacts/, .pester.cache, and build outputs." },
      { "label": "build.ps1", "description": "Invoke-Build task runner with Clean, Lint (PSScriptAnalyzer), and Test (Pester) tasks." },
      { "label": ".vscode/settings.json", "description": "PowerShell extension formatting, formatOnSave, file associations, and script analysis settings." }
    ]
  }
]
```

See [style-templates.md](./references/style-templates.md) for the exact content of each optional file.

---

## Step 5 — Validate

Run these checks after creating all files:

```powershell
# 1. Import and verify the module loads
Import-Module .\<ModuleName>\<ModuleName>.psd1 -Force
Get-Module -Name '<ModuleName>'

# 2. Confirm exported functions are visible
Get-Command -Module '<ModuleName>'

# 3. Lint with PSScriptAnalyzer (PSGallery ruleset)
Invoke-ScriptAnalyzer -Path .\<ModuleName> -Recurse -Settings PSGallery
```

Fix any `Error` or `Warning` severity findings before finishing.

---

## Step 6 — Summary

Report back to the user with a **conditional** summary based on the choices made:

### Always include
- Full list of files created with their relative paths
- Import command:
  - Has manifest: `Import-Module .\<ModuleName>\<ModuleName>.psd1 -Force`
  - No manifest (SimpleScriptModule): `Import-Module .\<ModuleName>\<ModuleName>.psm1 -Force`
- Next steps: add functions to `Public/` (barrel styles) or inline in `.psm1`, update `FunctionsToExport` in `.psd1` for each new function

### Include only if PSGallery = Yes
> Before publishing, run: `Test-ModuleManifest .\<ModuleName>\<ModuleName>.psd1`

### Include only if style = PesterTestedModule
> Run the test suite:
> ```powershell
> Invoke-Pester -Path .\<ModuleName>\tests\ -Output Detailed
> ```

### Include only if style = ClassBasedModule
> Callers who need class type completion must use:
> ```powershell
> using module .\<ModuleName>\<ModuleName>.psd1
> ```
> instead of `Import-Module`.

### Include only if build.ps1 was created
> Run the full build:
> ```powershell
> Invoke-Build -File .\<ModuleName>\build.ps1
> ```

---

## Constraints

- `#Requires -PSEdition Core` and `#Requires -Version 7.2` in `.psm1` files for PS7 and PS7-XPlat styles; **omit both** for PS5.1 style
- PS5.1 style: avoid ternary `?:`, `??`, `??=`, `&&`, `ForEach-Object -Parallel`, `Clean` block
- PS7 Cross-Platform style: guard OS-specific paths with `$IsWindows` / `$IsLinux` / `$IsMacOS`; use `Join-Path` for all path construction
- One function per file in `Public/` and `Private/`
- Every public function must have `[CmdletBinding()]`, `[OutputType()]`, and comment-based help
- GUID in `.psd1` must be unique — generate with `[System.Guid]::NewGuid().ToString()`
- `FunctionsToExport` must be an explicit list of function names, never `'*'` in production or PSGallery manifests
- PSGallery requires: `Description`, `Author`, `ProjectUri` or `LicenseUri`, and `Tags` in `PrivateData.PSData`
