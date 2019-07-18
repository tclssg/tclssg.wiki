At the core of Tclssg is its content processing pipeline.  It is called a "pipeline" because the processing steps run in a predefined sequence.  The pipeline starts with reading the input files from `$inputDir/` and ends with writing the output files to `$outputDir/`.  This process has roughly the following steps:

## Initialization

1. The in-memory SQLite 3 database is initialized.
1. The pre-build (`lib/pipeline/0*`) stages of the pipeline run.  If the user gave the `--plugins` flag, `00-load-plugins.tcl` loads the plugins from the input directory and inserts them into the pipeline.
1. The website config is loaded and inserted into the database.  It must match the schema.
1. The rest of the pipeline runs.  Most of the stages are listed below.

## Build pipeline steps

1. Load the data files and presets.
1. Load the page input files.  Extract the page settings from the frontmatter.  If macros are enabled, expand the macros.  Convert the Markdown to HTML.  Insert the Markdown, settings, and HTML into the input table of the database.  Because the conversion of Markdown to HTML is decoupled from the templating, Tclssg can support other markup formats with a plugin.
1. Generate the page/blog post output files.  The page inputs are passed to the document template, which in turn calls the article template.  An output is generated for each individual input page and for each page of the blog index (timeline), which may contain multiple articles.
1. Generate the sitemap, if enabled.
1. Generate the tag pages, which are like the blog index, but only for articles with a specific tag.
1. Generate an RSS feed for the blog index and every tag page.
1. Apply tidy-html5 to the HTML output, if enabled.
1. Copy the static files from `$inputDir/static/` to `$outputDir/`.
1. Write files from the output database table to disk.