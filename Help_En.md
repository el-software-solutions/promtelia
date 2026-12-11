# Promtelia User Guide

Promtelia is a local Markdown editor and a library for reusable prompts, rules,
skills and project context. Library documents and their images are stored in a
`.prmtdb` file. You can also edit Markdown files without opening a library.

## Start a library

1. On the welcome screen, choose **Create library…** and select a location for
   your `.prmtdb` file. Choose **Open library…** if you already have a library.
2. Choose **Library → New Prompt** to create a prompt at the library root.
   To organize prompts in a folder, choose **Library → New Folder** and select
   the folder before creating the prompt. New items appear in **All**.
3. Use **Properties…** (Alt+Enter) to change an item's name, role, tags, comment
   or icon. Folder properties offer eight folder colors.

Use **File → Open library…** to reopen an existing library. Older `.sqlite`
libraries remain supported. Back up the library with **File → Back up library…**.

## Build a prompt from project rules and context

Keep instructions that apply to many tasks in separate documents. For example,
a project folder might contain a **Coding rules** document, a **Project context**
document and several task prompts.

1. Create a document for your shared instructions. In **Properties…**, change
   **Document role** from **Prompt** to **Rule**, **Skill** or **Context**.
   The role makes the document available in the link picker.
   Changing the role selects its default icon immediately. You can choose another
   icon afterwards; Cancel discards both changes.
2. Select the project folder and open **Properties… → Rules and Context**.
   **Library → Linked rules and context…** opens the same tab for the selected item.
   Click a number in the library tree's **Rules and Context** column to open
   this tab for that row. The badge counts enabled rules, skills, and context
   after inheritance and exclusions. Counts above 99 are shown as **99+**.
   Hover over the badge to see the exact count.
   The picker shows blocks from this folder first, then from parent folders
   starting with the closest, followed by the rest of the library. Search by
   name or folder path, then select a block and click **Add**.
3. Use **Move up** and **Move down** to order links assigned here. Folder links
   apply to prompts in that folder. Check **Include this block in subfolders**
   to pass a link to descendants. Inherited rows show the source folder.
   Use **Open folder** to go to its **Rules and Context** tab.
   In a subfolder, select an inherited link and choose **Remove link** or
   **Exclude**. This creates a local exclusion for that folder and its
   subfolders. Clear **Include this block in subfolders** to scope the
   exclusion to prompts in this folder. Select **Restore inherited** to use
   the parent assignment again. Click **Save** to apply the change.
4. Open a task prompt's **Rules and Context** tab to see the effective assembly order.
   You can add task-specific links, **Exclude** an inherited block for this prompt
   or **Restore inherited** to use the folder assignment again. The closest
   assignment determines the block's position and state. Each block appears once.
5. Click **Preview assembly** to review and copy the result with your current
   link edits. **Save** commits the links and the **General** fields together.
   **Document → Preview assembled Markdown** opens the assembly with saved links.
   Its **Linked rules and context…** button opens the active prompt's properties.
6. In **Sources in assembly order**, double-click a row or select it and press
   **Enter** to open that document. Click **Copy all**, or use **Document →
   Assemble and copy** (Ctrl+Shift+F9) to copy the assembly directly.

Open **Where Used** in a rule, skill or context document's properties to find
folders that link it directly and prompts that include it after inheritance and
exclusions. **Open** goes to the selected folder's links or to the prompt's tab.

Assembly reads the current text of open documents, including unsaved edits.
It combines the enabled linked documents with the active prompt at the end.
**Wrap text** adjusts the display. **Copy all** copies the exact assembled Markdown.

## Open, save and close documents

- A normal click in the library tree opens a preview tab. Use the pin button
  immediately before its close button, use **Ctrl+P**, or middle-click the
  document in the tree to keep a separate document tab.
  Opening an already open document activates its existing tab.
  The pin is the same height as the close cross. It is angled for a preview
  tab and animates into an upright filled pin
  when the tab is kept. Pinning another tab
  keeps the current editor active and preserves text and Undo.
  Click the pin again or press **Ctrl+P** to unpin the tab; the animation
  runs back to the angled pin. Pin and Close highlight when you hover over them.
  Drag a tab by its title and release it at the insertion mark to reorder it.
  Pinned library documents reopen in the saved tab order.
  Right-click a tab for **Pin/Unpin**, **Close tab**, **Close other tabs**,
  **Close tabs to the right** or **Close all tabs**. The menu operates on the
  clicked tab without switching documents. **Shift+F10** on the tab bar opens
  the active tab's menu. Cancelling a save stops a group close.
