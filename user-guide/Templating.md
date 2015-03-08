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

The page [[Macros]] shows an example of how to use page templating.