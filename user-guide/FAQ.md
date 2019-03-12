**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

## How do I enable macros in pages?
Put the line

    expandMacrosInPages 1

in `website.conf`.
## Can I have different pages use different template files?
Not yet.

## How do I generate a page with the ten latest blog posts?

Your blog index will automatically contain the latest blog posts. The exact number of them to put on one HTML page of the blog index is customizable.

## How do I change the CSS on just some of the pages?

The recommended way to do one-off CSS changes is through the `headExtra` [[page setting|page settings]] in the page file's frontmatter. For example,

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
## How do I add a logo to the top menu of my website?

Use the [[page setting|page settings]] `navbarBrand`.

## How do I customize the look of Tclssg?

The intended way to customize the look of Tclssg's default website template is through Bootstrap themes. Get a Bootstrap theme that is to your liking and then change the [[page settings]] `bootstrapTheme` (for the theme's main CSS file) and/or `customCss` (for any additional CSS files) to apply it in accordance with the theme's README.

## Tclssg takes a long time to build my website. What do I do?

See the page [[Performance]].

## How do I use a custom Bootstrap theme?

See [[Using a custom Bootstrap theme]].

