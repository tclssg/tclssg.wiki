**This page covers version 2.0 of Tclssg.  See an earlier revision for version 1.0.**

This tutorial walks you through the steps of installing and enabling a custom Bootstrap theme in a Tclssg project.  In it we will install an open source theme called "Darkly" from Bootswatch.

Note that the following steps apply to themes that do not require you to change the HTML markup itself and only customize the looks of Bootstrap using CSS.  You can make limited changes to the HTML markup using the [[page settings]] `head { top ... bottom ... }`, `body { top ... bottom ... }`, and `article { top ... bottom ... }`. More extensive changes will require you to create a [[custom template file|How to customize a template]].

1\. Create a new Tclssg project with the command `./ssg.tcl init theme-example`.

2\. Create the directory `theme-example/static/theme/`.

3\. Go to <https://bootswatch.com/3/darkly/> in your web browser and download the file `bootstrap.min.css`.  Save it as `theme-example/static/theme/darkly.min.css`.

4\. Edit the file `theme-example/presets/default` to make the following changes:

**Before**

```
bootstrap {
    version 3
    theme vendor/bootstrap/css/bootstrap-theme.min.css
}
```

**After**

```
bootstrap {
    version 3
    theme theme/darkly.min.css
}
```

5\. Build the website with `./ssg.tcl build` to see that your theme works.

The result should look like this:

![Tclssg with the Darkly theme](common/darkly-theme.png)
