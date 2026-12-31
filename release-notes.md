# Promtelia 1.2.0.10

Released December 12, 2026. Free for personal and commercial use on Windows 10 and 11 (x64).

## Changes since 1.1.0.16

- Manage shared instructions in the Rules and Context tab of folder and document Properties, with a searchable library-wide picker.
- See the effective order, inherited sources and local exclusions before saving links or previewing an assembly.
- Find the folders and prompts that use a rule, skill or context document in Where Used.
- See linked-block counts in the library tree. Click a badge to open Rules and Context for that item.
- Exclude an inherited block in a subfolder, choose whether the exclusion reaches its subfolders, and restore the parent assignment.
- Read physical line numbers in the synchronized Markdown source pane. Wrapped continuations retain their original line number.
- Drag document tabs to reorder them; pinned library tabs reopen in their saved order.
- Create or open a library from the welcome screen and save the first document into an empty library.
- Save external Markdown into a library while preserving navigation links and reporting unavailable local images.
- Keep the library tree at its reading position after renaming or pasting items, with rendering fixes when resizing the window.
- Use the updated English guide and 28 external language packs, alongside the built-in English interface.

## Download

- [Windows x64 installer](https://github.com/el-software-solutions/promtelia/releases/download/v1.2.0.10/Promtelia-1.2.0.10-Win64-Setup.exe)
- Installer SHA-256: `09A87F5443872A57234827A6772F10283D19115822DBB094D7399AF144137F06`
- [28 language packs](https://github.com/el-software-solutions/promtelia/releases/download/v1.2.0.10/Promtelia-1.2.0.10-Language-Packs.zip)
- The installer already includes all language packs and the English user guide.

### Microsoft Store and WinGet

[Get Promtelia from Microsoft Store](https://apps.microsoft.com/detail/9PNLBGJSG7MP) or install it from Windows Terminal:

```powershell
winget install --id 9PNLBGJSG7MP --exact --source msstore
```

Promtelia 1.2.0.10 was published in the WinGet community repository on December 31, 2026 ([approved package update](https://github.com/microsoft/winget-pkgs/pull/521756)). Install the standalone edition with:

```powershell
winget install --id ElSoftwareSolutions.Promtelia --exact --source winget
```

To upgrade an existing standalone WinGet installation:

```powershell
winget upgrade --id ElSoftwareSolutions.Promtelia --exact --source winget
```

[Release walkthrough](https://promtelia.com/release-notes/1-2-0-10/) · [User guide](https://promtelia.com/help/) · [License](https://promtelia.com/eula/)
