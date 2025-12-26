In a template interpreter, you get everything available in a `::safe` interpreter by default, plus the following:

# Template interpreter built-ins

| Template interpreter alias   | Tcl command           | Description |
|------------------------------|-----------------------|-------------|
| ::base64::decode            | ::base64::decode |
| ::base64::encode            | ::base64::encode |
| ::csv::iscomplete           | ::csv::iscomplete |
| ::csv::split                | ::csv::split |
| ::json::json2dict           | ::json::json2dict |
| ::puts                      | ::puts |
| inline-markdown-to-html     | ::tclssg::converters::markdown::inline-markdown-to-html |
| markdown-to-html            | ::tclssg::converters::markdown::markdown-to-html |
| db                          | ::tclssg::db |
| dict-getdef                 | ::tclssg::utils::dict-getdef |
| replace-path-root           | ::tclssg::utils::replace-path-root |
| sha256                      | ::tclssg::utils::sha256 |
| slugify                     | ::tclssg::utils::slugify |
| version                     | ::tclssg::version |
| indent                      | ::textutil::indent |

# Standard library

Additional commands are implemented in `lib/templates/*`. In particular, `common.tcl` and `templates.tcl` contain helper commands. `locale.tcl` implements a small [msgcat](https://wiki.tcl-lang.org/page/msgcat) replacement for the localization of text messages found in templates.
