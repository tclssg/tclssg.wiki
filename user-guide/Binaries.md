**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

Self-contained binaries (["Starpacks"](http://wiki.tcl.tk/3663) in Tcl terminology) of Tclssg's releases are available for Linux (x86 and x86-64), Windows and OS X. They can be found on the [releases](https://github.com/tclssg/tclssg/releases) page. See the [[note|Benchmarks#starpacks]] on performance.

# Linux version

While not a static binary the Starpack version of Tclssg for Linux should run on any distribution for the corresponding CPU architecture (i386 or x86_64) shipping glibc 2.3.2 or newer. It has been tested on Debian 6 (i386), Debian 7 (i386), Fedora 21 (x86_64) as well as [Damn Small Linux 0.6](common/tclssg-dsl-0.6.png) (i386) from the year 2004.

```
$ ldd ./tclssg-667a895c2b-tclkit-8.6.3-rhel5-ix86
	linux-gate.so.1 =>  (0xf7711000)
	libdl.so.2 => /lib/libdl.so.2 (0x48e68000)
	libm.so.6 => /lib/libm.so.6 (0x491fd000)
	libpthread.so.0 => /lib/libpthread.so.0 (0x48e4b000)
	libc.so.6 => /lib/libc.so.6 (0x48c7c000)
	/lib/ld-linux.so.2 (0x48c56000)
```

The `next` branch has automatically built per-push binaries on [BinTray](https://bintray.com/dbohdan/tclssg/starpacks#files).  This branch is missing features and is **not** yet ready for production.
