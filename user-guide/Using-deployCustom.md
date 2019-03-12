**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

The setting `deployCustom` allows you to define complex deployment scenarios using shell commands (on *nix) or `cmd.exe` commands (on Windows). The value of `deployCustom` consists of three keys, `start`, `file` and `end`, followed by their respective values. The command under the key `file` is run for every file in `outputDir` while `start` and `end` are run once at the beginning and the end of the deployment operation respectively. Here's an example of a `website.conf` that does SCP deployment on `./ssg.tcl deploy-custom`:

    [...]
    deployCustom {
        start {scp -rp "$outputDir" host.example.net:/var/www/}
        file {}
        end {}
    }
    [...]

In the above example `$outputDir` is replaced with the actual output directory path when the command is run. In the commands for `start`, `file` and `end` the following variables are recognized and substituted: `$outputDir` (the output directory), `$file` (file path), `$fileRel` (file path relative to `outputDir`). This means that if you put `file {echo "$fileRel"}` in `deployCustom` and run Tclssg with the command `./ssg.tcl deploy-custom ./website/input ./website/output` it will print the relative paths of all files in `./website/output`.
