The following settings are specified in the file `website.conf` in `inputDir` and affect all pages. See the [[Page settings]] for the syntax. Like page settings, all 0/1 website settings default to `0`.

# Table of contents

  * [Simple value settings](#simple-value-settings)
  * [Settings with subsettings](#settings-with-subsettings)
    * [deployCopy](#deploycopy)
    * [deployCustom](#deploycustom)
    * [deployFTP](#deployftp)
    * [feeds](#feeds)
    * [markdown](#markdown)
    * [rss](#rss)
    * [server](#server)
    * [sitemap](#sitemap)
    * [tidy](#tidy)

# Website settings

## Simple value settings

These are the settings that take a single value.

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `url` | `http://example.com/` | The base URL of your static website. It is used for sitemap generation and absolute links such as those in the RSS feed or canonical URLs. The trailing slash is mandatory. |
| `outputDir` | `../output`, `/var/www/` | The destination directory under which HTML output is produced if no `outputDir` is given in the command line arguments. Relative paths are interpreted as relative to `inputDir`. For example, if `outputDir` is set to `../output` and you run Tclssg with the command line arguments `build myproject/input`, the effective output directory will be `myproject/output`. |
| `blogPostsPerFile` | 10 | The maximum number of blog posts to put on one collection page (i.e., one blog index page or tag page HTML file). If there are more, the collection is split into multiple pages. |
| `macros` | 0/1 | Whether template macros are allowed in pages. If set to a false value, macro code in a page will be treated as Markdown text just like the rest of the page. |
| `prettyURLs` | 0/1 | Generate URLs like http://example.com/blog/first-post/ and http://example.com/blog/tags/foo/ instead of http://example.com/blog/first-post.html and http://example.com/blog/tags/foo.html respectively. |

## Settings with subsettings

The following settings are themselves Tcl dictionaries and may contain multiple keys and values. In this section, the subheaders are the setting names, while the tables list the possible keys for each dictionary.

### deployCopy

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `path` | `/var/www/` | Sets the location to copy the output to when the command `deploy-copy` is run. |

### deployCustom

See [[the corresponding page|Using-deployCustom]].

### deployFTP

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `server` | `ftp.hosting.example.net` | |
| `port` | 21 | |
| `user` | `user` | |
| `password` | `{long password}` | |
| `path` | `htdocs` | |

The FTP deployment settings: the hostname and port of the server to upload the static website to, the FTP username and password, and the destination path on the server. The port is optional and defaults to 21, but all other settings are mandatory. The password is not shown in Tclssg's logs.

### feeds

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `formats` | `rss`, `json rss twtxt` | Choose which types of feeds to generate for the website's blog. The value may contain any combination out of `rss` ([RSS](https://en.wikipedia.org/wiki/RSS)), `json` ([JSON Feed](https://jsonfeed.org/version/1.1)), and `twtxt` (https://twtxt.readthedocs.io/en/latest/user/twtxtfile.html#format-specification). Leave empty to disable feeds. |
| `description` | `{This is my blog's RSS feed. New posts every week.}` | The description of the feed for RSS and JSON Feed. |
| `posts` | 10 | The number of the most recent posts to put in feeds. |
| `tagFeeds` | 0/1 | Whether to generate a separate feed for each tag. |

### markdown

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `converter` | `{}`, `cmark` | The name of the command that converts Markdown to HTML. Leave blank to use the default built-in converter. |
| `tabs` | 0/1 | Whether to preserve tabs when converting Markdown to HTML. Nonstandard, but useful for code. |

### rss

These settings are deprecated. Use [`feeds`](#feeds).

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `enable` | 0/1 | Generate a [RSS feed](https://en.wikipedia.org/wiki/RSS) for the static website. This will create the file `rss.xml` (of `rssFeedFilename`) in `outputDir` with the posts as the first HTML file of the index page. |
| `feedDescription` | `{This is my blog's RSS feed. New posts every week.}` | The `<description>` tag content in the RSS feed. |
| `tagFeeds` | 0/1 | In addition to the main feed, generate a separate RSS feed for each tag. |

### server

| Setting name | Example value(s) | Description |
|--------------|------------------|-------------|
| `host` | `localhost` | The development HTTP server host to bind to. |
| `port` | `8080` | The development HTTP server port. |

### sitemap

| Setting name | Example value(s) | Description |
|--------------|-----------------|-------------|
| `enable` | 0/1 | Generate a [sitemap](https://en.wikipedia.org/wiki/Site_map) for the static website. This will create the file `sitemap.xml` in `outputDir` listing all the pages of the static website except those that are explicitly hidden from collections (see the page setting `{visibleIn collections}`). |

### tidy

| Setting name | Example value(s) | Description |
|--------------|-----------------|-------------|
| `enable` | 0/1 | Whether to pass HTML output through tidy-html5. |
| `options` | `--drop-empty-elements 1 --tidy-mark 0` | The command line arguments to tidy-html5. |
| `path` | `tidy`, `/usr/local/bin/tidy` | The path to the tidy-html5 executable. |
