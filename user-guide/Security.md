It is recommended that you **only build trusted website projects.** A website project has the following potential attack vectors:
* Plugins: arbitrary Tcl code. Disabled by default; enable with `ssg.tcl build --plugins`. Plugins are **not** executed in a [safe interp](https://wiki.tcl-lang.org/page/Safe+Interps).
* Templates: arbitrary Tcl code. Templates are executed in a safe interp, but may still try to DoS your machine.
* Website settings:
  * [[deployCustom|Using deployCustom]]: runs system commands on `ssg.tcl deploy-custom`.
  * `{markdown converter}`: runs a system command on `ssg.tcl build`.
  * `tidy { path ... options ...}`: runs a system command on `ssg.tcl build`.
