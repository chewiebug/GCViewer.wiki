## Some interesting links concerning garbage collection

### Know how about java gc
[Sun's memory management white paper](http://java.sun.com/j2se/reference/whitepapers/memorymanagement%5Fwhitepaper.pdf) lots of background knowledge but only up to java 1.5  
[Javaworld article](http://www.javaworld.com/javaworld/jw-01-2002/jw-0111-hotspotgc.html) rather old but generations well explained  
[list of articles on 'stackoverflow.com'](http://stackoverflow.com/questions/858250/java-memory-explained-sun-jvm)  

### JVM options
[tagtraum industries list of vm flags](http://tagtraum.com/gcviewer-vmflags.html) The initial developer of GCViewer collected quite a few vm options (up to java 1.5)  
[Alexey Ragozin's blog](http://blog.ragozin.info/2011/09/hotspot-jvm-garbage-collection-options.html) JVM garbage collection options cheat sheet very clearly laid out (including G1 options)

### (other) Tools
[IBM's Garbage Collection and Memory Visualizer](http://www.ibm.com/developerworks/java/jdk/tools/gcmv/) very powerful analyser - doesn't support G1 log files yet (as of 01/21/2012)