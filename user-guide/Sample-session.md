**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

    $ ./ssg.tcl build
    Loaded config file:
        websiteTitle {SSG Test}
        url http://example.com/
        generateSitemap 0
        indexPage index.md
        blogIndexPage blog/index.md
        tagPage blog/tag.md
        outputDir ../output
        blogPostsPerFile 10
        pageVariables {
            locale en_US
            hideUserComments 1
            navbarItems {
                Home $indexLink
                Blog $blogIndexLink
                Contact $rootDirPath/contact.html
            }
        }
        blogPostVariables {
            hideUserComments 0
            moreText {(<a href="%s">read more</a>)}
            sidebarNote {
                <h3>About</h3> This is the blog of the sample Tclssg project.
            }
        }
        deployCustom {
            start {
                scp -rp $outputDir localhost:/tmp/deployment-test/
            }
            file {}
            end {}
        }
        expandMacrosInPages 0
        comments {
            engine none
            disqusShortname {}
        }
    adding article collection website/input/pages/blog/index.md with posts {website/input/pages/blog/test-3.md website/input/pages/blog/test-2.md website/input/pages/blog/test.md}
    adding article collection website/input/pages/blog/tag-a-long-tag-with-spaces.md with posts website/input/pages/blog/test.md
    adding article collection website/input/pages/blog/tag-another-thing.md with posts website/input/pages/blog/test-3.md
    adding article collection website/input/pages/blog/tag-something.md with posts website/input/pages/blog/test-2.md
    adding article collection website/input/pages/blog/tag-test.md with posts {website/input/pages/blog/test-3.md website/input/pages/blog/test-2.md website/input/pages/blog/test.md}
    processing page file website/input/pages/blog/test-3.md into website/output/blog/test-3.html
    processing page file website/input/pages/blog/test-2.md into website/output/blog/test-2.html
    processing page file website/input/pages/blog/test.md into website/output/blog/test.html
    processing page file website/input/pages/contact.md into website/output/contact.html
    processing page file website/input/pages/index.md into website/output/index.html
    processing page file website/input/pages/blog/index.md into website/output/blog/index.html
    processing page file website/input/pages/blog/tag.md into website/output/blog/tag.html
    processing page file website/input/pages/blog/index.md into website/output/blog/index.html
    processing page file website/input/pages/blog/tag-a-long-tag-with-spaces.md into website/output/blog/tag-a-long-tag-with-spaces.html
    processing page file website/input/pages/blog/tag-another-thing.md into website/output/blog/tag-another-thing.html
    processing page file website/input/pages/blog/tag-something.md into website/output/blog/tag-something.html
    processing page file website/input/pages/blog/tag-test.md into website/output/blog/tag-test.html
    overwriting website/output/tclssg.css with website/input/static/tclssg.css
    [...]
    overwriting website/output/external/bootstrap-3.2.0-dist/js/bootstrap.min.js with website/input/static/external/bootstrap-3.2.0-dist/js/bootstrap.min.js
    $ ./ssg.tcl deploy-custom
    Loaded config file:
        websiteTitle {SSG Test}
        url http://example.com/
        generateSitemap 0
        indexPage index.md
        blogIndexPage blog/index.md
        tagPage blog/tag.md
        outputDir ../output
        blogPostsPerFile 10
        pageVariables {
            locale en_US
            hideUserComments 1
            navbarItems {
                Home $indexLink
                Blog $blogIndexLink
                Contact $rootDirPath/contact.html
            }
        }
        blogPostVariables {
            hideUserComments 0
            moreText {(<a href="%s">read more</a>)}
            sidebarNote {
                <h3>About</h3> This is the blog of the sample Tclssg project.
            }
        }
        deployCustom {
            start {
                scp -rp $outputDir localhost:/tmp/deployment-test/
            }
            file {}
            end {}
        }
        expandMacrosInPages 0
        comments {
            engine none
            disqusShortname {}
        }
    deploying...
    done.

(If you specify an FTP password in the config the password is automatically replaced with "***" in Tclssg's log output.)
