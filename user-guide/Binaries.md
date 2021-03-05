Self-contained binaries (["Starpacks"](http://wiki.tcl.tk/3663) in Tcl terminology) are available for Linux (x86 and x86-64), Windows, and macOS (OS X 10.5 or later).  Binaries are automatically built on [AppVeyor](https://ci.appveyor.com/project/dbohdan/tclssg/build/artifacts) after every Git push.  They are deleted after six months.

## Linux version

While not a static binary, the Starpack version of Tclssg for Linux should run on any distribution for the corresponding CPU architecture (i386 or x86_64) shipping glibc 2.3.2 or newer.  It has been tested on Debian 6 (i386), Debian 7 (i386), Fedora 21 (x86_64) as well as Damn Small Linux 0.6 (i386) from the year 2004.

```
$ ldd ./tclssg-667a895c2b-tclkit-8.6.3-rhel5-ix86
	linux-gate.so.1 =>  (0xf7711000)
	libdl.so.2 => /lib/libdl.so.2 (0x48e68000)
	libm.so.6 => /lib/libm.so.6 (0x491fd000)
	libpthread.so.0 => /lib/libpthread.so.0 (0x48e4b000)
	libc.so.6 => /lib/libc.so.6 (0x48c7c000)
	/lib/ld-linux.so.2 (0x48c56000)
```

## Screenshot

![Screenshot of a new Tclssg site project displayed in Dillo running on a DSL 0.6 desktop](common/tclssg-dsl-0.6.png)