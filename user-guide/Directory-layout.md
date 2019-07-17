**This page covers version 2.0 of Tclssg.  See an earlier revision for version 1.0.**

The layout of the input directory is as follows:

```none
.
├── blog <-- Blog posts go here.
│   ├── index.md 
│   └── tags
│       └── tag.md
├── data <-- Data files (JSON, CSV, etc.) that your page macros can use
│            to, e.g., generate tables.
├── index.md <-- Website index page.
├── output <-- What that you deploy to your web server.
├── plugins <-- Tcl code for the custom build plugins.
├── presets <-- Canned page settings.
│   ├── blog
│   └── default
├── static <-- Files copied verbatim to the output directory.
│   ├── images <-- The default location for image files.
│   └── vendor
│       └── bootstrap <-- A vendored copy of Bootstrap.
├── templates <-- The website's custom layout templates (HTML + Tcl).
└── website.conf <-- The configuration file.
```