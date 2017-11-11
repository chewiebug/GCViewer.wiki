## Some interesting links concerning garbage collection

### Know how about java gc
#### Sun / Oracle / OpenJDK
##### General knowledge about
[Javaworld article](http://www.javaworld.com/javaworld/jw-01-2002/jw-0111-hotspotgc.html) rather old but generations well explained  
[Sun's memory management white paper](http://www.oracle.com/technetwork/java/javase/tech/memorymanagement-whitepaper-1-150020.pdf) lots of background knowledge but only up to java 1.5  
[Oracle's tuning guide for java 6](http://www.oracle.com/technetwork/java/javase/gc-tuning-6-140523.html) extensive information on all gc algorithms including recommendations (except G1)  
[Angelika Langer's article on garbage collection algorithms (German)](http://www.angelikalanger.com/Articles/EffectiveJava/26.GarbageCollection/26.GarbageCollection.html) in depth information on gc algorithms written in German  
[Angelika Langer's article on 'Garbage Collection Tuning' (German)](http://www.angelikalanger.com/Articles/EffectiveJava/27.GCTuning/27.GCTuning.html) helpful information on tuning goals and how to achieve them in German    
[How to tame java GC pauses? (Alexay Ragozin)](http://java.dzone.com/articles/how-tame-java-gc-pauses) Tuning of large heaps (16GB and larger) using CMS
##### G1 algorithm
[Eric Bruno (Dr. Dobb's) explains G1](http://drdobbs.com/jvm/219401061) how does G1 work?  
[g1gc logs - basic - how to print and how to understand](https://blogs.oracle.com/g1gc/entry/g1gc_logs_how_to_print) Interpretation of `-XX:+PrintGCDetails` G1 gc logs (blog article by yu zhang)  
[g1gc logs - Ergonomics -how to print and how to understand](https://blogs.oracle.com/g1gc/) Interpretation of `-XX:+PrintAdaptivePolicy` (blog article by Monica Beckwith)  
[Monika Beckwith's presentation at JavaONE 2013 on G1](http://de.slideshare.net/MonicaBeckwith/con5497) Garbage-First Collector: Current and Future Adaptability and Ergonomics (including tuning tips)  
[Garbage First Garbage Collector Tuning](http://www.oracle.com/technetwork/articles/java/g1gc-1984535.html) official tuning guide for G1 collector by Monica Beckwith  
#### IBM JVM
[IBM Java Garbage Collection tuning by Chris Bailey](http://www-01.ibm.com/support/docview.wss?uid=swg27013824&aid=1)  
### Oracle / OpenJDK JVM options
[Alexey Ragozin's blog](http://blog.ragozin.info/2011/09/hotspot-jvm-garbage-collection-options.html) JVM garbage collection options cheat sheet very clearly laid out (including G1 options)  
[options for performance tuning](http://www.techpaste.com/2012/02/java-command-line-options-jvm-performance-improvement/) Nicely commented list of command line options for Oracle JDK on techpaste.com  
[Oracle's list of -XX options](http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html) includes defaults per option  
[tagtraum industries list of vm flags](http://tagtraum.com/gcviewer-vmflags.html) The initial developer of GCViewer collected quite a few vm options (up to java 1.5)
[Unified JVM logging](http://openjdk.java.net/jeps/158) New logging system introduced with JDK 9
[Unified Logging in Java 9 with the -Xlog option](https://blog.codefx.org/java/unified-logging-with-the-xlog-option/) Some help on using / configuring unified logging

### (other) Tools
[gceasy](http://gceasy.io) - cloud gc analyser including recommendations on how to tune the application
[fasterj](http://fasterj.com/tools/gcloganalysers.shtml) - list of links to other gc log analysers.  
[IBM's Garbage Collection and Memory Visualizer](http://www.ibm.com/developerworks/java/jdk/tools/gcmv/) very powerful analyser - doesn't support detailed G1 log files yet (only basic G1 logs [-verbose:gc or -XX:+PrintGC] as of 01/21/2012)  