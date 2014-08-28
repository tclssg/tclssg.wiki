# 500 small input files test
Version tested: v0.14.1.

## Using Markdown.pl (default)
```
$ time ./ssg.tcl build benchmark1/input
./ssg.tcl build benchmark1/input  31.10s user 4.81s system 65% cpu 55.000 total
./ssg.tcl build benchmark1/input  31.01s user 4.94s system 66% cpu 54.217 total
./ssg.tcl build benchmark1/input  31.20s user 5.09s system 61% cpu 58.786 total
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=17080
memusg: peak=17168
memusg: peak=17144
```
## Using sundown
```
$ time ./ssg.tcl build benchmark1/input
./ssg.tcl build benchmark1/input  9.94s user 1.88s system 49% cpu 23.771 total
./ssg.tcl build benchmark1/input  9.88s user 2.01s system 47% cpu 25.210 total
./ssg.tcl build benchmark1/input  9.95s user 1.89s system 53% cpu 22.314 total
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=10828
memusg: peak=10808
memusg: peak=10828
```

## General information

```
$ find benchmark1/input/pages -type f | wc -l
500
$ find benchmark1/output -type f -iname "*html" | wc -l
650
```
The command `memusg` above is a script from https://gist.github.com/netj/526585.
### Hardware
Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD running Fedora 20 (Linux kernel version 3.15.10-200.fc20.x86_64). The tasks were run in the background with the Firefox web browser open.

# Improving performance
Install [sundown](https://github.com/vmg/sundown) and in `proc configure` in the file `ssg.tcl` comment out

```Tcl
set ::tclssg::config(markdownProcessor) \
        [concat perl \
                [file join $::tclssg::config(scriptLocation) \
                        external Markdown_1.0.1 Markdown.pl]]

```

and uncomment

```Tcl
set ::tclssg::config(markdownProcessor) /usr/local/bin/sundown
```