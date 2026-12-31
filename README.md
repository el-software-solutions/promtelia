# <img src="promtelia-icon.png" width="36" height="36" alt=""> Promtelia

Promtelia is a native Windows Markdown editor and a local library for reusable prompts, rules, skills, and project context.

[Download Promtelia 1.2.0.10 for Windows x64](https://github.com/el-software-solutions/promtelia/releases/download/v1.2.0.10/Promtelia-1.2.0.10-Win64-Setup.exe) · [Microsoft Store](https://apps.microsoft.com/detail/9PNLBGJSG7MP) · [Release notes and checksums](https://github.com/el-software-solutions/promtelia/releases/tag/v1.2.0.10) · [Website](https://promtelia.com/) · [User guide](Help_En.md) · [YouTube](https://www.youtube.com/@Promtelia)

![Promtelia 1.2.0.10 visual Markdown editor and local document tree](screenshots/1.2.0.10/markdown-editor_dark.webp?rev=2)

## What you can do

- Edit Markdown visually or in a synchronized source pane with physical line numbers. Reorder tabs and navigate headings with the Outline.
- Work with tables, task lists, SVG and math. Preview supported Mermaid Flowchart and Sequence diagrams.
- Organize prompts, rules, skills and context locally. Manage linked blocks in **Properties → Rules and Context**, including inheritance and local exclusions.
- See effective link counts in the library tree and use **Where Used** to find folders and prompts that include a block.
- Preview the assembled Markdown and its ordered sources before copying it into your preferred AI tool. Promtelia does not send your documents to an AI service.
- Choose a light or dark theme and one of 29 interface language options. English is built in; 28 translations are included in the installer.

## Install

### Microsoft Store

Install Promtelia from the [Microsoft Store](https://apps.microsoft.com/detail/9PNLBGJSG7MP), or open Windows Terminal and run:

```powershell
winget install --id 9PNLBGJSG7MP --exact --source msstore
```

Follow any installation prompts from Windows Package Manager.

### Standalone installer

Run the [Promtelia Free 1.2.0.10 installer](https://github.com/el-software-solutions/promtelia/releases/download/v1.2.0.10/Promtelia-1.2.0.10-Win64-Setup.exe) on Windows 10 or 11 (x64). Setup installs for the current user. Back up an existing library before updating.

**Installer SHA-256:** `09A87F5443872A57234827A6772F10283D19115822DBB094D7399AF144137F06`

### WinGet community repository

Promtelia 1.2.0.10 is available in the WinGet community repository ([approved package update](https://github.com/microsoft/winget-pkgs/pull/521756)). Install the standalone edition from Windows Terminal:

```powershell
winget install --id ElSoftwareSolutions.Promtelia --exact --source winget
```

To upgrade an existing standalone WinGet installation:

```powershell
winget upgrade --id ElSoftwareSolutions.Promtelia --exact --source winget
```

## Screenshots

These current captures use the fictional Field Notes library in the native Promtelia 1.2.0.10 interface. All eight scenes are shown in both themes. These ShareX captures exclude the mouse cursor; the full-size WebP files preserve every pixel of the original PNGs.

| Rules and Context | Source with line numbers |
| --- | --- |
| ![Ordered shared blocks in folder Properties](screenshots/1.2.0.10/rules-context_light.webp?rev=2) | ![Synchronized visual Markdown and source pane](screenshots/1.2.0.10/source-pane_light.webp?rev=2) |

| Prompt library | Assembly sources |
| --- | --- |
| ![Library filtered by the trail tag](screenshots/1.2.0.10/prompt-library_light.webp?rev=2) | ![Rule, skill, context and active prompt in assembly order](screenshots/1.2.0.10/prompt-assembly_light.webp?rev=2) |

## Help, translations, and license

- Press **F1** for the included [English user guide](Help_En.md), or read the [online help](https://promtelia.com/help/).
- Choose **View → Settings → Appearance → Language**, save and restart. See the current [translation files](languages/) or [download all 28 packs](https://github.com/el-software-solutions/promtelia/releases/download/v1.2.0.10/Promtelia-1.2.0.10-Language-Packs.zip). The installer already includes them.
- [Read the changes in 1.2.0.10](release-notes.md). Report a reproducible problem in [GitHub Issues](https://github.com/el-software-solutions/promtelia/issues) or use [support](https://promtelia.com/contact/).
- Promtelia Free is proprietary freeware for personal and commercial use under the [English EULA](EULA.txt) and [Russian translation](EULA.ru.txt). Third-party notices and licenses ship with the installer.

Copyright © 2026 [El Software Solutions](https://el-software.com/). All rights reserved.
