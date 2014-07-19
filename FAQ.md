## How do I enable macros in pages?
Put the line

    expandMacrosInPages 1

in `website.conf`.
## Can I have different pages use different template files?
Not yet.
## Why should I write `<% set websiteTitle blah; return %>` instead of just `<% set websiteTitle blah %>`?
The `return` at the end of a macro makes sure it returns no value.

Why do you need it? In Tcl everything is an expression and lot of commands return their results, e.g., the `set v "hello"` returns `hello` and `lappend someList {a b c}` returns the new value of `someList`. At the same time a macro in a Tclssg template or page is always replaced with the value its last expression. Together these two factors mean that if you write

    <% set websiteTitle blah %>
    <html>
    <head>
    ...

`blah` will be inserted in your HTML output:

    blah
    <html>
    <head>

which is usually not what you want. To avoid this you can put `return` or `lindex ""` at the end of a macro so that it is replaced with an empty string instead.
## How do I use a proc from `default-procs.tcl` in a page macro?
Source `default-procs.tcl` in the macro. For example,

    <%
    interp-source default-procs.tcl
    format-link index.md 0
    %