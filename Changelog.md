On this page you find the description of all changes in the releases and the binary downloads. If you prefer the source code, the [entry page](https://github.com/chewiebug/GCViewer) of the project gives you access to the latest code in the repository ("zip" button) and the [tags section](https://github.com/chewiebug/GCViewer/tags) allows you to find the source code belonging to the binary files here.
 
### [GCViewer 1.31-RC4](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC4.zip) 11.01.2012 (changes since 1.31-RC3)
* "zero"-point of chart starts with first gc event (not always assumed, that "0" seconds is start)
* new panel showing details about gc pauses found in the log file
* ignore entries made by `-XX:+PrintHeapAtGC`
* ignore entries made by `-XX:+PrintAdaptiveSizePolicy`
* horizontal scrolling in chart with mouse wheel is faster

### [GCViewer 1.31-RC3](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC3.zip) 04.12.2011 (changes since 1.31-RC2)
* More accurate parsing of G1 GC logs
* initiatingOccupancyFraction is calculated for G1 as well
* view settings are remembered between sessions
* new lines allowing more detailed analysis of concurrent collections
  * "concurrent collections": cyan vertical line for every start and pink vertical line for every end of a concurrent collection
  * "initial mark level": yellow line indicating tenured heap usage when concurrent collection starts
* less parser errors shown (detailed heap sizing statements in the of log files ignored)

### [GCViewer 1.31-RC2](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC2.zip) 17.11.2011 (changes since 1.31-RC1)
* new metric `promotion` in memory tab
* Update of version information in about dialog
* about dialog closes when `escape` is pressed

### [GCViewer 1.31-RC1](https://github.com/downloads/chewiebug/GCViewer/gcviewer-1.31-RC1.zip) 05.11.2011 (changes since 1.29)
* option `-XX:+PrintGCDateStamps` is supported
* the following CMS full GCs are recognised: `ParNew (promotion failed)` and `CMS (concurrent mode failure)`
* experimental support for G1 GC algorithm (`-verbose:GC`, but not `-XX:+PrintGCDetails`)
* Parser improved to reduce amount of unparseable lines -> better accuracy of metrics
* More detailed informations about pause times (min / max / avg)
* More detailed informations about heap usage (total heap / tenured / young / perm)
* CMS GC: initiatingOccupancyFraction in memory tab (start of concurrent collections)
* Parse error dialog is not shown, when logfile is watched
* smaller gcviewer-xxx.jar (*.psd removed)
* Needs JVM 1.6 to run (1.4 before)