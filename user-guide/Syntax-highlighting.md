# Option 1: In-browser with JavaScript

The following is a way to add syntax highlighting in code blocks to a website generated with Tclssg, [courtesy @mpcjanssen](https://github.com/tclssg/tclssg/issues/58#issuecomment-648117862).

> With the commit adding code blocks with language classes to the markdown parser, adding code highlighting using highlightjs is trivial.
>
> Download highlighjs with the required languages from https://highlightjs.org/download/.
> Extract the highlightjs bundle in the /static/vendor directory of the website.
> Add the required css and js includes to the html headers.
> For each applicable preset in /presets at the following stanza:
>
> ```
> {head top} {
> <link rel="stylesheet" href="/vendor/highlightjs/styles/github.css">
> <script src="/vendor/highlightjs/highlight.pack.js"></script>
> <script>hljs.initHighlightingOnLoad();</script>
> }
> ```
>
>You can replace github with any supported style.

# Option 2: Build-time via Pygments

A [Tclssg plugin](https://github.com/mpcjanssen/mpcjanssen.nl/blob/master/website/plugins/10-pygments.tcl) adds a macro that shells out to `pygmentize`, the command line interface to [Pygments](https://pygments.org/), to apply syntax highlighting at build time.  You will need to include a Pygments stylesheet.