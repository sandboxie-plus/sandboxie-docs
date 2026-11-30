# Validation

Read only the checks applicable to the task. A checker proves only what it
inspected: distinguish pending Markdown, rendered-site, external-link, and runtime
verification. These instructions do not authorize builds or tool installation.
Paths and commands below are relative to the docs checkout root.

## Validation: match the check to the claim

- **Pending Markdown:** Read the changed and new files themselves. Check fences,
  footnotes, relative links, images, incoming fragments, and touched indexes.
  Confirm each new localized page has its corresponding substantive English source.
  Confirm old targets still resolve in affected locales using the actual localized
  files and fallback rules, including explicit aliases. A Markdown check is not
  a rendered check; when rendering is authorized, check both URL layouts below.
- **Simplified Chinese terminology:** `tools/check_zh_terms.py --base <base> --head <head>`
  checks added lines between committed revisions (merge base to
  head), including code blocks and quotations. For pending work, inspect added
  lines and new files directly against `tools/README.md`; a clean committed
  range is not a pass for those edits. Never commit just to run the checker.
  Exit `0` can include warnings, exit `1` reports terminology errors, and exit
  `2` means the check could not be completed.
- **Rendering, only when authorized and already equipped:** Follow the exact
  commands in `tools/README.md`: `tools/prepare_docs.py` into a **new directory
  outside the checkout**, then `tools/build_docs.ps1` for both directory and flat
  `.html` outputs, then `tools/check_site_links.py` against that rendered site.
  The latter checks article links, images and fragments, not menus or external
  URLs. Inspect affected navigation separately; Lychee is the separate external
  link check. MkDocs is optional, and a generic MkDocs build is not this pipeline.
  `tools/test_*.py` tests the tooling, not the content of an edited page.
