**WIP**

Page settings are set in the front matter (immediately at the top of a page source file) using the Tcl dict syntax.  Each page setting alters a parameter for just the page it is set on.  To set a page variable for more than one page at the same time use [[presets]].  Here is an example of a page's settings.

```none
{
    # Comment the first.
    keyOne value # Another comment.
    keyTwo {A value with spaces.}
    keyThree {
        nestedKey nestedKey'sValue
    }
}
Lorem ipsum... (The rest of the page content follows.)
```

Values can be quoted with braces (`{value}`) or double quotes (`"value"`).

There is a shortcut syntax for nested settings.  The following are equivalent:

```none
foo {
    bar {
        baz 5
    }
    qux 42
}
```

```none
{foo bar baz} 5 
{foo qux} 42
```

### Basic page information

The following settings have an effect on **any page** they are set on.

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| title | `{Some title}` | The title of the individual page. By default it goes in the `<title>` tag and the article header at the top of the page. It is also used as the text for sidebar links to the page. |
| date | `2014`, `2014/06/23`, `2014-06-23`, `2014-06-23 14:35`, `2014-06-23 14:35:01` | Blog posts are sorted on the `date` field. The date must be in an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)-like format of year-month-day-hour-minute-second. Dashes, spaces, colons, slashes, dots and `T` are all treated the same for sorting, so `2014-06-23T14:35:01` is equivalent to `2014 06 23 14 35 01`. |
| `updated` or `modified` or `modifiedDate` | same as `date` | Used to indicate when the content was last changed since the date in the `date` setting. Not used for sorting. |
| author | `McPerson` | The name of the author or the person responsible for the page. Will be displayed under the title. |
| description | `{This is the main page of my website.}` | The content of the `<meta name="description">` tag. You should **not** set this one to the same value for multiple pages; see Matt Cutts [on the matter](https://www.youtube.com/watch?v=W4gr88oHb-k). |
| `blog` or `blogPost` | 0/1 | If this is set to 1 the page will be a blog post. It will show in the blog post list. |

### Output document

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| bootstrapTheme | `$rootDirPath/css/bootstrap-theme.min.css` | The path to the main Bootstrap theme to use. Understands `$rootDirPath`. See also: [[Using a custom Bootstrap theme]]. |
| customCss | `$rootDirPath/css/tclssg.css`, `{$rootDirPath/space station/default.css}`, `$rootDirPath/css/tclssg.css {http://example.com/another.css}` | A list of zero or more CSS files to include. Items with spaces must be enclosed in `{}` even if the list just one item long. Each item understands `$rootDirPath`. |
| gridClassPrefix | `col-md-` | See Bootstrap [grid options](http://getbootstrap.com/css/#grid-options). Can be `col-xs-`, `col-sm-`, `col-md-` (the default) or `col-lg-`. |
| contentColumns | 8 | How many out of Bootstrap's twelve columns are given to the main content (page or blog post text) when the sidebar is displayed side by side with it. Defaults to 8. |
| sidebarPosition | `left`, `right` | On which side of the content to place the sidebar. |
| navbarBrand | `{}` | Replaces the `websiteTitle` in Bootstrap `.navbar-brand` link if not empty. Understands `$rootDirPath`. |
| navbarItems | `{ Home $indexLink Blog $blogIndexLink Contact {$rootDirPath/contact.html}`  |  The list of items to display in the navbar at the top of the page. The format of the list is `{LinkText LinkHref LinkText LinkHref...}` where LinkHref is treated like an expression inside the template. |
| sidebarNote | `{<h3>About</h3> This is my blog.}` | The content of the sidebar note in HTML. The note is displayed in a box to the right of the content. On blog posts its content is placed above the sidebar links and the tag cloud. |
| locale | `en_US` | The page's language. The value of `locale` is used to internationalize small bits of text like "page #5" used in templates. Translations of each message to a given locale can be defined by copying the file `skeleton/templates/messages.tcl` to `templates/messages.tcl` in your `inputDir` and adding the translations there. |
| favicon | `favicon.ico` | [Favicon](https://en.wikipedia.org/wiki/Favicon) filename and path relative to `outputDir`. |
| head | `{ top {} bottom {<link rel="stylesheet" href="./page-specific.css">} }` | The HTML to prepend/append to `<head>`. |
| body | `{ top {<script>[...]</script>">} bottom {} }` | The HTML to prepend/append to `<body>`. |
| article | `{ top {} bottom {} }` | The HTML to prepend/append to `<article>`. |
| pagePrelude | `{<% interp-source img.tcl %>}` | The content (normally macros) to prepend to each page's content before the macro expansion stage if macro expansion is enabled. This is not very useful in the pages themselves and is intended to be set in `pageSettings` or `blogPostSettings` in `website.conf`. Example use would be to include `img.tcl` on all pages. Only use this setting if you know what you are doing. |

### Hiding elements

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| draft | 0/1 | Do not process the page. Useful for keeping drafts in the same directory as published pages. |
| hideUserComments | 0/1 | Do not display comments on this current page. |
| hideTitle | 0/1 | Do not put the value of `title` in the `<title>` tag and do not display it at the top of the page. The page title will then only be used for sidebar links to the page. |
| hideArticleTitle | 0/1 | Do not display the value of `title` at the top of the page. |
| hideDate | 0/1 | Do not show the page date or the last modification date. |
| hideModifiedDate | 0/1 | Do not show the last modification date. |
| hideAuthor | 0/1 | Do not show the page author. |
| `hideFromCollections` or simply `hide` | 0/1 | Do not list the page or the blog post in the sitemap. Do not include the content of the blog post in article collections, namely the tag pages and the blog index, as well as sidebar links. This can be used as an alternative to the setting `draft` for unfinished pages you can show to others by providing them with direct links. |
| hideSidebarNote | 0/1 | Don't show the sidebar note on the present page. |
| hideFooter | 0/1 | Disable the "Powered by" footer. The copyright notice, if enabled, is still displayed. |

These settings only affect **blog posts**:

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| tags | `{tag1 tag2 {tag three with multiple words} {tag four} tag-five}` | Blog post tags for categorization. Each tag will link to its respective tag page. |
| moreText | `{(<a href="$link">read on</a>)}` | What appears at the end of the teaser (the content before `<!-- more -->`) on the blog index page; `$link` in `moreText` is replaced with a link to the full blog post. moreText is set to `(...)` (without a link to the page) by default. |
| hideFromSidebarLinks | 0/1 | Unlists the post from other posts' sidebar links. Useful for post drafts you may want to share with others through a direct link but don't want any reader of your blog to see otherwise. |
| hideSidebarLinks | 0/1 | Don't show the list of other blog posts with links to them in the sidebar on the present page. |
| hidePostTags | 0/1 | Don't show whatever tags the present blog post has. |
| hideSidebarTagCloud | 0/1 | Don't show the list of all tags with links to the appropriate tag pages. |

All 0/1 settings default to `0`.
