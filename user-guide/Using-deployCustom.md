**This page covers version 2.0 of Tclssg.  See an earlier revision for 1.0.**

The setting `deployCustom` allows you to define complex deployment scenarios using shell commands (on *nix) or `cmd.exe` commands (on Windows).  The value of `deployCustom` consists of three keys, `start`, `file`, and `end`.  The command under the key `file` is run for every file in `$outputDir`, while `start` and `end` are run once at the beginning and the end of the deployment operation respectively.  Here's an example of a `website.conf` that does SCP deployment on `./ssg.tcl deploy-custom`:

    [...]
    deployCustom {
        start {scp -rp $outputDir host.example.net:/var/www/}
        file {}
        end {}
    }
    [...]

In the example above `$outputDir` is replaced with the actual output directory path when the command is run.  The following variables are recognized and substituted:
  * `$outputDir` (output directory);
  * `$file` (current file path);
  * `$rel` (current path relative to `$outputDir`).

This means that if you put `file {echo $rel}` in `deployCustom` and run Tclssg with the command `./ssg.tcl deploy-custom ./website/input ./website/output` it will print the relative paths of all files in `./website/output`.