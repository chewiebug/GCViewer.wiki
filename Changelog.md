### [GCViewer 1.31-RC2](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC2.zip) (changes since 1.31-RC1)
* Parser improved to reduce amount of unparseable lines -> better accuracy of metrics
* More detailed informations about pause times (min / max / avg)
* More detailed informations about heap usage (total heap / tenured / young / perm)
* CMS GC: initiatingOccupancyFraction in memory tab (start of concurrent collections)
* Parse error dialog is not shown, when logfile is watched
* smaller gcviewer-xxx.jar (*.psd removed)

### [GCViewer 1.31-RC1](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC1.zip) (changes since 1.29)
* option `-XX:+PrintGCDateStamps` is supported
* the following CMS full GCs are recognised: `ParNew (promotion failed)` and `CMS (concurrent mode failure)`
* experimental support for G1 GC algorithm (`-verbose:GC`, but not `-XX:+PrintGCDetails`)
* Needs JVM 1.6 to run (1.4 before)
