# MPE Dev Container Template

A template for setting up a Markdown Preview Enhanced environment using a Dev Container, with support for SCSS styling, HTML export, and PDF generation.

*see [Markdown Preview Enhanced docs](https://shd101wyy.github.io/markdown-preview-enhanced/#/)*

## Quick Start

1. When prompted, select **Reopen in Container** (or run `Dev Containers: Reopen in Container` from the command palette). This builds the container and installs all required extensions automatically.

2. Once the container is running, compile the SCSS stylesheet to LESS. Open `.crossnote/style.scss` and either:
   - Press `Ctrl+Alt+S` to trigger the Live Sass Compiler manually, or
   - Open the command palette (`F1`) and run **Live Sass: Compile Current File** while `style.scss` is open

   This generates `.crossnote/style.less`, which is gitignored and must be compiled at least once after a fresh clone.

3. Open a Markdown file in the workspace.

4. Open the Markdown Preview Enhanced panel: right-click the editor and select **Markdown Preview Enhanced: Open Preview to the Side** (or press `Ctrl+K V`). You should see the rendered Markdown with the applied styles in the preview pane.

5. Export the preview to HTML so it can be served in the browser:
   - Right-click the Markdown Preview Enhanced pane
   - Select **Export > HTML > HTML (cdn hosted)**

   This generates the HTML file next to the Markdown source with all assets linked to public CDNs. The HTML export is gitignored and must be regenerated after every change.

6. Open `http://localhost:8080` in your browser (VS Code may show a port-forwarding notification). The Dev Container runs a simple HTTP server on port 8080 that serves the workspace directory.

## Included Extensions

The Dev Container installs the following VS Code extensions:

| Extension | Purpose |
|-----------|---------|
| **Markdown Preview Enhanced** | Renders the Markdown source with full CSS styling, KaTeX math, and HTML export |
| **Live Sass Compiler** | Compiles `.crossnote/style.scss` to `.crossnote/style.less` on demand or on save |

**Live Sass Compiler** does not necessarily start automatically. After a fresh clone, you must trigger compilation at least once (`Ctrl+Alt+S` or via the command palette as described above). Once activated, the extension will recompile on subsequent saves of `style.scss` for the duration of the session. The generated `.less` file is gitignored and will not be present until you compile.

## Exporting to PDF

The full workflow from edit to PDF:

1. **Compile SCSS** — Press `Ctrl+Alt+S` (or command palette > **Live Sass: Compile Current File**) to generate the up-to-date `style.less`.

2. **Export HTML** — Right-click the Markdown Preview Enhanced pane and select **HTML > HTML (cdn hosted)**. This writes the HTML file next to the Markdown source with all assets linked to public CDNs. The HTML export is gitignored and must be regenerated every time you change the template or styles.

3. **Preview in browser** — Open `http://localhost:8080` (the Dev Container forwards this port automatically). The HTML export is self-contained with CDN-hosted assets, so it renders correctly in any browser.

4. **Print to PDF** — In the browser, press `Ctrl+P` / `Cmd+P` and select **Save as PDF** as the destination. Recommended print settings:
   - Margins: None (or Minimum)
   - Scale: 100%
   - Background graphics: Enabled

   The stylesheet includes `print-color-adjust: exact` to preserve colors, and the `.pagebreak` class controls pagination.

## Notes

- The Dev Container setup ensures a consistent environment for editing, previewing, and exporting Markdown documents.
- Any changes to `.crossnote/style.scss` require recompilation to `.crossnote/style.less` before exporting to HTML or PDF.
- The HTML export is self-contained with CDN-hosted assets, making it portable and easy to preview in any browser.
- The PDF output relies on the browser's print functionality, so print settings may need adjustment depending on the browser and operating system.
