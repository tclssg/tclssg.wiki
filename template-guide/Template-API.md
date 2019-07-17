In a template interpreter you get everything available in a `::safe` interpreter by default plus the following:

# Template interpreter built-ins

| Template interpreter alias   | Tcl command           | Description |
|------------------------------|-----------------------|-------------|
| ::base64::encode            | ::base64::encode |
| ::base64::decode            | ::base64::decode |
| ::csv::iscomplete           | ::csv::iscomplete |
| ::csv::split                | ::csv::split |
| ::json::json2dict           | ::json::json2dict |
| ::puts                      | ::puts |
| markdown-to-html            | ::tclssg::converters::markdown::markdown-to-html |
| inline-markdown-to-html     | ::tclssg::converters::markdown::inline-markdown-to-html |
| db                          | ::tclssg::db |
| dict-default-get            | ::tclssg::utils::dict-default-get |
| replace-path-root           | ::tclssg::utils::replace-path-root |
| slugify                     | ::tclssg::utils::slugify |
| sha256                      | ::tclssg::utils::sha256 |
| version                     | ::tclssg::version |
| indent                      | ::textutil::indent |

# Standard library

Additional command are implemented in `lib/templates/*`.  In particular, `common.tcl` and `templates.tcl` contain helper commands.  `locale.tcl` implements a small [msgcat](https://wiki.tcl-lang.org/page/msgcat) replacement for the localization of text message found in templates.