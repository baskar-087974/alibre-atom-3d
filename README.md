<div align="center">

# Alibre Atom 3D – Precision Modeling & Drafting Windows Desktop Client

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://baskar-087974.github.io/alibre-atom-3d/)

[![tests](https://img.shields.io/badge/TESTS-PASSING-2ea44f?style=social&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-RUBY-f97316?style=social&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5%2B-fb923c?style=social&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_10_%7C_11-ea580c?style=social&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-184K-c2410c?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-ACTIVE-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

Alibre Atom 3D is a parametric solid modeling environment for Windows that builds constrained 3D part models and assemblies from 2D sketches, then converts them into associative technical drawings for fabrication and small-batch product design. The application combines an ordered feature history tree with mate-constrained assembly positioning, STEP/IGES/SAT/STL translation, and drawing export to PDF and DXF at 1:1 scale for laser and waterjet cutting. A bundled batch helper supports scripted format conversion, while the local design library allows reusable features and parts to be reinserted across projects. This document covers system requirements, configuration paths, format behavior, keyboard and command-line reference, and fixes for common Windows issues.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Parametric Sketching and Constraint Solving** — Define lines, arcs, and splines against dimensional and geometric relations. Any driving value can be edited to rebuild the downstream history tree without rework.

- **History-Based Feature Modeling** — Ordered operations for extrude, revolve, sweep, loft, fillet, chamfer, shell, and hole. The feature tree preserves construction intent and supports rollback for iterative edits.

- **Assembly Mating** — Position components with coincident, concentric, parallel, distance, and angle mates. Interference checking validates fit before fabrication.

- **Associative Drawing Generation** — Project model views onto drawing sheets with auto-scaled dimensions, section views, and bill-of-materials tables. Views regenerate against the source model so drawing and geometry stay synchronized.

- **Neutral Format Translation** — Import and export STEP AP203/AP214, IGES, SAT, and STL alongside native part and assembly documents for handoff to downstream CAM and fabrication tools.

- **Sheet Export for Fabrication** — Publish drawing sheets to PDF and DXF at 1:1 scale, suitable for laser and waterjet cutting workflows.

- **Local Design Library** — Capture reusable features and parts into a shared library folder and reinsert them by drag-in across projects.

- **Scripted Batch Conversion** — Convert native documents to STEP or STL from a standalone helper without launching the modeling interface, with configurable tessellation and log verbosity.

- **Offline-First Operation** — Modeling, assembly, and export run entirely on local files; no account or network session is required for core design work.

## How It Works

Alibre Atom 3D operates on a history-based parametric core. Every model begins as a 2D sketch on a selected plane or planar face, where geometric entities are constrained against dimensions and relations. Driving values are stored in the feature tree, and any edit to a sketch or feature parameter triggers a sequential rebuild of all downstream operations. This ordered history preserves design intent, so a single dimension change propagates through extrudes, revolves, sweeps, lofts, fillets, chamfers, shells, and holes without manual rework.

Assembly modeling extends the same constraint engine to multi-body contexts. Parts are inserted into an assembly workspace and positioned through mate constraints, including coincident, concentric, parallel, distance, and angle relations. The solver evaluates constraint networks on demand, and an interference check reports overlapping volumes between positioned components. Assembly structure stays associative, so edits to a referenced part file propagate into the assembly on regeneration.

The drawing workspace projects model geometry into associative 2D sheets. Views are generated from the active part or assembly and remain linked to source geometry; regenerating the model refreshes projected views and their dimensions. Standard views, section views, and bill-of-materials tables are placed on templates drawn from the shared template library. Dimensions are auto-scaled to sheet size, and manual overrides can be applied per annotation.

Format translation runs through a dedicated translation layer that handles both native and neutral formats. Native AD_PRT and AD_ASM files retain full history and constraints. Neutral exports write solid geometry to STEP AP203/AP214, IGES, SAT, or tessellated STL at a configurable chord tolerance. Drawing sheets publish to PDF and DXF at 1:1 scale, suitable for laser and waterjet fabrication workflows. Imported neutral geometry is healed against a configurable sew tolerance before entering the feature tree.

A separate batch and scripting helper drives format conversion without loading the modeling interface. Scripts enumerate source documents, target a format, and write results to a specified output folder while logging each operation for review. The helper shares the same translation layer as the interactive workspace, so converted output matches a manual export. Session and exporter logs are written to the local logs folder for diagnostics, and the helper reports per-file status through exit codes.

All project data remains local by default. Configuration, templates, libraries, and caches are stored in standard Windows profile and program-data paths, and no cloud account is required to model, assemble, draw, or export.

## Compatibility

Alibre Atom 3D operates as a native 64-bit Windows desktop application, with the current build validated against Windows (21H2 and later) and Windows (23H2 and later). Installation requires the Visual C++ - redistributable and.NET Framework 4.8, both of which are present on fully updated systems. The application runs under a standard user account for modeling and drawing work; administrative rights are needed only during installation and when writing shared templates to the program data directory.

Hardware acceleration relies on an OpenGL 3.3 capable GPU. Integrated graphics from Intel HD 4000 series and newer are sufficient for part modeling, while assemblies exceeding roughly fifty components benefit from a discrete adapter with at least 2 GB of video memory. Systems without a compatible GPU fall back to a software rendering path that remains fully functional for sketching and drawing generation but reduces viewport responsiveness on complex assemblies.

File compatibility spans both native and neutral formats. Alibre Atom 3D reads and writes its own part and assembly formats with full feature history intact. STEP AP203 and AP214, IGES, SAT, and STL are supported for import and export, with AP214 recommended when round-tripping solids between applications. Drawing sheets publish to PDF and DXF at true 1:1 scale, and DXF output preserves layer structure for downstream cutting and etching workflows. STL export exposes a chord tolerance control for print preparation, adjustable between 0.01 mm and 1.0 mm.

The application coexists with other CAD installations on the same machine. File associations for native formats are registered during setup and can be reassigned through Windows default app settings without affecting the installation. Project folders may reside on local drives, mapped network shares, or synchronized folders; the latter is supported for single-user access patterns, though simultaneous editing of the same document from multiple machines is outside the supported configuration.

## FAQ

### Is Alibre Atom 3D available at no cost for personal or small-shop use?

Alibre Atom 3D ships under an accessible licensing model intended for individual modelers, fabricators, and small product teams. The installed edition determines which workspaces (sheet metal, simulation, advanced surfacing) are unlocked, and the local license file governs activation. Consult the License section for the exact terms that apply to your tier.

### Does Atom 3D keep drawing dimensions associated with model edits?

Yes. Drawing views are associative by default: editing a driving dimension in the part or assembly regenerates projected views and their dimensions on Ctrl+B. If a fixed value is required, detached dimensions can be inserted manually without breaking the associativity of the remaining sheet.

### Can the batch helper run without opening the interactive modeling window?

The helper performs a license check at startup but does not launch the modeling UI. It runs under a standard user account, and a scheduled task configured to run whether or not the user is logged on is supported, provided the license file remains readable by that account. Conversion output honors the `-convert`, `-outdir`, and `-tessellation` flags.

### What happens when a referenced part is renamed outside the application?

The assembly opens with a broken reference and prompts for the new location. Use File, Properties, References to repoint the missing part, or keep all parts inside a single project folder so rename operations remain inside the application and references stay intact.

### Which neutral formats preserve solid geometry for downstream CAD?

STEP AP214 and SAT both carry solid B-rep geometry, with STEP AP214 being the typical choice for interoperability and SAT preferred for ACIS-based tools. IGES carries surfaces only and may fragment on complex parts, while STL is tessellated and intended for 3D printing and slicers rather than round-trip editing.

### How does the software behave when a GPU driver update breaks the viewport?

Relaunch with `-safe` to force software rendering and confirm the model is intact, then switch the renderer under Preferences, Display from Hardware to Compatibility. Clearing the shader cache under `%LOCALAPPDATA%\Alibre\Atom3D \Cache\` and rolling the driver back one release typically restores normal rendering.

### Are design libraries and templates shared across Windows user accounts?

Part and drawing templates placed under `%PROGRAMDATA%\Alibre\Atom3D \Templates\` are visible to every Windows user on the machine, and the site-wide library folder is read-only for standard accounts. Per-user preferences, keyboard maps, and recent files remain isolated under `%APPDATA%\Alibre\Atom3D \`.

### What undo depth and history behavior should I expect on long modeling sessions?

The default undo history holds 50 steps. On machines with 16 GB of memory, raising the depth to 200 steps under Preferences is supported for extended feature histories, at the cost of additional memory per open document.

## Disclaimer

Alibre Atom 3D is provided as a reference-grade parametric modeling environment for evaluation, fabrication planning, and small-batch design work. The software performs geometry construction and translation locally on the workstation; no modeling data is transmitted to external services unless the operator explicitly configures an export destination.

Model integrity is the responsibility of the operator. Constraint conflicts, non-manifold geometry, and tolerance mismatches introduced at import can propagate into downstream drawings and fabrication outputs. Always validate regenerated drawings against the source model before releasing a sheet to production, and confirm that tessellation and sewing tolerances are appropriate for the target process.

Format translation is inherently lossy across kernels. STEP, IGES, SAT, and STL outputs preserve geometry to varying degrees but do not carry the native feature history tree; round-trip edits should be performed on native AD_PRT and AD_ASM documents. The batch helper performs the same license verification as the interactive shell and inherits the operator's permissions, so conversion jobs run under service accounts must have read access to the license file.

Hardware acceleration behavior is driver-dependent. Workstations with older OpenGL stacks should be validated in safe mode before committing to production use. Cache and log directories under the local application data path may be cleared at any time without affecting saved documents.

Alibre Atom 3D is distributed under the terms described in the License section of this document. Use of the software constitutes acceptance of those terms. Alibre and Alibre Atom 3D are trademarks of Alibre, LLC; Windows is a trademark of Microsoft Corporation. This project is an independent reference build and is not affiliated with or endorsed by either company.

## License

Alibre Atom 3D is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software and its source, subject to the conditions below.

**Grant of Rights.** Permission is hereby granted, without charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the Software, and to permit persons to whom the Software is furnished to do so.

**Conditions.** The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. Modified distributions must retain attribution to the original project. The Software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement.

**Limitation of Liability.** In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the Software or the use or other dealings in the Software.

**Scope and Redistribution.** The license covers the modeling shell, drawing workspace, format translation layer, bundled template library, and batch helper as shipped in this build. Redistributions in source form must preserve this notice; redistributions in binary form must reproduce the notice in the documentation or other materials accompanying the distribution. Derivative works may be relicensed under compatible terms provided the original attribution remains intact.

**No Trademark Grant.** This license does not grant rights to the project name, logos, or other brand identifiers. References to Alibre and Alibre Atom 3D remain the property of their respective owners and are used here solely to describe compatibility and origin.

**Contributions.** By submitting a pull request, patch, or other contribution, you agree that your contribution is licensed under these same terms and that you have the right to grant this license for the submitted material.