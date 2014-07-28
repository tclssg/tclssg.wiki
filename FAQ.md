## How do I enable macros in pages?
Put the line

    expandMacrosInPages 1

in `website.conf`.
## Can I have different pages use different template files?
Not yet.
## Why do I need to write `<% set websiteTitle blah; return %>` instead of just `<% set websiteTitle blah %>`?
The `return` at the end of a macro makes sure it returns no value.

Why is it necessary? In Tcl everything is an expression and even commands that are used to change the values of variables return their result, e.g., `set v "hello"` returns `hello` and `lappend someList {a b c}` returns the new value of `someList`. At the same time a macro in a Tclssg template or page is always replaced with the value its last expression. Together these two factors mean that if you write

    <% set websiteTitle blah %>
    <html>
    <head>
    ...

`blah` will be inserted in your HTML output:

    blah
    <html>
    <head>

To avoid this you can put `return` or `lindex ""` at the end of a macro so that it is replaced with an empty string instead.
## How do I use a proc from `default-procs.tcl` in a page macro?
Source `default-procs.tcl` in the macro. For example,

    <%
    interp-source default-procs.tcl
    format-link index.md 0
    %>

## Can I put more than one blog post on a page? I want a separate page for each ten.
Yes. Your blog index page will automatically contain the latest posts.