- **Ctrl+S** saves the active document. Library AutoSave waits for a pause after
  editing; it does not keep saving an unchanged document. Change its delay in
  **View → Settings…**. External files use manual saving.
- Close a tab with its close button or **Ctrl+W**. The last closed tab leaves an
  **Untitled** draft. Closing an edited draft or external file offers save choices.
- A new draft saves into the currently selected folder, or beside the selected
  document. With no selection, it uses its last remembered folder or the library root.
- Right-click the tree header to show or hide columns. Rules and Context,
  Favorite and Completed have equal fixed widths and stay at the end.
  To hide or show Rules and Context, use the tree's context menu or
  **View → Settings… → Appearance**.
- **Document → Document history…** lists saved library revisions. Restoring a
  revision is undoable and creates a new revision when saved.

## Edit external Markdown files

Choose **File → Open Markdown…** (Ctrl+O), drop `.md` / `.markdown` files onto the
editor, or open an associated file from Explorer. External tabs use a distinct
color and show the full path in their hint.

The first Save offers **Save to file** or **Save into Library**. After choosing
Save to file, Ctrl+S writes that file directly. **File → Save into Library…** adds
the current text and local attachments to your library while leaving the original
file unchanged. Choose **Save into Library** in the first Ctrl+S dialog to do
the same. Choose or create a library when prompted. The document goes into the
selected folder, beside the selected document, or into the library root when
no folder is available. After saving, find the new document in **All**.
Links to other Markdown documents, links outside the source folder and links
to missing files keep their destinations and anchors in the saved text.
Relative navigation uses the open external file's folder. If a save fails,
hover over the tab to read the full error.
**Save As…** (Ctrl+Shift+S) chooses a different file target.

When Promtelia can match your edits to the saved Markdown, Ctrl+S updates those
blocks and preserves the bytes around them. For example, editing a paragraph
keeps the spelling of a nearby heading, table and code fence. If the changes
need a wider rewrite, **Review Markdown changes** shows the saved and proposed
text. Choose **Save shown changes**, choose **Save As…** for a separate file,
or cancel and keep working in the tab.

An edit to an existing table row, code line or single-line list item can keep
the remaining rows, code fences and list markers as written. Promtelia uses
the review window when it needs confirmation for a wider change.

Right-click an individually mapped block and choose **Edit block Markdown…**
to see its Markdown, including the original spelling of an unchanged block.
Enter one complete block and click **Apply** to return to the document. Undo
reverses the accepted edit in one step. **Cancel** discards the dialog draft.

Click the **View Source** icon at the right end of the status bar, use **View → Document
source**, or press **Ctrl+U** to edit the Markdown for the current tab. The icon
turns green when the pane is open. Drag the divider to resize the pane below
the visual editor. Markdown and supported fenced code are highlighted.
When you open another document, the open pane follows that document.
The left margin shows physical source line numbers. Wrapped continuations
keep the number of the original line.
Move the caret or select text in either pane to see the corresponding position
in the other. The inactive pane shows a dimmed caret. Source-only delimiters
map to nearby visible text. Changes appear in both panes as you type. Click
the cross to close the source pane. Undo and Redo in either view use the
document history. **Ctrl+S** applies any pending input and saves the
document.

Use **Copy source reference** in the editor context menu to copy a path and
saved line range such as `@docs/plan.md#L42-45`. Put the caret on a line or select
the passage you want to share. A table cell points to its row. A nested list
item includes its continuation, and fenced code points to the selected body
lines. A visually wrapped line keeps its line number in the file.

Paths use the nearest Git worktree as their base when available. Paths with
spaces are quoted. If you have unsaved edits, save the file first or select
the current text and use **Copy**. If another program has changed the file
on disk, reload the file before copying its reference.

