# 500 small input files test

Tclssg version tested: 2.0.0-beta-5 (commit c1ab12a496)

## Using the built-in Markdown package

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 35.82
	System time (seconds): 0.69
	Percent of CPU this job got: 92%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:39.64
	Maximum resident set size (kbytes): 21688
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 35.81
	System time (seconds): 0.50
	Percent of CPU this job got: 95%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:37.99
	Maximum resident set size (kbytes): 21836
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 35.45
	System time (seconds): 0.57
	Percent of CPU this job got: 95%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:37.77
	Maximum resident set size (kbytes): 21808
	Average resident set size (kbytes): 0
```

## Using [cmark](https://github.com/commonmark/cmark)

```none
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 31.48
	System time (seconds): 1.45
	Percent of CPU this job got: 95%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:34.34
	Maximum resident set size (kbytes): 21408
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 31.78
	System time (seconds): 1.62
	Percent of CPU this job got: 91%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:36.48
	Maximum resident set size (kbytes): 21380
	Average resident set size (kbytes): 0
> time -v ../tclssg/ssg.tcl build benchmark1/input |& awk {/(time|CPU|set size)/}
	Command being timed: "../tclssg/ssg.tcl build benchmark1/input"
	User time (seconds): 32.05
	System time (seconds): 1.60
	Percent of CPU this job got: 90%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 0:37.21
	Maximum resident set size (kbytes): 21304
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

The benchmark ran on a desktop PC with a Pentium Dual-Core E5200 CPU, 4 GB RAM, and a 1 TB spinning rust HDD with Ubuntu 18.04.4 (Linux kernel version 5.3.0-28-generic x86_64).  The benchmark and Tclssg files were stored on ZFS.  The tasks were performed with some applications open in the background.

### Starpacks

[[Starpack versions|Binaries]] of Tclssg take longer to start, but should run with the same speed.