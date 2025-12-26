Page settings are set in the front matter (immediately at the top of a page source file) using the Tcl dict syntax. Each page setting alters a parameter for just the page it is set on. To set a page variable for more than one page at the same time, use [[presets]]. Here is an example of a page's settings.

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

There is a shortcut syntax for nested settings. The following are equivalent:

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

In settings that can be true or false (0/1):
  * `1`, `true`, `yes`, and `on` are treated as true;
  * `0`, `false`, `no`, and `off` are treated as false.

# Table of contents

  * [Page settings](#page-settings)
    * [Basic page information](#basic-page-information)
    * [Inserting verbatim HTML content](#inserting-verbatim-html-content)
    * [Output document appearance](#output-document-appearance)
      * [bootstrap](#bootstrap)
      * [navbar](#navbar)
      * [show](#show)
      * [sidebar](#sidebar)
        * [links](#links)
        * [note](#note)
        * [tagCloud](#tagcloud)
    * [Page visibility](#page-visibility)
      * [visibleIn](#visiblein)
    * [Comments](#comments)

# Page settings

All 0/1 settings default to `0` unless noted otherwise. Settings that only apply to blog posts are indicated as such.

## Basic page information

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| `author` | `McPerson` | The name of the author or the person responsible for the page. Will be displayed under the title. |
| `blogPost` | 0/1 | If this is set to 1, the page will be a blog post. It will show in the blog post list. |
| `copyright` | `{Copyright © $year You. See our <a href="$root/privacy.html">privacy policy</a>.}` | A copyright line to display in the footer. HTML is allowed in the copyright notice, and the following variables are recognized and substituted: `$root` for the relative path to the website root and `$year` for the current year. |
| `charset` | `utf-8` | Sets the value `foo` in the `<meta charset="foo">` HTML tag. |
| `date` | `2014`, `2014/06/23`, `2014-06-23`, `2014-06-23 14:35`, `2014-06-23 14:35:01` | Blog posts are sorted by the `date` field. The date must be in an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)-like format of year-month-day-hour-minute-second. Dashes, spaces, colons, slashes, dots and `T` are all treated the same for sorting, so `2014-06-23T14:35:01` is equivalent to `2014 06 23 14 35 01`. |
| `description` | `{This is the main page of my website.}` | The content of the `<meta name="description">` tag. You should **not** set this to the same value for multiple pages; see Matt Cutts [on the matter](https://www.youtube.com/watch?v=W4gr88oHb-k). |
| `imagePath` | `/images` | An absolute path to the image directory. Used by the `[img-local]` macro. |
| `modified` | same as `date` | Used to indicate when the content was last changed. Not used for sorting. |
| `{more markup}` | `{(<a href="$link">$text</a>)}` | Blog posts only. What appears at the end of the teaser (the content before `<!-- more -->`) on index and tag pages; `$link` is replaced with a link to the full blog post and `$text` with the value of `{more text}`. |
| `{more text}` | `read more`, `...` | The human-readable customizable text for the "more" link. |
| `presets` | `{}`, `blog`, `foo bar baz` | The list of [[presets]] to apply to the page. |
| `tags` | `{tag1 tag2 {tag three with multiple words} {tag four} tag-five}` | Blog posts only. Blog post tags for categorization. Each tag will link to its respective tag page. Tags are considered distinct if they have different _slugs_. The slug is the result of translating text to lower case and replacing spaces and punctuation with dashes. For example, the slug for `  HeLlO,   wOrLd! ` is `hello-world`. Tag page filenames are determined by the tag slug. The slug is returned by `::tclssg::utils::slugify`; see [[Template API]]. |
| `{timezone date}` | `UTC`, `{}` | If set and not empty, this value is used when scanning the page's `date` and `modified` when they don't contain a time zone themselves. It is also used to add a time zone to the attribute `datetime` of the `<time>` tags for `date` and `modified`. |
| `{timezone show}` | 0/1 | Whether to show `{timezone text}`. |
| `{timezone text}` | `{}`, `Coordinated Universal Time` | A human-readable name of the time zone. |
| `title` | `{Some title}` | The title of the individual page. By default, it goes in the `<title>` tag and the article header at the top of the page. It is also used as the text for sidebar links to the page. |
| `websiteTitle` | `{My Awesome Website}` | The text that is displayed in the navbar at the top of every page (Bootstrap's `navbar-brand`) and appended to the `<title>` tag of every page's HTML output. For this example value, the `<title>` of a page will say "Hello! &#124; My Awesome Website" if its `title` is `Hello!`. |

## Inserting verbatim HTML content

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `{head top}` | `<link rel="stylesheet" href="/page-specific.css">` | |
| `{head bottom}` | `<style>...</style>` | |
| `{body top}` | `<b>Hello!</b>` | |
| `{body bottom}` | `<b>Hello!</b>` | |
| `{article bottom}` | `<b>Hello!</b>` | |
| `{article bottom}` | `<b>Hello!</b>` | |

These settings allow you to insert custom HTML after the tag `<head>`, before the tag `</head>`, after `<body>`, etc.

## Output document appearance 

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `customCSS` | `/css/tclssg.css`, `/css/tclssg.css http://example.com/another-file.css` | A list of zero or more CSS files to include. The paths are relative to the `outputDir` root. |
| `favicon` | `favicon.ico` | [Favicon](https://en.wikipedia.org/wiki/Favicon) filename and path relative to `outputDir`. |
| `locale` | `en_US` | The page's language. The value of `locale` may be used to internationalize small bits of text like "page #5" in templates. |

### `bootstrap`

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| `theme` | `/css/my-bootstrap-theme.min.css` | The path to the Bootstrap theme to use relative to the `outputDir` root. See [[Using a custom Bootstrap theme]]. |
| `version` | `3` | Currently must be `3`. |
| `contentColumns` | `8` | How many out of Bootstrap's twelve columns are given to the main content (page or blog post text) when the sidebar is displayed side by side with it. Defaults to 8. |
| `gridClassPrefix` | `col-md-` | See Bootstrap 3 [grid options](https://getbootstrap.com/docs/3.4/css/#grid-options). Can be `col-xs-`, `col-sm-`, `col-md-` (the default) or `col-lg-`. |

### `navbar`

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `brand` | `{}` | When not empty, replaces the value of the website config setting `websiteTitle` in Bootstrap's `.navbar-brand` link. |
| `items` | `{ Home / Blog /blog/ Contact /contact.html}`  | The list of items to display in the navbar at the top of the page. The format of the list is `{LinkText LinkHref LinkText LinkHref...}`. |

### `sidebar`

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `position` | `left`, `right` | On which side of the content to place the sidebar. |

#### `links`

Blog posts only.

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `enable` | 0/1 | True by default. Show the list of other blog posts with links to them in the sidebar on the present page. |
| `max` | 50 | The maximum number of links to show. |

#### `note`

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `content` | `{<h3>About</h3> This is my blog.}` | The content of the sidebar note in HTML. The note is displayed in a box to the right of the content. On blog posts, its content is placed above the sidebar links and the tag cloud. |
| `enable` | 0/1 | True by default. Show the sidebar note. |

#### `tagCloud`

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `enable` | 0/1 | True by default. Show the list of all tags with links to the appropriate tag pages. |
| `hide` | `foo`, `category:tech category:entertainment` | A list of tags not to show in the tag cloud. |
| `max`, `maxTags` | 50 | The maximum number of tags to show. |
| `sortBy` | `frequency`, `name` | Determines the order in which tags are displayed in the tag cloud. Currently there are two possible settings: `frequency` (most often used tags first) and `name` (default; sort tags alphabetically by the name of the tag itself). |

### `show`

These settings default to `1`.

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `articleTitle` | 0/1 | Display the value of `title` at the top of the page. |
| `author` | 0/1 | Show the page author at the top of the page. |
| `date` | 0/1 | Show the page date and the last modification date if present. |
| `footer` | 0/1 | Enable the "Powered by" footer. The copyright notice, if enabled, is still shown regardless. |
| `modifiedDate` | 0/1 | Show the last modification date. |
| `postTags` | 0/1 | Blog posts only. Show the tag list at the bottom of the post. |
| `title` | 0/1 | Put the value of `title` in the `<title>` tag and display it at the top of the page. If set to false, the page title will only be used for sidebar links to the page. |

## Page visibility

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `draft` | 0/1 | Do not process the page. Useful for keeping drafts in the same directory as published pages. |

### `visibleIn`

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `collections` | 0/1 | Do not list the page or the blog post in the sitemap. Do not include the content of the blog post in article collections, namely the tag pages and the blog index, as well as sidebar links. This can be used as an alternative to the setting `draft` for unfinished pages you can show to others by providing them with direct links. |
| `sidebarLinks` | 0/1 | Unlist the post from other posts' sidebar links. Useful for post drafts you may want to share with others through a direct link but don't want any reader of your blog to see otherwise. |

## Comments

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `enable` | 0/1 | |
| `engine` | `none`, `disqus` | Selects what comment engine (external software or service for blog comments) to use on your website's pages. `engine` can be either `none` or `disqus`. |
| `{disqus shortname}` | For Disqus, the value of `disqusShortname` specifies your [shortname](https://help.disqus.com/customer/portal/articles/466208-what-s-a-shortname-), which identifies you to the service. |
