The following settings are specified in the file `website.conf` in `inputDir` and affect all pages. The format of `website.conf` is as follows:

    settingNameOne short_value
    settingNameTwo {A value with spaces.}

Values can be quoted with braces (`{value}`) or double quotes (`"value"`).

# Simple value settings

Those are the settings that take a single value.

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| websiteTitle | `{My Awesome Website}` | The text that is displayed in the navbar at the top of every page (Bootstrap's `navbar-brand`) as well as appended to the `<title>` tag of every page's HTML output. For this example value the `<title>` tag of a page will say "Hello! &#124; My Awesome Website" if its `title` is `{Hello!}` .  |
| url | `{http://example.com/}` | The base URL of your static website. It is used for sitemap generation and absolute links such as those in the RSS feed or canonical URLs. The trailing slash is mandatory. |
| outputDir | `../output`, `/var/www/` | The destination directory under which HTML output is produced if no `outputDir` is given in the command line arguments. Relative paths are interpreted as relative to `inputDir`, so, for example, if `outputDir` is set to `../output` and you run Tclssg with the command line arguments `build myproject/input` the effective output directory will be `myproject/output`. |
| debugDir | `website/debug` | Where to save the intermediate results of content processing when the `build` command (see [[Usage]]) is run with the option `--debug`. |
| articleTemplateFilename | `article.thtml` | Sets the file name of the desired article template file, which determines what goes between the `<article>...</article>` tags for each page. If no value for this setting is specified then the value `article.thtml` is used. Tclssg looks for the article template file in `inputDir/templates` first then in the `templates` subdirectory of the project skeleton.  |
| documentTemplateFilename | `article.thtml` | Sets the file name of the desired document template file, which determines the HTML document structure of the output (expect for what goes between the `<article>...</article>` tags). If no value for this setting is specified then the value `bootstrap.thtml` is used. Tclssg looks for the page template file in `inputDir/templates` first then in the `templates` subdirectory of the project skeleton. |
| charset | `utf-8` | The pages' character set. |
| indexPage | `{index.md}` | The index page. |
| blogIndexPage | `{blog/index.md}` | The page that will contain your blog posts in a chronological order. If your blog index is `blog/index.md` the processed content of `blog/index.md` is prepended to each HTML page of the output and its settings will be used for the page settings. |
| tagPage | `{blog/tags/tag.md}` | The page to use as a basis when creating tag pages. If your `tagPage` is set to `blog/tag.md` the processed content of `blog/tag.md` is prepended to each HTML page of every tag page created and its settings will be used for the page settings. |
| blogPostsPerFile | 10 | The maximum number of the blog posts that can be placed on one collection page (i.e., in one HTML file of the blog index page or a tag page). |
| sortTagsBy | `frequency`, `name` | Determines the order in which tags get displayed in the tag cloud. Currently there are two possible settings: `frequency` (most often used tags first) and `name` (default; sort tags alphabetically by the name of the tag itself). |
| maxTagCloudTags | `10`, `-1`, `inf` | How many tags to list in the sidebar. This is intended to be used with `sortTagsBy` set to `frequency` to only display the most common tags when you have a lot of them. Negative numbers or a non-number indicate no limit. |
| maxSidebarLinks | `10`, `-1`, `inf` | How many of the most recent posts to link to in the sidebar. Negative numbers or a non-number indicate no limit. |
| expandMacrosInPages | 0/1 | Whether template macros are allowed in pages. If set to `0` macro code in a page will be treated as Markdown text just like the rest of the page. |
| copyright | `{Copyright © $year You. See our <a href="$rootDirPath/privacy.html">privacy policy</a>.}` | A copyright line to display in the footer. HTML is allowed on the copyright notice and the following settings are recognized and substituted: `$rootDirPath` for the relative path to the website root and `$year` for the current year. |
| timezone | `:UTC`, `{}` | The time zone that applies to the dates on blog pages. Leave empty to use your computer's the local time zone. |
| prettyUrls | 0/1 | Generate URLs like http://example.com/blog/post-1/ and http://example.com/blog/tags/foo/ instead of http://example.com/blog/post-1.html and http://example.com/blog/tags/foo.html respectively. Note: additional steps need to be taken if you enable this setting on a website with more than a couple hundred blog posts. Due to how Tclssg handles [[caching]] of relative URLs enabling this setting will lower your performance if you use relative links and do not limit the number of sidebar links and tag cloud tags on each blog post. Set both `maxSidebarLinks` and `maxTagCloudTags` to a finite, small number (≤50) and the effect on performance will be minimal. Alternatively, set `absoluteLinks` to 1. |
| absoluteLinks | 0/1 | Generate absolute rather than relative links. Note that this will prevent you from browsing the output over _file://_ to preview it. |

# Settings with subsettings

The following settings are themselves Tcl dictionaries and may contain multiple keys and values. In this section the subheaders are the setting names while the tables list the possible keys for each dictionary.

## blogPostSettings 

Example: `{ hideSidebarNote 1 title {Untitled post} }`.

The default values for [[page settings]] on blog posts. The default values set here override those in `pageSettings`.

## comments

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| engine | `none`, `disqus` | Selects what comment engine (external software or service for blog comments) to use on your websites pages ( expect those that have `hideUserComments` set to `1`). `engine` can be either `none` or `disqus`. |
| disqusShortname | For Disqus the value of `disqusShortname` specifies your [shortname](https://help.disqus.com/customer/portal/articles/466208-what-s-a-shortname-), which identifies you to the service. |


## deployCopy

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| path | `/var/www/` | Sets the location to copy the output to when the command `deploy-copy` is run. |

## deployCustom

See [[the corresponding page|Using-deployCustom]].

## deployFtp 

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| server | `ftp.hosting.example.net` | |
| port | 21 | |
| password | `{long password}` | 
| path | `htdocs` | |

FTP deployment settings: the hostname and port of the server to upload the static website to, the FTP user name and password and the destination path on the server. The port is optional and defaults to 21 but all the other settings are mandatory. The password is not shown in Tclssg's logs.

## rss

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| enable | 0/1 | Generate a [RSS feed](https://en.wikipedia.org/wiki/RSS) for the static website. This will create the file `rss.xml` (of `rssFeedFilename`) in `outputDir` with the posts as the first HTML file of the index page. |
| feedFilename | `rss.xml` | Filename of the main RSS feed file. |
| feedDescription | `{This is my blog's RSS feed. New posts every week.}` | The `<description>` tag content in the RSS feed. |
| tagFeeds | 0/1 | In addition to the main feed generate a separate RSS feed for each tag. |
| articleTemplateFilename | `rss-article.txml` | |
| documentTemplateFilename | `rss-feed.txml` | |

## pageSettings

Example: `{ title {Untitled page} }`.

The default values for [[page settings]]. If a page (either a regular page or a blog post) does not set a page settings Tclssg will look for that setting's value in `pageSettings` before falling back on a built-in default. If it does set some settings then its value overrides the one in `pageVariables`.

## sitemap

| Setting name | Example value(s) | Description |
|---------------|------------------|-------------|
| enable | 0/1 | Generate a [sitemap](https://en.wikipedia.org/wiki/Site_map) for the static website. This will create the file `sitemap.xml` in `outputDir` listing all the pages of the static website except those that are explicitly hidden from collections (see the page setting `hideFromCollections`). |

Like page settings all 0/1 website settings default to `0`.
