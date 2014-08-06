## 500 small input files test

```
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  47.58s user 5.06s system 66% cpu 1:19.43 total
memusg: peak=73800
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  47.56s user 5.08s system 62% cpu 1:24.48 total
memusg: peak=73812
$ time memusg ./ssg.tcl build benchmark1/input
[...]
memusg ./ssg.tcl build benchmark1/input  47.82s user 5.00s system 58% cpu 1:29.92 total
memusg: peak=73788
$ find benchmark1/input/pages -type f | wc -l
500
$ find benchmark1/output -type f -iname "*html" | wc -l
650
```

The command `memusg` above is a script from https://gist.github.com/netj/526585. The relative high memory usage is due to Tclssg preloading all input files.
### Hardware
Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD.