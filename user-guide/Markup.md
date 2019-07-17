**This page covers version 2.0 of Tclssg.  See an earlier revision for version 1.0.**

Tclssg uses [Markdown](http://daringfireball.net/projects/markdown/syntax) with a table extension.  You use `<!-- more -->` to designate the break between the teaser (the part of the article shown on the blog index and on tag pages) and the rest of the content.  Example:

```markdown
{
    title {Test page}
    presets blog
    tags {test {a long tag with spaces}}
    date 2019-07-17
    # This is a comment.
    show {
        date 0
    }
}
**Lorem ipsum** reprehenderit _ullamco deserunt sit eiusmod_ ut minim in id
voluptate proident enim eu aliqua sit.

| Column 1 | Column 2 |
|---|---|
| Value 1 | Value 2 |

<!-- more -->

Mollit ex cillum pariatur anim [exemplum](http://example.com) tempor
exercitation sed eu Excepteur dolore deserunt cupidatat aliquip irure in
fugiat eu laborum est.