Use **View → Settings… → File associations** to register Markdown and library
types, then select Promtelia in Windows default-app settings.

## Write and navigate Markdown

Right-click a saved external Markdown document and use **Copy source reference**
to copy a checked file and line reference. With unsaved edits, you can save
first or copy the current text. Library references include the document title,
the revision or working copy identifier, and a quote.

Clean external tabs reload when another editor changes the file. If the tab has
local edits, **Compare with file on disk…** shows both versions and lets you
keep editing, reload the file or save your edits as a separate copy.

Use **Add review note…** to attach a note to the selection, current block or
table row. **Review notes…** shows the source version, can return to an unchanged
selection, and exports a Markdown review package. Notes from an older source
version retain their quotes and are marked for review.

The toolbar offers paragraph and H1–H6 headings, lists, code, source Markdown,
tables, quotes, bold, italic and inline code. Use the formatting buttons for
subscript, superscript, strikethrough, highlight and underline. The buttons
follow the caret's current style. Click an active block style again to return
to a paragraph. Undo and Redo work with formatting, tables and pasted images.

Use the checkbox button or **Insert → Checklist item** to make the current
paragraph or selected list items into tasks. Enter continues the checklist.
Click a checkbox or press **Ctrl+Space** to change its state. Promtelia saves
tasks as Markdown list items using [ ] or [x]. A mouse click keeps the
reading position, caret and selection. Use the Ω button or
**Insert → Greek symbol…** to choose a letter. Use **Insert → Emoji…** or the
smiley button to pick an emoji. Emoji stay as Unicode in Markdown and use the
available color font in the editor.

The first toolbar button toggles the library sidebar. Open library and Save
remain available in the File menu and through their keyboard shortcuts. Pin
and Close are available directly on each document tab. Linked rules and context
has a linked-documents icon; the assembly preview has a document with an eye.
The trash icon immediately after **Properties** moves the selected library folder
or document to Trash after confirmation.

- Open **Table** in the editor's context menu to add or remove rows and columns,
  change column alignment or remove a table.
  With the caret in a cell, **Ctrl+Page Up** and **Ctrl+Page Down** insert a row
  above or below it. **Ctrl+Home** and **Ctrl+End** insert a column to its left
  or right. The caret moves to the new cell, and Undo reverses the insertion.
  Outside a table, these keys keep their normal navigation behavior.
  **Move row up** and **Move row down** keep the header first. Copy a rectangle
  of cells from Excel and paste into the starting cell to fill or expand the table.
- Click the checkbox in a `- [ ]` task item or press **Ctrl+Space** in the item.
  Simple `>` quotes and GitHub Alerts such as `> [!NOTE]` are editable after opening
  or pasting Markdown.
- Use **Ctrl+click** on a `#heading` or `guide.md#heading` link to go to the heading
  in Promtelia. Relative paths use the open Markdown file's folder.
- Use the copy icon at the top right of a code block to copy its body without fences.
- Use the pencil beside it to choose a language label or enter your own.
  An empty label gives plain code. For a rendered diagram, the pencil opens the
  source and preview. **Change code language…** in the context menu is also
  available.
- Add a language label to a code fence. Promtelia includes highlighting
  for JSON, YAML, diff, PowerShell, Pascal, Python, JavaScript, C++, C#,
  Rust, PHP, SQL, HTML and XML, CSS, Go, Kotlin, Dart, Swift, Lua, R, Ruby,
  Java and Zig. Common labels such as `ps1`, `delphi`, `py`, `js`,
  `c++`, `cs`, `htm`, `golang`, `kt` and `rb` work too. Interpolated
  strings use one color throughout. HTML uses a shared markup profile with XML.
- Use the sidebar **Outline** tab to browse headings. Click a heading to move the
  caret there and align it with the top of the editor where possible.
- A heading needs a space after its hashes: `#### Heading` is H4. Put a blank line
  before `---` to create a horizontal rule rather than a heading underline.
- Click **Horizontal rule** on the toolbar to insert a divider and continue in
  the following paragraph. Surrounding text is preserved; selected text is
  replaced. In a code block or table, the divider goes after the whole block.
  One Undo restores the original text and selection.
