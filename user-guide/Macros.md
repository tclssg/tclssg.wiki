Macros are expanded in Markdown.  See [[Templating]] for more information.  You need set the [[website setting|website settings]] `macros` to 1 to use the macros below.

# Standard macros

## img

Responsive images.

### Usage

Include an image from `imagePath` (a fixed path set in the website config; `/images` by default).

    <%! img-local picture.png "Alt text" %>`

Include an image from a URL:

    <%! img http://example.com/image.png "Alt text" %>

## Footnotes

Footnotes in pages.

### Usage

Add a footnote (no line breaks):

    <%! footnote {Hi, **World**!} %>

List all footnotes thus far (used at the bottom of the page):

    <%! footnotes %>