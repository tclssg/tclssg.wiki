# 500 small input files test

```
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  53.61s user 5.17s system 61% cpu 1:35.13 total
memusg: peak=73720
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  53.74s user 5.21s system 62% cpu 1:34.12 total
memusg: peak=73728
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  53.75s user 5.27s system 62% cpu 1:35.03 total
memusg: peak=73824
$ find benchmark1/input/pages -type f | wc -l
500
$ find benchmark1/output -type f -iname "*html" | wc -l
650
```

The command `memusg` above is a script from https://gist.github.com/netj/526585. The relative high memory usage is due to Tclssg preloading all input files.
## Hardware
Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD. The tasks were run in the background with the Firefox web browser open.

# Improving performance
Install [sundown](https://github.com/vmg/sundown) and in `proc configure` in the file `ssg.tcl` replace 

```Tcl
set ::tclssg::config(markdownProcessor) [
    concat perl [
        file join $::tclssg::config(scriptLocation) \
                external Markdown_1.0.1 Markdown.pl
    ]
]
```

with

```Tcl
set ::tclssg::config(markdownProcessor) /usr/local/bin/sundown
```

to reduce content preparation time approximately 6×.