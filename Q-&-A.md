## How do I enable macros in pages?
Put the line

    expandMacrosInPages 1

in `website.conf`.
## Can I have different pages use different template files?
Not yet.
## Why should I write `<% set websiteTitle blah; return %>` instead of just `<% set websiteTitle blah %>`?
In Tcl everything is an expression and lot of commands return their results, e.g., the `set v "hello"` returns `hello` and `lappend someList {a b c}` returns the new value of `someList`. On the other hand, a macro in a Tclssg template or page (or any other `textutil::expander` template) is replaced with the value its last expression. Together these two factors mean that if you write

    <% set websiteTitle blah %>
    <html>
    <head>
    ...

`blah` will be inserted in your HTML output:

    blah
    <html>
    <head>

which is usually not what you want. Put `return` or `lindex ""` at the end of a macro to make sure it returns no value.
## How do I use a proc from `default-procs.tcl` in a page macro?
Source `default-procs.tcl` in the macro. For example,

    <%
    interp-source default-procs.tcl
    format-link index.md 0
    %>