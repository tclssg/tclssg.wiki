# 500 small input files test

Tclssg version tested: 2.0.0-beta-1 (commit 18cc928fe4)

## Using the built-in Markdown package

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 14.93
	System time (seconds): 0.41
	Percent of CPU this job got: 98%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:15.57
	Maximum resident set size (kbytes): 21528
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 14.69
	System time (seconds): 0.39
	Percent of CPU this job got: 99%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:15.19
	Maximum resident set size (kbytes): 21656
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 14.79
	System time (seconds): 0.45
	Percent of CPU this job got: 97%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:15.69
	Maximum resident set size (kbytes): 21540
	Average resident set size (kbytes): 0
```

## Using [cmark](https://github.com/commonmark/cmark)

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 10.74
	System time (seconds): 1.83
	Percent of CPU this job got: 91%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:13.74
	Maximum resident set size (kbytes): 21004
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 10.82
	System time (seconds): 1.36
	Percent of CPU this job got: 88%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:13.70
	Maximum resident set size (kbytes): 21120
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 10.64
	System time (seconds): 1.45
	Percent of CPU this job got: 92%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:13.14
	Maximum resident set size (kbytes): 21112
	Average resident set size (kbytes): 0
```

## General information

```
$ find benchmark1/input -name '*.md' | wc -l
500
$ find benchmark1/output -type f | wc -l
686
```

The data used above can be found in https://github.com/tclssg/benchmark-data/commit/06f42af104eaf3d59cc278e3664a7dd1957c9125.

### Hardware

The benchmark ran on a desktop PC with a Pentium Dual-Core E5200 CPU, 4 GB RAM, and an old 500 GB spinning rust HDD with Ubuntu 18.04.2 (Linux kernel version 4.18.0-25-generic x86_64).  The benchmark and Tclssg files were stored on ZFS.  The tasks were performed with some applications open in the background.

### Starpacks

[[Starpack versions|Binaries]] of Tclssg take longer to start, but should run with the same speed.