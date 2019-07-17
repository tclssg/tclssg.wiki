**This page covers version 2.0 of Tclssg.  See an earlier revision for version 1.0.**

    usage: ./ssg.tcl <command> [options] [inputDir [outputDir]]

`inputDir` specifies the directory where the input for Tclssg is located.  It defaults to `input` in the current directory.
`outputDir` is where the website's files should be placed when the output is generated.  Defaults to `output`.  If `inputDir` is given but `outputDir` is not, Tclssg will try to use the value of the setting `outputDir` in the configuration file `$inputDir/website.conf` before revering to the default value.

Possible commands are:

* `init` — сreate a new website project by copying the default project skeleton.
* `build [--debug] [--local] [--plugins]` — build a static website in `$outputDir` based on the data in `$inputDir`.
  * The option `--debug` makes Tclssg save the results of the intermediate build stages to disk in a separate debug directory (`debug` by default).
  * `--local` builds a local preview version of the website.  It differs from a normal deployment build in that its `url` setting is set according to the development web server configuration (see the command `serve`.)
  * `--plugins` enables the build plugins in `$inputDir/plugins`.  This is a security risk, since the plugins are Tcl code that has full access to your system.  Only enable plugins on trusted website projects.
* `clean` — delete all files in `$outputDir`.
* `update [--yes]` — replace the static files in `$inputDir` that have matching ones in the project skeleton.  Tclssg will prompt you whether to replace each file unless you specify the option `--yes`.  This is used to update your website project when Tclssg itself is updated.
* `deploy-copy` — copy the contents of `$outputDir` to the destination set in the configuration file `$inputDir/website.conf`.  This command can deploy your website to production if your build machine is your production web server or if you have the production web server's documents directory mounted as a local path.
* `deploy-custom` — execute a custom deployment command.  See [[Using deployCustom]].
* `deploy-ftp` — deploy files to an FTP server according to the FTP settings in the configuration file.
* `open` — open the index page in the default web browser over the *file://* protocol.
* `serve [--browse] [--verbose]` — start a development web server serving `$outputDir`.  By default the server starts on port 8080.
  * `--browse` — Open the website in your default web browser.
  * `--verbose` — Output a verbose access log.
* `version` — Print the Tclssg version and, if available, Git commit.
* `help` — Show the help message.