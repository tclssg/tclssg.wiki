Some considerations for the next major release of Tclssg.

## Architecture

* Templates.
  * Templates should not have access to the database.  It makes them harder to understand and debug than they need to be.  That templates have this access is a consequence of the mistaken architecture of v1.  The refactor for v2 two was conservative with templates.  Ideally, the template engine could be so standalone the developer could replace it with `exec external-template-engine $templateFile << $json` at any moment.
  * Introduce a Jinja2-style template language instead of, in addition to, or embedded in tmpl\_parser?
* Pages and collections should be two separate types of objects.  Modeling a collection as a page with more pages appended to it was a mistake.  This did not change in v2 to allow the users to keep their blog index page and tag page as quasi-templates.
* Output files in the database should not require a corresponding input file as a foreign key.  In practice this just leads to users creating fake inputs for their outputs.

## Other issues

* Upgrade to Bootstrap 4 or a different CSS framework.
* Drop Tcl 8.5.  Should we require 8.6 or 8.7 once released?  I want `dict getdef`!
* Drop the `rss` setting (`feeds` replaces it).