- Source blocks preserve Markdown syntax the visual editor cannot yet represent.
- Use **Ctrl+F** to find text, **Ctrl+H** to replace it, and **F3** for the next match.
- In **Settings → Typography**, choose an installed prose font, the maximum
  reading width and the line spacing. The settings apply to open tabs.

## Toggles

Open a Markdown file containing a section like this, or paste it as Markdown.

```markdown
<details>
<summary>Tips for collapsed sections</summary>

### A heading inside the section

The body can contain lists, images, code blocks and other sections.

</details>
```

Use **Insert → Toggle…** or the **Insert toggle** toolbar button to enter a title and choose
whether it starts expanded. Click a summary to expand or collapse it. With
the caret on the section, **Ctrl+Space** also toggles it. The `open` attribute
records the initial state.

Click the pencil in the header to edit content directly in place. The editor
expands across the document area and down toward its bottom edge.
The formatting toolbar works inside that editor. The section header shows
icons for applying changes, discarding the draft and closing the editor.
Applying or closing commits the body as one undoable edit. Use **View Source**
to change the title, attributes or wrapper and to edit sections inside lists.

## Mathematical expressions

Use **Insert → Inline formula…** or the formula toolbar button to insert a
formula within text. Use **Insert → Formula block…** or the button's menu
to give a formula its own block.

Use `$...$` or `\(...\)` for an inline expression. GitHub's inline dollar
and backtick syntax also works. Use `$$...$$`, `\[...\]` or a fenced block
labelled `math`, `latex` or `tex` for a display expression.

```markdown
Inline: $E=mc^2$

$$
\frac{-b\pm\sqrt{b^2-4ac}}{2a}
$$
```

Double-click an inline formula or use **Edit formula with preview** from
its context menu. For a display formula, use the pencil on the block.
The source and read-only preview appear side by side. Use the preview scrollbar
or mouse wheel to read a tall formula, then choose **Apply** or **Cancel**.
Keep the delimiters when editing an inline expression, and use `\$` for a
literal dollar next to math. One Undo reverts the applied edit.

The built-in offline renderer covers common TeX notation including Greek
letters, operators, fractions, roots, scripts, integrals, sums, matrices and
aligned equations. It implements a subset of the TeX syntax used by MathJax
and KaTeX. Unsupported commands preserve the source and show a diagnostic.

## Mermaid diagrams

A closed code fence with the language `mermaid` displays a native diagram.
Flowchart and Sequence are supported; other Mermaid diagram types keep their
source and show an explanation. For example:

```mermaid
flowchart LR
  A[Write a prompt] --> B{Review}
  B -->|Ready| C([Use it])
  B -->|Revise| A
```

Right-click a diagram for **Show diagram source**, **Show diagram**,
**Rebuild diagram** and **Open diagram viewer...**. Double-click its preview to
open the viewer. Edit the source with the ordinary editor; searching inside a
diagram also reveals the source. **Copy code** and the copy button copy the
original Mermaid body. Prompt assembly, Markdown export and saving retain the
Mermaid fence and source. Viewing a diagram does not create an edit or save.

Choose **Insert → Mermaid flowchart** or **Insert → Mermaid sequence** for a
working example. **Paste with code detection** recognizes a Mermaid flowchart
or sequence and adds the language label. Use the pencil button next to Copy
on a diagram block to open its source and preview. **Document → Edit diagram
with preview…** opens the same editor for the current block. Applying the edit
is a single Undo step. For a diagram nested in a list in an external file, use
**Edit document Markdown…** from the editor's context menu.

The document fits wide diagrams to its available width. The separate viewer
offers **Fit**, a 10–400% zoom slider, Ctrl+mouse wheel zoom, scrollbars and
**Copy source**. The ordinary mouse wheel scrolls the document or viewer.
Open the viewer by double-clicking the preview or using **Document → Open
diagram viewer…**. Drag within a zoomed diagram to pan. The **Fit (F)** button
and the **F** key fit the entire diagram.

