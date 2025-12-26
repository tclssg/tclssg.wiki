# 500 small input files test

Tclssg version benchmarked: 2.3.0 (commit 02e0eb4f5f).

## Using the built-in Markdown package

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 18.10
	System time (seconds): 2.93
	Percent of CPU this job got: 99%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:21.19
	Maximum resident set size (kbytes): 19864
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 18.26
	System time (seconds): 2.94
	Percent of CPU this job got: 98%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:21.60
	Maximum resident set size (kbytes): 19864
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 19.66
	System time (seconds): 3.15
	Percent of CPU this job got: 87%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:25.99
	Maximum resident set size (kbytes): 19816
	Average resident set size (kbytes): 0
```

## Using [cmark](https://github.com/commonmark/cmark)

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 12.35
	System time (seconds): 4.11
	Percent of CPU this job got: 99%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:16.54
	Maximum resident set size (kbytes): 19664
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 12.33
	System time (seconds): 4.28
	Percent of CPU this job got: 93%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:17.71
	Maximum resident set size (kbytes): 19436
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 12.26
	System time (seconds): 4.36
	Percent of CPU this job got: 98%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:16.95
	Maximum resident set size (kbytes): 19632
	Average resident set size (kbytes): 0
```

## General information

```
$ find benchmark1/input -name '*.md' | wc -l
500
$ find benchmark1/output -type f | wc -l
686
```

The data used above can be found in <https://github.com/tclssg/benchmark-data/commit/06f42af104eaf3d59cc278e3664a7dd1957c9125>.

### Hardware

The benchmark ran on a ThinkPad T400 laptop with an Intel Core 2 Duo P8400 CPU, 6 GiB RAM, and an Intel 330 SSD with Debian 12.5 (Linux kernel version 6.1.0-20-amd64).
The benchmark and Tclssg files were stored on ZFS.
The tasks were performed with some applications open in the background.

### Starpacks

[[Starpack versions|Binaries]] of Tclssg take longer to start but should run at the same speed.
