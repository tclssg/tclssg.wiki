**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

# Tcl and Tcllib commands

Everything available in a `::safe` interpreter by default plus the following:

| API proc | Tcl or Tcllib command | Description |
|----------|-----------------------|-------------|
| puts | puts | Write to stdout. |
| ::textutil::indent | ::textutil::indent |
| mc | ::msgcat::mc |
| mcset | ::msgcat::mcset |
| mclocale | ::msgcat::mclocale |
| entities | ::html::html_entities |
| ::csv::iscomplete | ::csv::iscomplete |
| ::csv::split | ::csv::split |
| ::json::json2dict | ::json::json2dict |
| source | source (only from a template directory) | 

# Tclssg-specific commands

| API proc | Tclssg internal command | Description |
|----------|-------------------------|-------------|
| tclssg-version | ::tclssg::version |
| replace-path-root | ::tclssg::utils::replace-path-root |
| dict-default-get | ::tclssg::utils::dict-default-get |
| slugify | ::tclssg::utils::slugify |
| markdown-to-html | ::tclssg::templating::inline-markdown-to-html |
| with-cache-for-filename | ::tclssg::templating::interpreter::with-cache |
| get-page-setting | ::tclssg::pages::get-setting |
| get-page-data | ::tclssg::pages::get-data |
| get-website-config-setting | ::tclssg::pages::get-website-config-setting |
| get-tag-list | ::tclssg::pages::get-tag-list |
| get-page-link | ::tclssg::pages::get-link |
| get-page-tags | ::tclssg::pages::get-tags |
| get-tag-page | ::tclssg::pages::get-tag-page |
| get-output-file | ::tclssg::pages::get-output-file | 
| parse-template | ::tclssg::templating::parse |
| read-data-file | ::tclssg::read-data-file |
| read-template-file | ::tclssg::read-template-file-literal $inputDir |
| resolve-template-file-path | ::tclssg::resolve-template-file-path $inputDir |
| get-rss-file | | Get the RSS feed that corresponds to the current blog page.  |
| interp-source | | Source template file. |
| include | | Evaluate a template file the current template's interpreter and return the result. |

The default template provides convenience wrappers for some of the above commands.
