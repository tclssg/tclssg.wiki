Data files are files stored in the directory `$inputDir/data/`.  You can use them to generate pages from JSON, CSV, Tcl list, and other data with [[macros]].  To get the contents of a data file in a macro, do

```none
<% set data [db input get data/filename.ext raw] %>
```