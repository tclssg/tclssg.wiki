**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

The default layout of the input directory is as follows:

    .
    ├── pages <-- Markdown files from which HTML is generated.
    │   ├── blog <-- Blog posts.
    │   │   └── index.md <-- Blog index page with the tag list and blog posts
    │   │                    in a chronological order.
    │   └── index.md <-- Website index page.
    ├── static <-- Files copied verbatim to the output directory.
    │   └── images <-- The default location for image files.
    ├── templates <-- The website's layout templates (HTML + Tcl).
    │   ├── common.tcl
    │   ├── ...
    │   ├── article.thtml
    │   └── bootstrap.thtml
    └── website.conf <-- The configuration file.

Once you've initialized your website project with `init` you can customize it by specifying general and per-page settings. Specify its general settings in `website.conf` and the per-page settings in the individual page files. Those are two different categories of settings but defaults for page settings can be set in `website.conf` (look for `pageSettings` below).
