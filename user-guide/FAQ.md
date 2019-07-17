## Table of contents

## How do I enable macros in pages?

Put the line

    macros 1

in `website.conf`.

## Can I have different pages use different template files?

Not yet.

## How do I generate a page with the ten latest blog posts?

Your blog index will automatically contain the latest blog posts.  The exact number put on one HTML page of the blog index is customizable.

## How do I change the CSS on just some of the pages?

The recommended way to do one-off CSS changes is through the `head { top ... bottom .. }` [[page setting|page settings]] in the page file's frontmatter. For example,

```Markdown
{
    title {Short page}
    {head top} {
        <style>
            .footer {position:fixed; bottom:0; width: 100%;}
        </style>
    }
}
This is a short page.
```

To do this in a few files, you can use a [[preset|presets]].

## How do I add a logo to the top menu of my website?

Use the [[page setting|page settings]] `{navbar brand}`.

## How do I customize the look of Tclssg?

See [[Using a custom Bootstrap theme]].  You can also add one-off custom CSS (see the custom CSS question above).

## Tclssg takes a long time to build my website. What do I do?

See the page [[Performance]].