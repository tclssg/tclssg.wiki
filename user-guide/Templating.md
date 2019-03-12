**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

Templating involves including one of the following constructs in your markup. You can use templates in HTML in templates or in Markdown in page files when `expandMacrosInPages` is enabled.

### 1. `<% raw code %>`

Wraps code around content. This is typically used for loops.

#### Examples
##### In template files (HTML)

    <ul>
    <% foreach city $cities { %>
        <li><%= $city %></li>
    <% } %>
    </ul>

##### In a page file (Markdown)

Using this requires setting `expandMacrosInPages` to `1` in `website.conf`.

    <% foreach city $cities { %>
    * <%= $city %>
    <% } %>

### 2. `<%= expression>`

Inserts the value of an expression (including an expression consisting of just a single variable like `$city`) in the output.

#### Examples

* `<%= $content %>`

* `<%= 1 + 2 %>`

### 3. `<%! command %>`.

Inserts the return value of a single command in the output.

#### Examples

* `<title><%! format-html-title %></title>`

### Page template example: responsive images with Bootstrap

This subsection describes template commands included with Tclssg that are intended for use in page files. They solve the problem of responsive images being awkward to include in Markdown and show how page template commands can be useful.

The problem is as follows: Bootstrap allows you to make images responsive (automatically and proportionally scaled to the width of your page) and centered (if they are not wide enough to fill the entire page width) by giving them appropriate classes through the `class` attribute, however, Markdown doesn't allow you to specify the `class` attribute of an image. You could do it manually with HTML markup like

    <img src="../images/picture.png" class="img-responsive center-block" alt="Alt text">

but with many images it introduces unnecessary repetition and you have to put in the image path manually. The following macros allow you to include responsive images in a page with a concise command.

To use this feature first set `expandMacrosInPages` to `1` and put `<% interp-source img.tcl %>` after the frontmatter in the file where you intend to use responsive images:

    {
        title {Hello!}
    }
    <% interp-source img.tcl %>

Now you can use the command

    <%! img-local picture.png "Alt text" %>`

to include an image from `inputDir/static/images` (`inputDir/static/images/picture.png` in this case). This command generates the same HTML markup as seen above.

You can also use

    <%! img http://example.com/image.png "Alt text" %>

to make images sourced from anywhere responsive.

See [[Macros]] for more example of what you can do with macros in pages.