Use **Save PNG...** at the bottom of the viewer to save the complete diagram
with the current theme's background and colors. The PNG includes offscreen
content and is independent of the viewer's zoom and scroll position. Normal
diagrams use one pixel per logical unit at 96 DPI. Large diagrams are scaled
uniformly to fit 16 megapixels and 16384 pixels per side, without cropping.
Saving a PNG leaves the Markdown source and its Undo history unchanged.

Flowchart supports TB/TD, BT, LR and RL directions, seven common node shapes,
solid/dashed/thick edges, labels, chains, `&` lists, subgraphs, cycles and basic
`classDef`, `class` and `style`. Sequence supports participants, actors, aliases,
common solid/dashed arrows, self messages, nested activations, notes,
`loop`, `alt`/`else`, `opt`, `par`/`and` and `autonumber` (also start and step).
Use `<br/>` for a label line break and `#59;` for a literal semicolon.

This native layout may differ from other Mermaid viewers. Configuration
directives, HTML/CSS beyond the small style profile, Markdown Strings, newer
metadata shapes, images, icons, click actions and advanced Sequence commands
are unsupported. A syntax error, unsupported command or resource limit leaves
the source visible with a line/column diagnostic; correct it and rebuild.
Nothing from a diagram executes code or accesses the network.

Budgets are 262144 UTF-16 source units, 500 flow nodes, 2000 edges,
50 participants, 2000 Sequence events, 24 nested levels, 4096 units per label,
30000 drawing primitives and 32768 logical pixels per scene dimension.
A graph may reach the scene or routing budget before its object count limit.

## SVG previews

Use **Insert → SVG example**, a fenced block labeled svg, or **Paste with code
detection** on an SVG document. The pencil opens the source beside its native
preview and the viewer can export PNG. Local shapes, paths, text and basic
gradients are supported. For constructs outside that profile, the source
stays visible with a diagnostic.

## Paste links, screenshots and paths

Paste a single `http://` or `https://` address with **Ctrl+V** to insert a link.
**Ctrl+click** follows the link. Use **Ctrl+Shift+V** for plain text; pasting into
a code or source block also keeps the address as text.

Take a screenshot with **Win+Shift+S**, place the caret in editable text and press
**Ctrl+V**. Screenshots are compressed as lossless PNG. Library images are stored
inside the database. For an external file, Save writes images to a neighboring
`<filename>.assets` folder. Keep that folder with the Markdown file when sharing it.

Pasted paths in ordinary text are protected as inline code where appropriate.
**Paste as plain text** and **Paste as code** are available for explicit control.

Drag PNG, JPEG or SVG files from Explorer into the document. Dropping onto
code or a diagram adds images to a following paragraph. Library documents store
the original image bytes. External Markdown links to the original file, using
a relative path on the same drive. Use **Image…** on the toolbar or editor menu
to see the path and loaded dimensions, or set the display width. Set width to
zero for automatic sizing with standard Markdown image syntax. A custom width
uses the HTML img width attribute and keeps the original file intact.
Images referenced by an HTTP or HTTPS URL load in the background. Promtelia
can reuse previously downloaded images from its temporary cache for up to
24 hours. The Markdown keeps the original URL.

## Extended Markdown

