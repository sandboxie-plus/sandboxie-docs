# Offline Documentation Browser

Use the built-in browser in Sandboxie Manager to read help without an internet connection. Open **Options > [Global Settings](GlobalSettings.md) > General Config > Documentation** and choose **Built-in documentation browser**. Choose **Ask every time** instead if you want to decide between the browser and the website for each request.

Use **Online documentation source** to choose **Sandboxie-Plus Website** or **GitHub Pages**. **Default** uses the website selected for your build. This choice applies to online help, links you copy from the browser, and online fallback. It leaves your offline language and packages unchanged. Pages and section links can differ between websites. SandMan does not switch websites if a page is missing.

## Check your documentation package

Check the package list for the location of `docs.7z`. This required archive contains English pages and the page index. Place optional archives alongside it, then choose **Reload Documentation Packages**. You do not need to restart SandMan.

| Package | What it adds |
| --- | --- |
| `docs-media.7z` | English images not already included in the main archive. |
| `docs-ja.7z` or `docs-zh-CN.7z` | Japanese or Simplified Chinese pages. |
| `docs-media-ja.7z` or `docs-media-zh-CN.7z` | Images specific to that language, if available. |

In **Global Settings**, choosing a documentation language updates the package list immediately. Select **Apply** to use that language in the browser. Changing the language in the browser takes effect immediately and replaces any pending language choice in Global Settings.

**Automatic** follows the interface language. A missing translation falls back to the English page. Images are resolved separately: the browser looks for images in the language archive and its media package before falling back to English. A language may have no separate media package if all its images match the English originals. In that case, install the English images. Older all-in-one archives with embedded translations and images still work.

Choose **Documentation and metadata** for articles and setting details, **Documentation only** for articles, or **Metadata only** for setting details from `SbieSettings.ini`. Metadata works without an archive. If you want to stay offline, clear **Open online documentation when unavailable locally**.

## Find a page

Press **Ctrl+K** to search. Enter a setting name or a message code such as `SBIE1321`. Use **Ctrl+F** to find text within the current page.

| Search | Result |
| --- | --- |
| `"Port"` | Match the whole word rather than part of another word. |
| `"Block Port"` | Find the words together in that order. |
| `Internet -"Block Port"` | Find Internet but exclude the quoted phrase. |
| `""Program Files""` | Include the quotation marks in the match. |
| `"-autorun"` | Find a literal switch instead of excluding a word. |

Enable **Build search index in background** to search article text as well as titles, headings and setting information. You can use the browser while indexing continues. **Save search index between sessions** stores a cache under `Documentation/SearchCache` in the configuration directory. Turning it off does not delete existing files.

## Follow a control

By default, the Global Settings and Sandbox Options INI editors hide hover tooltips while **Follow Documentation** is enabled and the browser is visible. Minimize or close the browser to see the usual tooltips again. To keep them visible alongside the browser, clear **Hide INI Tooltips While Following Documentation** in **Editor Settings**. This preference leaves **F1** and autocomplete help available.

Enable **Follow Documentation** and hover over a supported control in Sandbox Options or Global Settings. The italic tab title marks a preview. Press **F1** for explicit help. If a control represents several settings, choose a topic from the menu. In supported dropdowns, point to an item or use the arrow keys to preview it without selecting it.

Pause over an empty rule list to see its overview. Background previews pause while changes are pending. You can still point to a specific rule or button.

## Keep your place

Open another tab with **Ctrl+T** to keep the current preview as a regular page. Use **Ctrl+W** to close a tab and **Ctrl+Shift+T** to reopen it. Closing the last tab returns to Home. Press **Ctrl+D** to add or remove a bookmark. Enable **Restore Tabs on Startup** to reopen pages and searches with their reading positions.

Enable **Load Offline Images** to display images included in the package. Right-click an image in the image viewer to close the viewer.
