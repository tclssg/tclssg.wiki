**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

The process is roughly like this:

1. The website config is loaded and processed.
2. Page variables are extracted from the page's frontmatter and put into the in-memory SQLite DB. It should be emphasized that they are not normal Tcl variables but rather row in a DB table.
3. Macros are expanded in the Markdown content (if enabled).
4. Markdown is converted to HTML.
5. The article template is applied.
6. Document template is applied.
