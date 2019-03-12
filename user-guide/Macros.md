**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

Set the [[website setting|website settings]] `expandMacrosInPages` to 1 to use the macro files below.

# img.tcl

Responsive images.

## Sourcing

    <% interp-source img.tcl %>

## Usage

Include an image from `inputDir/static/images` (`inputDir/static/images/picture.png` in this case):

    <%! img-local picture.png "Alt text" %>`

Include an image from an absolute link:

    <%! img http://example.com/image.png "Alt text" %>


# footnotes.tcl

Footnotes in pages.

## Sourcing

    <% interp-source footnotes.tcl %>

## Usage

Add a footnote (no line breaks):

    <%! footnote {Hi, **World**!} %>

List all footnotes thus far (used at the bottom of the page):

    <%! footnotes %>
