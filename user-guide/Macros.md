Macros are expanded in Markdown.  See [[Templating]] for more information.  You need set the [[website setting|website settings]] `macros` to 1 to use the macros below.

# Table of contents

  * [Motivational example: responsive images with Bootstrap](#motivational-example-responsive-images-with-bootstrap)
  * [Standard macros](#standard-macros)
    * [img](#img)
      * [Usage](#usage)
    * [Footnotes](#footnotes)
      * [Usage](#usage-1)

# Motivational example: responsive images with Bootstrap

This subsection describes template commands included with Tclssg that are intended for use in page files.  They solve the problem of responsive images being awkward to include in Markdown and show how page template commands can be useful.

The problem is as follows: Bootstrap allows you to make images responsive (automatically and proportionally scaled to the width of your page) and centered (if they are not wide enough to fill the entire page width) by giving them appropriate classes through the `class` attribute.  However, Markdown doesn't allow you to specify the `class` attribute of an image.  You could do it manually with HTML markup like

    <img src="../images/picture.png" class="img-responsive center-block" alt="Alt text">

but with many images it introduces unnecessary repetition and you have to put in the image path manually.  The following macros allow you to include responsive images in a page with a concise command.

To use this feature first set `macros` to `1`.  Now you can use the command

    <%! img-local picture.png "Alt text" %>`

to include an image from `$inputDir/static/images/` (`$inputDir/static/images/picture.png` in this case).  This command generates the same HTML markup as seen above.

You can also use

    <%! img http://example.com/image.png "Alt text" %>

to make images sourced from anywhere responsive.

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