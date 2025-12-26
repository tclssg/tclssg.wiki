This guide is intended for developers who want to contribute to Tclssg or understand its internal workings.

## Architecture overview

Tclssg is built as a modular pipeline. The main entry point is `ssg.tcl`.

- CLI (`lib/cli/`): handles command-line arguments and high-level logic for commands like `init`, `build`, and `serve`
- Database (`lib/db/`): an in-memory SQLite 3 database that acts as the central repository for all data during a build. It stores configuration, input files (Markdown, data), intermediate "cooked" HTML, and the final output file list.
- Pipeline (`lib/pipeline/`): a series of stages executed in sequence. Stages are numbered (e.g., `00-load-plugins.tcl`, `20-load-markdown.tcl`) to ensure correct ordering.
- Templates (`lib/templates/`): Tcl code for rendering HTML. Templates are executed in a `::safe` interpreter for security.
- Converters (`lib/converters/`): handles the transformation of markup (Markdown) to HTML

### See also

- [[How Tclssg processes content]]

## Code conventions

As noted in `ssg.tcl`, the project follows these conventions:

- Indentation: use spaces only
- Line width: keep code under 80 characters where possible
- Naming:
  - Procedures: `names-like-this`
  - Variables: `namesLikeThis`
  - Procs ending in `!` modify a variable passed by name (e.g., `unqueue!`)
  - Procs ending in `?` return a boolean value (e.g., `blog-post?`)

## Database schema

The database is initialized in `lib/db/db.tcl`. Key tables include:

- `input`: stores raw content and metadata for source files
- `settings`: stores page-specific settings extracted from frontmatter
- `tags`: maps input files to slugs and human-readable tags
- `output`: stores the final content to be written to disk

## Development workflow

### Testing

Run the test suite with the following command:

```sh
tclsh tests.tcl
```

### Debugging

You can enable the debugger to save intermediate build data to disk using the `--debug` option with the `build` command. This will populate the `debug/` directory with frontmatter and content at various stages of the pipeline.

```sh
tclsh ssg.tcl build --debug input/ output/
```
