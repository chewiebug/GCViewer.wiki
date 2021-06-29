# Some interesting links concerning garbage collection

## Know how about java gc
### Sun / Oracle / OpenJDK
#### General knowledge about
* [GC algorithms basics](https://plumbr.io/handbook/garbage-collection-algorithms) nice explanation of gc algorithms on plumbr.io
* [Oracle Java Magazine: Understanding the JDK’s New Superfast Garbage Collectors](https://blogs.oracle.com/javamagazine/understanding-the-jdks-new-superfast-garbage-collectors)
* [Angelika Langer's article on garbage collection algorithms (German)](http://www.angelikalanger.com/Articles/EffectiveJava/26.GarbageCollection/26.GarbageCollection.html) in depth information on gc algorithms written in German
* [Angelika Langer's article on 'Garbage Collection Tuning' (German)](http://www.angelikalanger.com/Articles/EffectiveJava/27.GCTuning/27.GCTuning.html) helpful information on tuning goals and how to achieve them in German
* [Articles related to garbage collection (Alexay Ragozin)](https://blog.ragozin.info/p/garbage-collection.html) Some interesting articles about java garbage collection (mainly CMS)
* [Unified JVM logging](http://openjdk.java.net/jeps/158) New logging system introduced with JDK 9
* [Unified Logging in Java 9 with the -Xlog option](https://blog.codefx.org/java/unified-logging-with-the-xlog-option/) Some help on using / configuring unified logging
* [Java GC Causes Distilled](https://dzone.com/articles/java-gc-causes-distilled) Description for gc causes
#### Tuning Guides
* [HotSpot Virtual Machine Garbage Collection Tuning Guide java 11](https://docs.oracle.com/en/java/javase/11/gctuning/index.html) extensive information on all gc algorithms including recommendations
* [HotSpot Virtual Machine Garbage Collection Tuning Guide java 8](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/) extensive information on all gc algorithms including recommendations
* [HotSpot JVM Performance Tuning Guidelines (Ionut Balosin)](https://ionutbalosin.com/2020/01/hotspot-jvm-performance-tuning-guidelines/) nice list of tuning flags and their description 
#### ZGC algorithm
* [Java's new Z Garbage Collector (ZGC) is very exciting](https://www.opsian.com/blog/javas-new-zgc-is-very-exciting/) Very good introduction into the workings of ZGC
* [ZGC - Low Latency GC for OpenJDK with Stefan Karlsson and Per Liden](https://www.youtube.com/watch?v=tShc0dyFtgw) Very good introduction into the current state of ZGC
#### G1 algorithm
* [G1 Garbage Collector in Action](https://plumbr.io/blog/garbage-collection/g1-garbage-collector-in-action) understand G1 collector logs (plumber.io)
* [Eric Bruno (Dr. Dobb's) explains G1](http://drdobbs.com/jvm/219401061) how does G1 work?
* [Monika Beckwith's presentation at JavaONE 2013 on G1](http://de.slideshare.net/MonicaBeckwith/con5497) Garbage-First Collector: Current and Future Adaptability and Ergonomics (including tuning tips)
* [Garbage First Garbage Collector Tuning](http://www.oracle.com/technetwork/articles/java/g1gc-1984535.html) official tuning guide for G1 collector by Monica Beckwith
#### Shenandoah algorithm
* [Shenandoah GC wiki](https://wiki.openjdk.java.net/display/shenandoah/Main) Some information about the Shenandoah gc algorithm
* [JEP 189 Shenandoah](http://openjdk.java.net/jeps/189) An ultra-low-pause-time garbage collector
#### Oracle / OpenJDK JVM options
* [Oracle's list of -XX options](http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html) includes defaults per option
* [options for performance tuning](http://www.techpaste.com/2012/02/java-command-line-options-jvm-performance-improvement/) Nicely commented list of command line options for Oracle JDK on techpaste.com
* [Alexey Ragozin's blog](http://blog.ragozin.info/2011/09/hotspot-jvm-garbage-collection-options.html) JVM garbage collection options cheat sheet very clearly laid out (including G1 options)
* [tagtraum industries list of vm flags](http://tagtraum.com/gcviewer-vmflags.html) The initial developer of GCViewer collected quite a few vm options (up to java 1.5)
### IBM JVM
* [IBM Java Garbage Collection tuning by Chris Bailey](http://www-01.ibm.com/support/docview.wss?uid=swg27013824&aid=1)
## (other) Tools
* [fasterj](http://fasterj.com/tools/gcloganalysers.shtml) list of links to other gc log analysers.
* [gceasy](http://gceasy.io) cloud gc analyser including recommendations on how to tune the application
* [gcplot](https://gcplot.com/) All-in-one JVM GC Logs Analyzer (uses GCViewer internally)
* [IBM's Garbage Collection and Memory Visualizer](http://www.ibm.com/developerworks/java/jdk/tools/gcmv/) very powerful analyser - doesn't support detailed G1 log files yet (only basic G1 logs [-verbose:gc or -XX:+PrintGC] as of 01/21/2012)