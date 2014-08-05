106 small files test.

```
$ time memusg ./ssg.tcl build ./benchmark/input
[...]
memusg ./ssg.tcl build ./benchmark/input  8.34s user 0.95s system 66% cpu 13.883 total
memusg: peak=13176
$ time memusg ./ssg.tcl build ./benchmark/input
[...]
memusg ./ssg.tcl build ./benchmark/input  8.29s user 0.96s system 70% cpu 13.208 total
memusg: peak=13180
$ time memusg ./ssg.tcl build ./benchmark/input
[...]
memusg ./ssg.tcl build ./benchmark/input  8.30s user 0.97s system 68% cpu 13.570 total
memusg: peak=13164
```
Above `memusg` is the script from https://gist.github.com/netj/526585.

Hardware: Lenovo Thinkpad T400 with a Core 2 Duo P8400 CPU, 4 GB RAM and an Intel 330 series SSD.