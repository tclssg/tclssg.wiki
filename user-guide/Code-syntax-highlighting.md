On its own, Tclssg does not apply syntax highlighting to the code blocks on your website.  You have at least two options if you want it.

# Option 1: In-browser with JavaScript

The following instructions are derived from a [comment by @mpcjanssen](https://github.com/tclssg/tclssg/issues/58#issuecomment-648117862).

With Tclssg 2.1 or later adding syntax highlighting using [highlight.js](https://highlightjs.org/) is trivial.

1. Download highlight.js with the required languages from https://highlightjs.org/download/.
2. Extract the highlight.js bundle to the `/static/vendor` directory of the website project.
3. Add the required CSS and JS includes to the HTML headers.  For each applicable preset in `/presets` add the following stanza:

```
{head top} {
<link rel="stylesheet" href="/vendor/highlightjs/styles/github.css">
<script src="/vendor/highlightjs/highlight.pack.js"></script>
<script>hljs.initHighlightingOnLoad();</script>
}
```

You can replace `github` with any supported style.

# Option 2: Build-time via Pygments

A [Tclssg plugin](https://github.com/mpcjanssen/mpcjanssen.nl/blob/master/website/plugins/10-pygments.tcl) adds a macro that shells out to `pygmentize`, the command line interface to [Pygments](https://pygments.org/), to apply syntax highlighting at build time.  You will need to include a Pygments stylesheet.