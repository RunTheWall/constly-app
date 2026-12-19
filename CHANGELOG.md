# Constly release notes

What is new in each release of Constly. Download the latest at
[constly.com/download](https://constly.com/download).

## 4.22.2 (2026-12-20)

- UTF-16 files open, and save back in the same encoding. That covers
  what Windows PowerShell's `>` writes. Folder search, the git marks and
  `constly export` read them too.
- A selection is drawn in your theme's selection colour and stays
  highlighted however far you scroll, after ⌘A or a long drag. In Vim
  mode, visual selections are drawn the same way.
- Prices read as prices: a line like "~$500 a week, ~$80 a day" stays
  text in the editor and in a PDF, and formulas like `$x$` work as
  always.
- The three built-in themes are now named Constly Light, Constly Sepia
  and Constly Dark. The colours are the same, and your chosen theme
  stays chosen.
- An image whose path is written in angle brackets, which is how VS Code
  writes a path with spaces, shows in the editor.
- On macOS, ⌘W closes Settings when Settings is in front.
- A handful of smaller fixes and polish.

## 4.21.0 (2026-11-30)

- Select text and a formatting bar appears beside it: Bold, Italic,
  Strikethrough, Inline code, Link, a Heading menu and Quote, each showing
  whether the selection already has it. From the keyboard, ⌘⇧B
  (Ctrl+Shift+B) moves into it. Settings ▸ Editor ▸ "Formatting bar on
  selection" turns it off.
- The Bold, Italic and Inline Code shortcuts toggle: press one again and
  the mark comes off. New shortcuts: Strikethrough is ⌘⇧X (Ctrl+Shift+X),
  Quote is ⌘⇧. (Ctrl+Shift+.) and Inline Code is ⌘E (Ctrl+E).
- Ten more themes, free like everything else in Constly: Catppuccin (Latte
  and Mocha), One (Light and Dark), Tokyo Night (Light and Night), Gruvbox
  (Light and Dark) and Solarized (Light and Dark, high contrast). They're
  in Settings ▸ General ▸ More themes.
- Math written with `\( \)` and `\[ \]` is drawn as math, in the editor
  and in exports, so formulas pasted from an AI chat or a LaTeX paper just
  work. Escaped brackets that aren't math, such as `array\[0\]`, are left
  alone. Settings ▸ Editor ▸ "Math with \( \) and \[ \]" turns it off.
- Zoom into a Mermaid diagram, or save it as an SVG file: move the pointer
  over a diagram and two buttons appear in its corner. Both are in the
  command palette too.
- Move table rows and columns with the buttons above the table, or with
  Option+Shift+Arrow (Alt+Shift+Arrow on Windows and Linux). One Undo puts
  the table back. The table bar's buttons are icons now.
- JSON front matter is recognised, like YAML and TOML: shown as a table of
  fields, kept out of the outline and out of exports.
- The update dialog shows what's in the update before you click.
- Task list boxes take the theme's colours and sit level with their text.
- Constly keeps a recovery copy of unsaved text about every 3 seconds while
  you type.
- On Linux, Ctrl+Q quits, and still asks about unsaved work first.
- First-run setup names the License Agreement, and it's one click away in
  the Help menu (the ⚙ menu on Windows and Linux).
- A handful of smaller fixes and polish.

## 4.15.1 (2026-11-24)

- Fold a section under its heading: rest the pointer on a heading and click
  the arrow in the margin. Fold Section, Unfold Section, Fold All Headings
  and Unfold All are in the command palette, and on a Mac in the View menu.
  Folding only changes what you see: saving, exports, print and search
  still have every word.
- When another program, an AI agent say, rewrites the file you have open,
  Constly marks what changed right in the text, and a bar offers Keep and
  Revert. Nothing on the page moves when the marks come or go.
- Export from the command line: `constly export notes.md` writes a PDF with
  your export settings, `--to html` writes the HTML file the app does, and
  `--to docx` (or odt, rtf, latex, epub) goes through Pandoc.
  `constly export --help` has the rest. On Windows the export runs and
  writes its file, but nothing it says reaches the terminal yet.
- Constly now needs macOS 12 (Monterey) or later. On a Mac with macOS 11,
  Constly 4.14.1 tells you the update needs macOS 12, doesn't download it,
  and keeps working as it is.
- Updates have a second address. If downloads.constly.com can't be reached,
  Constly checks for updates, and downloads them, from a copy on GitHub.
  Every update is still checked against Constly's signing key before it
  installs.
- A saved file on a drive that isn't plugged in waits for the drive:
  Constly keeps it in the session and tries again each time it starts, five
  launches in all. Unsaved edits to a missing file come back under its
  name, and if the file was changed elsewhere meanwhile, Constly shows the
  differences beside your draft.
- Code blocks have a Copy button. It copies just the code, with no newline
  after the last line.
- The outline highlights the heading you're in and opens scrolled to it.
- `==Highlight==`, if you want it: Settings ▸ Editor ▸ Highlight ==text==.
  Exports highlight it too. It's off unless you turn it on.
- Hidden files in the sidebar, if you want them: Settings ▸ General ▸ Show
  hidden files.
- Help ▸ What's New opens these notes, and Report a Problem… and Request a
  Feature… open the forms on Constly's public GitHub page. Help ▸ Third-Party
  Notices opens the licences of the open-source work Constly is built on.
  On Windows and Linux they're in the ⚙ menu.
- An emoji in a PDF exported with the built-in engine prints as itself, in
  black and white, where it used to come out as an empty box.
- In a table you're editing as a grid, Up and Down move to the cell above
  or below.
- A file Constly opens read-only (one with mixed line endings) can no
  longer be changed in the editor by ticking a task box, typing in a table
  cell or the like.
- Git change marks clear once a commit made in a terminal or another app
  lands.
- On a Mac, the lines of a two-line diagram label keep their spacing at
  every zoom.
- On Windows and Linux, Ctrl+Shift+E (Export HTML) and Ctrl+Shift+C (Copy
  as Rich Text) work, and the sidebar's menu uses each system's own words
  for its file manager and, on Windows, the Recycle Bin.
- `winget uninstall` removes Constly on Windows without opening a window.
- Security: a library that reads web addresses is updated after a flaw in
  it was published. Nothing in Constly was found to use the affected
  function, so this is a precaution.

## 4.14.1 (2026-11-06)

- Constly prints on Windows and Linux: Ctrl+P and ⚙ ▸ Print… open your
  system's print dialog, where Microsoft Print to PDF or Print to File makes
  a PDF. Settings ▸ Export offers the "System dialog" PDF engine there too.
- On a Mac, the print panel opens as a sheet on the window you print from,
  so your other windows stay usable.
- A printout's pictures follow Export PDF's rules: one outside the
  document's folder or on the web is listed in the review first, and prints
  only if it's ticked and you confirm.
- With the System theme, an open window follows your computer as it switches
  between light and dark. A diagram already on screen keeps its colours, on
  a background that keeps it readable, until it's next redrawn.
- Settings follows the theme switch in the editor's title bar.
- An exported HTML page draws its scrollbars and form controls dark in a
  dark browser, and keeps its diagrams readable there.
- On a Mac, `brew install runthewall/tap/constly` downloads from GitHub, so
  it works on networks that let GitHub through.
- Web pictures on https sites in an export follow your computer's proxy
  settings. On a Mac and on Windows that includes a proxy configuration
  (PAC) file and auto-discovery; on Linux it follows GNOME's proxy settings
  and HTTPS_PROXY.
- The export's image review points out a picture in a system folder, and
  starts it unticked unless you've already loaded it in the editor.
- On a Mac, Constly updates itself on an external drive or a second volume,
  as long as it can write to the folder it's in.
- If a future version needs a newer macOS than your Mac has, Constly tells
  you which one and keeps working as it is.
- Unsaved edits whose file has gone to the Trash keep the file's name, and
  Save As starts from that name.
- On Windows and Linux, the Welcome document shows the shortcuts your
  keyboard uses.
- Security: this release closes a published security advisory; update to be
  protected.
- A handful of smaller fixes and polish.

## 4.13.0 (2026-11-01)

- Update checks and downloads, licence activation and the Pandoc download
  follow your computer's proxy settings, so they work on company networks.
  On a Mac and on Windows that includes a proxy configuration (PAC) file,
  auto-discovery and a fixed proxy, and Constly signs in to the proxy with
  your existing Kerberos or NTLM sign-in. On Linux it follows GNOME's
  proxy settings and HTTPS_PROXY, with a user name and password where the
  proxy needs one.
- IT teams can set the update feed, a proxy and automatic update checks
  with a macOS configuration profile or Windows Group Policy.
- When Constly can't reach the network, the update dialog says why in
  plain words, and Copy diagnostics gives your IT team the details.
- Quit asks about each window with unsaved changes in turn, the one you
  used last first, whether you quit with ⌘Q, a menu, the Dock or a script.
- Display math indented under a list item or inside a quote draws as math,
  and the slash menu's Math Block goes into nested list items too.
- Insert Table (⌘T or /table) puts the caret in the new table's first
  header cell, ready for you to name the column.
- Coming back to a tab shows it where you left it.
- If a file from your last session has been moved or deleted, Constly
  tells you which one it couldn't reopen and where it was.
- On a Mac, ⌘V pastes into the document as soon as its window is in front,
  and Constly comes to the front after moving itself to Applications.
- A picture written as a file URL (`file:///…`) shows in the editor and in
  exports on every system.
- In a narrow window, the file name keeps clear of the title bar's
  buttons.
- PDF export puts a note in place of a picture it can't read and carries
  on with the rest.
- A handful of smaller fixes and polish.

## 4.12.0 (2026-10-20)

- Type / on an empty line for a quick-insert menu: headings, lists, tables,
  code and math blocks, a Mermaid diagram and more, with a preview of
  exactly what it will insert. Screen readers hear the preview too.
- Paste or drop a picture into a document. It is copied into an assets
  folder beside the document and linked, so the pictures travel with it.
  Hover a picture and press ⤢ to see it full size.
- GitHub's callouts (`[!NOTE]`, `[!TIP]`, `[!WARNING]` and friends) show as
  coloured notes in the editor, Reading mode and HTML export.
- Hugo's TOML front matter (`+++`) gets the same tidy properties panel as
  YAML, and every export agrees with the editor on what counts as front
  matter.
- Numbered headings for PDF, print and HTML exports, there when you turn
  them on.
- Select some text and the word count counts just that: "12 of 1,340 words".
- Files sort the way people count, so `note2` comes before `note10`.
- Dark mode reaches the scrollbars and checkboxes on Windows and Linux.
- On a Mac, Constly opened from its disk image offers to move itself to
  Applications, and Move to Trash works without asking to control Finder.
- PDF export takes very large and unusual pictures in its stride, with a
  note in place of any it can't draw.
- On Windows, the Constly program and its uninstaller carry Run The Wall's
  signature too.
- A handful of smaller fixes and polish.

## 4.10.0 (2026-10-03)

- **Import a Google Doc with its formatting, links, pictures, tables and
  comments.** Download it as "Web page (.html, zipped)" and import the zip;
  comments arrive as footnotes.
- **Word, ODT, RTF, LaTeX and EPUB import and export work without installing
  anything first.** Constly offers to fetch the converter it needs (about 25
  to 40 MB) and keeps it in its own folder.
- **The sidebar offers Rename and Move to Trash on symlinked folders too.**
- **On Windows, Apps & features lists Constly under Run The Wall.**
- A handful of smaller fixes and polish.

## 4.9.1 (2026-09-29)

- **Undo and redo cover tables.** Cmd+Z (Ctrl+Z on Windows and Linux) and,
  on Mac, Edit → Undo take back a new row, column or alignment one step at a
  time, and typing in a cell shares the same history.
- **Arrow keys step through front matter and math blocks** one line at a
  time, and front matter reads as YAML while you edit it.
- A handful of smaller fixes and polish.

## 4.9.0 (2026-09-28)

*Zoom, a page for the page, and diagrams in the PDF.*

- **Zoom.** View → Zoom In, Zoom Out and Actual Size, from 50 % to 300 %,
  remembered between launches and applied to every window.
- **Page setup for PDF and Word.** A4 or US Letter; narrow, standard or wide
  margins; page numbers; and a header with the document's title, or its
  title and the date. It's all in Settings → Export.
- **Mermaid diagrams in the PDF.** Flowcharts, sequence diagrams, charts and
  mindmaps come out as sharp drawings sized to the page, with text you can
  select.
- **A table of contents in Word.** A `[toc]` line becomes a Word table of
  contents, filled in when Word asks to update the document's fields.
- **PDF export takes the Markdown you find in the wild:** links to sections,
  whatever their case, old-style `<a name>` anchors, and HTML tables with
  merged cells.
- **Constly's windows open at a size that fits your screen**, on a small
  laptop or at a high display scale.
- A handful of smaller fixes and polish.

## 4.8.1 (2026-09-24)

*Three small things, done.*

- **The PDF gets a real table of contents.** A `[toc]` line becomes the
  list of headings with page numbers, linked, like the editor shows.
- **Screen readers hear whether a task-list box is ticked** in the HTML
  export.
- **Math renders inside table cells in the editor.**

## 4.8.0 (2026-09-21)

*Your documents, your pictures, your say.*

- **Images from anywhere, with one question.** An image that lives outside the
  document's folder, or on the web, gets a Load button in the editor and a
  review before a PDF or Word export. Constly asks once, in a system dialog
  that names the file, and remembers your answer until you quit. Anything you
  loaded is ticked when you export.
- **Word import brings its tables and pictures.** Tables arrive as tables,
  and the pictures come along, landing in a folder next to the file when you
  save it.
- **The caret lands where you click.** Under a stack of diagrams and equations,
  a click puts the cursor on the line you aimed at.
- **Updates show their progress.** A bar with megabytes while it downloads. If
  you keep working while it installs, Constly asks before restarting (Mac and
  Linux).
- **PDF export follows your code settings.** Dark code blocks and shell
  highlighting for unlabelled fences carry through to the PDF.
- **Pictures beside your document appear in the PDF.** An image the export
  cannot embed becomes a note in its place instead of stopping the export.
- **Export dialogs open in your document's folder.**
- A handful of smaller fixes and polish: a faster launch, crisper code
  comments in the dark theme, and a note when a web image could not be fetched.

## 4.7.1 (2026-09-06)

- **Fixed: the Settings window would not close.** In 4.7.0 its close button did
  nothing on every platform (maximize worked, which helped nobody). Quitting
  Constly was the way out; nothing was lost. Fixed, with a test so this class of
  bug fails the build instead of reaching you.

## 4.7.0 (2026-09-06)

*Constly meets your IDE.*

- **Open Markdown in Constly, straight from VS Code.** A new extension — also on
  [Open VSX](https://open-vsx.org/extension/constly/constly), where Cursor,
  Windsurf and VSCodium shop — hands the file you are looking at to Constly:
  saved if it needed saving, opened at the same line and column you were on.
  Look for *Constly: Open in Constly* in the editor title bar and the
  right-click menu. It opens several files at once too, from Finder, Explorer
  or the command line.
- **Update checks get through corporate networks** that inspect TLS, instead of
  quietly reporting "up to date" when a new version is waiting.
- **A rarer kind of start-up hiccup on Linux is fixed** — X11 sessions no longer
  lose a launch now and then.
- **A file that moves or is deleted out from under you now says so**, instead of
  being silently recreated when you save.

## 4.6.3 (2026-08-24)

- Reloading a file that changed outside Constly keeps your undo history, so a
  single undo brings your own version back.
- A handful of smaller fixes and polish.

## 4.6.2 (2026-07-11)

- Downloads and updates are about half the size. Constly now ships a build
  tuned for your Mac, Apple Silicon or Intel, and existing installs switch over
  on their own.

## 4.6.1 (2026-07-08)

- Long documents open fully rendered, with every table, diagram, math block,
  and table of contents in place from the first moment.
- Wide tables keep every column readable, and a table wider than the page
  scrolls sideways instead of squeezing.

## 4.6.0 (2026-07-06)

- Leave a table without reaching for the mouse: arrow out of the top or bottom
  row, or press Escape from any cell, to land on the line beside it.
- Command-click (Control-click on Windows and Linux) opens every kind of link,
  including bare URLs, www links, email addresses, and reference-style links, in
  every mode. Only http, https, and mailto targets open, always in your browser.

## 4.5.0 (2026-07-06)

- Export a PDF from inside Constly. It renders a self-contained,
  accessibility-tagged PDF that looks the same on every machine and works fully
  offline, with the same reading width you use in the editor. Prefer the system
  print dialog? It is one setting away.
- Imported web pages arrive as the article, with the navigation bars, cookie
  banners, and skip links left behind.
- Richer syntax highlighting across the board, shell commands especially. Two
  new options: render code on a dark panel under any theme, and treat an
  unlabeled code block as shell.

## 4.4.0 (2026-07-01)

- Print from inside Constly with a live preview: press the print shortcut and a
  real print panel opens, matching the page you see in the editor, with Save as
  PDF right there.
- Choose your reading width in Settings, Standard, Wide, or Wider, applied in
  both the editor and in print.

## 4.3.0 (2026-07-01)

- Each document opens in its own window, the feel where a window is a document.
  Prefer tabs? One setting puts it back.
- Everything returns exactly as you left it: quit with several windows open and
  relaunch to the same files, drafts, sizes, and positions.
- Inline markdown renders inside table cells, code, bold, italic, strikethrough,
  and links, revealing the raw text when you click in and formatting again when
  you click out.

## 4.2.2 (2026-06-29)

- Restart Constly and every tab comes back in order, the one you were on in
  focus and unsaved drafts intact.

## 4.2.0 (2026-06-29)

- The setup wizard ends on a boarding pass: your simple terms, free to use with
  an optional one-time license, drawn as a ticket with a plane tracing the route.
- Run the setup tour again any time from the Constly menu.
