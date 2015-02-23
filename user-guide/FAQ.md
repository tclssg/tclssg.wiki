## How do I enable macros in pages?
Put the line

    expandMacrosInPages 1

in `website.conf`.
## Can I have different pages use different template files?
Not yet.

## How do I generate a page with the ten latest blog posts?

Your blog index will automatically contain the latest blog posts. The exact number of them to put on one HTML page of the blog index is customizable.

## How do I change the CSS on just some of the pages?

Use either the `customCss` or `headExtra` [page setting](https://github.com/tclssg/tclssg/wiki/Page-settings) in the page file. For example,

```Markdown
{
    title {Short page}
    headExtra {
        <style>
            .footer {position:fixed; bottom:0; width: 100%;}
        </style>
    }
}
This is a short page.
```
