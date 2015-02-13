# 500 small input files test
Tclssg version tested: v0.15.2

## Using the Caius Markdown package (default)
```
$ time ./ssg.tcl build benchmark1/input
./ssg.tcl build benchmark1/input  20.32s user 1.21s system 61% cpu 34.884 total
./ssg.tcl build benchmark1/input  20.17s user 1.02s system 68% cpu 30.890 total
./ssg.tcl build benchmark1/input  20.31s user 1.01s system 64% cpu 33.086 total
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=38040
memusg: peak=37716
memusg: peak=37700
```
## Using sundown
```
$ time ./ssg.tcl build benchmark1/input
./ssg.tcl build benchmark1/input  15.34s user 3.25s system 55% cpu 33.752 total
./ssg.tcl build benchmark1/input  15.39s user 3.19s system 58% cpu 31.674 total
./ssg.tcl build benchmark1/input  15.54s user 3.18s system 60% cpu 31.128 total
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=37736
memusg: peak=37704
memusg: peak=37656
```

## General information

The data used above can be found at https://github.com/tclssg/benchmark-data.

```
$ find benchmark1/input/pages -type f | wc -l
500
$ find benchmark1/output -type f -iname "*html" | wc -l
650
```
The command `memusg` above is a script from https://gist.github.com/netj/526585.
### Hardware
Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD running Fedora 20 (Linux kernel version 3.16.6-200.fc20.x86_64). The tasks were run in the background with the Firefox web browser open.
