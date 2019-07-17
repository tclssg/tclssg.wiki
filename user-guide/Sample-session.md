**This page covers version 2.0 of Tclssg.  See an earlier revision for version 1.0.**

```none
$ ./ssg.tcl init example
---- 2019-07-17 10:13:37 UTC [info]
copying /home/foo/software/tclssg/skeleton/contact.md to example/contact.md
        /home/foo/software/tclssg/skeleton/index.md to example/index.md
        /home/foo/software/tclssg/skeleton/website.conf to example/website.conf
        /home/foo/software/tclssg/skeleton/blog/index.md to example/blog/index.md
        /home/foo/software/tclssg/skeleton/blog/test-2.md to example/blog/test-2.md
        /home/foo/software/tclssg/skeleton/blog/test-3.md to example/blog/test-3.md
        /home/foo/software/tclssg/skeleton/blog/test.md to example/blog/test.md
        /home/foo/software/tclssg/skeleton/data/test.json to example/data/test.json
        /home/foo/software/tclssg/skeleton/plugins/50-plugin-demo.tcl to example/plugins/50-plugin-demo.tcl
        /home/foo/software/tclssg/skeleton/presets/blog to example/presets/blog
        /home/foo/software/tclssg/skeleton/presets/default to example/presets/default
        /home/foo/software/tclssg/skeleton/static/tclssg.css to example/static/tclssg.css
        /home/foo/software/tclssg/skeleton/templates/custom-locale.tcl to example/templates/custom-locale.tcl
        /home/foo/software/tclssg/skeleton/templates/demo.tcl to example/templates/demo.tcl
        /home/foo/software/tclssg/skeleton/blog/tags/tag.md to example/blog/tags/tag.md
        /home/foo/software/tclssg/skeleton/static/images/placeholder.jpg to example/static/images/placeholder.jpg
        /home/foo/software/tclssg/skeleton/static/vendor/jquery/jquery.min.js to example/static/vendor/jquery/jquery.min.js
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap-theme.css to example/static/vendor/bootstrap/css/bootstrap-theme.css
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap-theme.css.map to example/static/vendor/bootstrap/css/bootstrap-theme.css.map
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap-theme.min.css to example/static/vendor/bootstrap/css/bootstrap-theme.min.css
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap-theme.min.css.map to example/static/vendor/bootstrap/css/bootstrap-theme.min.css.map
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap.css to example/static/vendor/bootstrap/css/bootstrap.css
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap.css.map to example/static/vendor/bootstrap/css/bootstrap.css.map
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap.min.css to example/static/vendor/bootstrap/css/bootstrap.min.css
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/css/bootstrap.min.css.map to example/static/vendor/bootstrap/css/bootstrap.min.css.map
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.eot to example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.eot
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.svg to example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.svg
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.ttf to example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.ttf
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff to example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff2 to example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff2
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/js/bootstrap.js to example/static/vendor/bootstrap/js/bootstrap.js
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/js/bootstrap.min.js to example/static/vendor/bootstrap/js/bootstrap.min.js
        /home/foo/software/tclssg/skeleton/static/vendor/bootstrap/js/npm.js to example/static/vendor/bootstrap/js/npm.js

$ ./ssg.tcl build example
---- 2019-07-17 10:13:41 UTC [info]
loaded config file {
    websiteTitle {SSG Test}
    url http://example.com/
    server {host localhost port 8080}
    sitemap {
        enable 1
    }
    rss {
        enable 1
        tagFeeds 1
    }
    outputDir output
    blogPostsPerFile 1
    deployCustom {
        start {
            scp -rp {$outputDir} localhost:/tmp/deployment-test/
        }
        file {}
        end {}
    }
    macros 1
    prettyURLs 1
}
---- 2019-07-17 10:13:41 UTC [warn]
NOT loading plugin example/plugins/50-plugin-demo.tcl
---- 2019-07-17 10:13:41 UTC [info]
reading data file example/data/test.json
        preset file example/presets/blog
                    example/presets/default
        Markdown file example/contact.md
                      example/index.md
                      example/blog/index.md
                      example/blog/test-2.md
                      example/blog/test-3.md
                      example/blog/test.md
                      example/blog/tags/tag.md
generating blog/test-3/index.html from blog/test-3.md
           blog/test-2/index.html from blog/test-2.md
           blog/test/index.html from blog/test.md
           contact/index.html from contact.md
           index.html from index.md
           blog index page blog/index.html
                           blog/page/2/index.html
                           blog/page/3/index.html
           blog/tags/tag/index.html from blog/tags/tag.md
           sitemap
           tag page blog/tags/a-long-tag-with-spaces/index.html
                    blog/tags/another-thing/index.html
                    blog/tags/something/index.html
                    blog/tags/test/index.html
                    blog/tags/test/page/2/index.html
                    blog/tags/test/page/3/index.html
           blog RSS feed blog/rss.xml
           tag RSS feed blog/tags/a-long-tag-with-spaces/rss.xml
                        blog/tags/another-thing/rss.xml
                        blog/tags/something/rss.xml
                        blog/tags/test/rss.xml
copying example/static/tclssg.css to example/output/tclssg.css
        example/static/images/placeholder.jpg to example/output/images/placeholder.jpg
        example/static/vendor/jquery/jquery.min.js to example/output/vendor/jquery/jquery.min.js
        example/static/vendor/bootstrap/css/bootstrap-theme.css to example/output/vendor/bootstrap/css/bootstrap-theme.css
        example/static/vendor/bootstrap/css/bootstrap-theme.css.map to example/output/vendor/bootstrap/css/bootstrap-theme.css.map
        example/static/vendor/bootstrap/css/bootstrap-theme.min.css to example/output/vendor/bootstrap/css/bootstrap-theme.min.css
        example/static/vendor/bootstrap/css/bootstrap-theme.min.css.map to example/output/vendor/bootstrap/css/bootstrap-theme.min.css.map
        example/static/vendor/bootstrap/css/bootstrap.css to example/output/vendor/bootstrap/css/bootstrap.css
        example/static/vendor/bootstrap/css/bootstrap.css.map to example/output/vendor/bootstrap/css/bootstrap.css.map
        example/static/vendor/bootstrap/css/bootstrap.min.css to example/output/vendor/bootstrap/css/bootstrap.min.css
        example/static/vendor/bootstrap/css/bootstrap.min.css.map to example/output/vendor/bootstrap/css/bootstrap.min.css.map
        example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.eot to example/output/vendor/bootstrap/fonts/glyphicons-halflings-regular.eot
        example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.svg to example/output/vendor/bootstrap/fonts/glyphicons-halflings-regular.svg
        example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.ttf to example/output/vendor/bootstrap/fonts/glyphicons-halflings-regular.ttf
        example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff to example/output/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff
        example/static/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff2 to example/output/vendor/bootstrap/fonts/glyphicons-halflings-regular.woff2
        example/static/vendor/bootstrap/js/bootstrap.js to example/output/vendor/bootstrap/js/bootstrap.js
        example/static/vendor/bootstrap/js/bootstrap.min.js to example/output/vendor/bootstrap/js/bootstrap.min.js
        example/static/vendor/bootstrap/js/npm.js to example/output/vendor/bootstrap/js/npm.js
creating directory example/output/blog/test-3
writing output file example/output/blog/test-3/index.html
creating directory example/output/blog/test-2
writing output file example/output/blog/test-2/index.html
creating directory example/output/blog/test
writing output file example/output/blog/test/index.html
creating directory example/output/contact
writing output file example/output/contact/index.html
                    example/output/index.html
                    example/output/blog/index.html
creating directory example/output/blog/page/2
writing output file example/output/blog/page/2/index.html
creating directory example/output/blog/page/3
writing output file example/output/blog/page/3/index.html
creating directory example/output/blog/tags/tag
writing output file example/output/blog/tags/tag/index.html
                    example/output/sitemap.xml
creating directory example/output/blog/tags/a-long-tag-with-spaces
writing output file example/output/blog/tags/a-long-tag-with-spaces/index.html
creating directory example/output/blog/tags/another-thing
writing output file example/output/blog/tags/another-thing/index.html
creating directory example/output/blog/tags/something
writing output file example/output/blog/tags/something/index.html
creating directory example/output/blog/tags/test
writing output file example/output/blog/tags/test/index.html
creating directory example/output/blog/tags/test/page/2
writing output file example/output/blog/tags/test/page/2/index.html
creating directory example/output/blog/tags/test/page/3
writing output file example/output/blog/tags/test/page/3/index.html
                    example/output/blog/rss.xml
                    example/output/blog/tags/a-long-tag-with-spaces/rss.xml
                    example/output/blog/tags/another-thing/rss.xml
                    example/output/blog/tags/something/rss.xml
                    example/output/blog/tags/test/rss.xml
```

(If you specify an FTP password in the config the password is automatically replaced with "***" in Tclssg's log output.)