The editor recognizes strikethrough, highlight, underline, subscript and
superscript. Use paired tildes for strikethrough, paired equals signs for
highlighting, and the HTML ins, sub and sup elements for the other formats.
Angle-bracket HTTP(S) and mailto links are clickable. A heading can end with
{#custom-id} for a named local link. Use a br tag for a line break in a table
cell and the nbsp entity for a non-breaking space. Footnotes, definition
lists and arbitrary HTML remain accessible as source.

## Find and organize prompts

The sidebar tabs are **All**, **Favorites**, **Recent**, **Trash**, **TagCloud**,
**Search** and **Outline**. Hover over an icon to see its name. Arrow keys in the
library tree open previews; Enter opens the focused document and Ctrl+Enter pins it.

In **Document Properties**, click the tag icon at the right of **Tags**, or press
**Alt+Down** in that field, to show the tags used in the library. Click a tag to
append it to the comma-separated field. Existing tags are not added twice. Press
**Esc** to close the dropdown, and click **Save** to apply the changes. You can
still type new tags directly; a leading `#` is optional.

In the sidebar, click a cloud tag to list its documents. **All documents** or Esc
clears the tag selection.
**Search** contains the text query, tag filter and selected-folder scope.

Click the star or checkmark columns to mark a document **Favorite** or **Completed**.
Right-click the column header to choose visible columns. Comments appear in hints.
Use **Move to Trash** to remove items from normal views and **Restore** in Trash
to bring them back. Folder expansion is remembered between sidebar views.

A single click selects a folder without changing its expansion. Click the chevron
or double-click the folder name to expand or collapse it; the folder icon animates
as before. Left and Right arrow keys also collapse and expand folders. Chevrons
highlight on hover, and folders without children have no chevron. Selected rows
use gray in the dark theme and pale blue in the light theme, with a thin outline.

To rename an item, select it, then click its name again and pause for about a
second, as in Windows Explorer. Type the name and press **Enter** to keep it or
**Esc** to cancel. **F2** starts renaming immediately. Clicking an icon or chevron
does not start renaming. New items go inside the selected folder, or beside the
selected document. Names in other folders or Trash do not affect numbering;
names in the same folder are compared without regard to letter case.

## Appearance and quick controls

Set the library tree scale in **Settings → Editing → Library tree zoom**.
This setting applies to the tree text, row spacing and indentation. The
editor has its own zoom control.

Hold **Ctrl** and click rows to select individual documents and folders.
In **All**, drag any selected row onto a folder to move the group into it.
Drop between rows to place the group in order. Items of the same kind keep
their relative order, and a selected folder moves with all its contents.
With focus in the tree, use **Ctrl+C**, **Ctrl+X** or the context menu.
Select a destination folder and press **Ctrl+V**. A document row pastes into
its parent folder. With no focused row, Paste uses the library root.
Renaming, pasting and moving items in **All** keep the current place in the tree.
Copy uses the last saved text and gives copies their own identities and
history. Cut moves the originals when you paste. Copying and moving work
within the current library.

Open **View → Settings… → Appearance** to change the theme or language.
The **Editing** tab contains spelling and autosave settings. **Ctrl+L** hides
or shows the library sidebar.

Choose **View → Settings… → Appearance → Language**, select your language,
click **Save** and restart Promtelia. To return to English, select **English**
in the same list and restart again. Under **Editing**, **Spelling language**
selects an installed Windows dictionary. **F1** opens this English guide.

The status bar shows item count, active tags, spelling and zoom. Click the tags to
open document properties. Click the spelling indicator to toggle checking;
right-click it to change the installed Windows dictionary. Right-click Zoom for
presets or a custom percentage. Ctrl+mouse wheel also changes editor zoom.

Minimize sends Promtelia to the Windows taskbar. The window's close button
moves Promtelia to the system tray while documents stay open. Click the tray
icon to restore the window. To quit, choose **File → Exit** or right-click the
tray icon and choose **Exit**.
Under **View → Settings… → System tray**, enable
**Start Promtelia when I sign in to Windows**
and click **Save** to start Promtelia at sign-in for your Windows account.

## Essential shortcuts

| Action | Shortcut |
|---|---|
| Open Markdown / open library | Ctrl+O / Ctrl+Shift+O |
| New prompt / new folder | Ctrl+N / Ctrl+Shift+N |
| Save / Save As | Ctrl+S / Ctrl+Shift+S |
| Rename / Properties | F2 / Alt+Enter |
| Pin or unpin / close tab | Ctrl+P / Ctrl+W |
| Copy prompt / assemble and copy | Ctrl+Shift+F8 / Ctrl+Shift+F9 |
| Export document | Ctrl+E |
| Show or hide sidebar | Ctrl+L |
| Insert table row above / below | Ctrl+Page Up / Ctrl+Page Down |
| Insert table column left / right | Ctrl+Home / Ctrl+End |
| Choose existing tags from the Tags field | Alt+Down |
| Open this guide in the editor | F1 |

**Help → Website** opens the Promtelia site and **Help → Online Help** opens the
online guide in your browser. **Help → About Promtelia…** shows the version,
support email and copyright. Open **Acknowledgements** there for the free
components used in Promtelia. Third-party notices and license texts are
included in the application folder.
