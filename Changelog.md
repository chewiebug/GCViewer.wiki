[GCViewer 1.31-RC1](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC1.zip) (changes since 1.29)

* option `-XX:+PrintGCDateStamps` is supported
* the following CMS full GCs are recognised: `ParNew (promotion failed)` and `CMS (concurrent mode failure)`
* experimental support for G1 GC algorithm (`-verbose:GC`, but not `-XX:+PrintGCDetails`)
* Needs JVM 1.6 to run (1.4 before)
