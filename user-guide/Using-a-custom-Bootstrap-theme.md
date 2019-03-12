**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

This tutorial walks you through the steps of installing and enabling a custom Bootstrap theme in a Tclssg project. In it we will install an open source theme called Darkly from Bootswatch.

Note that the following steps apply to themes that do not require you to change the HTML markup itself but only customize the looks of Bootstrap using CSS. You can make limited changes to the HTML markup using the [[page settings]] `headExtra`, `articleExtra` and `bodyExtra`. More extensive changes will require you to create a [[custom template file|How to customize a template]].

1\. Create a new Tclssg project with the command `./ssg.tcl init`.

2\. Create the directory `static/theme/` in your inputDir (`website/input/` by default).

3\. Go to <https://bootswatch.com/darkly> in your web browser and download the file `bootstrap.min.css`. Save it as `static/theme/darkly.min.css`.

4\. Edit the file `website.conf` to make the following changes:

**Before**

    bootstrapTheme {$rootDirPath/external/bootstrap-3.3.1-dist/css/bootstrap-theme.min.css}
    customCss {{$rootDirPath/tclssg.css}}

**After**

    bootstrapTheme {$rootDirPath/theme/darkly.min.css}
    customCss {}

5\. Build the website with `./ssg.tcl build` to see that your theme works.

The result should look like this:

![Tclssg with the Darkly theme](common/darkly-theme.png)
