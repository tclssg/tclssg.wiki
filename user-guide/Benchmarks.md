**This page covers version 1.0 of Tclssg.  It has not yet been updated for version 2.x.**

# 500 small input files test

Tclssg version tested: 1.0.0b (commit 152e9e54b2)

## Using the Caius Markdown package
```
$ time ./ssg.tcl build benchmark1/input
28.27user 1.17system 0:29.97elapsed 98%CPU
28.18user 1.15system 0:29.43elapsed 99%CPU
28.33user 1.13system 0:30.26elapsed 97%CPU
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=45432
memusg: peak=45380
memusg: peak=45380
```
## Using sundown (deprecated)
```
$ time ./ssg.tcl build benchmark1/input
22.98user 3.65system 0:30.77elapsed 86%CPU
22.64user 3.60system 0:28.74elapsed 91%CPU
23.14user 3.74system 0:29.85elapsed 90%CPU
$ memusg ./ssg.tcl build benchmark1/input
memusg: peak=83684
memusg: peak=74008
memusg: peak=84352
```

## General information

```
$ find benchmark1/input/pages -type f | wc -l
500
$ find benchmark1/output -type f -iname "*html" | wc -l
650
```

The data used above can be found at https://github.com/tclssg/benchmark-data.

The command `memusg` is a script from https://gist.github.com/netj/526585.
### Hardware
Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD running Fedora 21 (Linux kernel version 3.18.5-201.fc21.x86_64). The tasks were run with the Firefox web browser open in the background.

### Starpacks

[[Starpack versions|Binaries]] of Tclssg perform worse due to having to repeatedly access template files in the Starpack.
