# Development Environment Setup

Summary of setting up a development environment for the non-java-aware people (summarizing in-person help by [@emilmelnikov](https://github.com/emilmelnikov)) during a tiny [ilastik4ij hackathon]().
Following this allows you to conveniently debug the plugin from within IntelliJ.

1. Download and install [IntelliJ IDEA](https://www.jetbrains.com/idea/download)
1. Obtain jdk - I'm using conda to manage my java versions, so
   ```bash
   coda create -n java -c conda-forge openjdk=8 maven
   ```
1. clone the ilastik4ij repo
   ```bash
   git clone https://github.com/ilastik/ilastik4ij
   ```
1. Open IDEA (if you have installed deps via conda, activate the java environment before starting IDEA from the terminal), import project, point to the `ilastik4ij` folder.
1. Get dependency sources and docs: Top right corner of IntelliJ houses the search anything toolbar; type in "Download", choose _Download Sources And Documentation_.
1. Go to _File -> Project Structure_; Click on SDKs, make sure the JAVA 8 sdk is used (for me JDK HOME is `/home/MYUSER/miniconda3/envs/java`).
   Make sure this SDK is selected as project SDK and also check that _Project Language Level_ is _8 ..._.
1. create a new file in `src/main/test/java/org/ilastik/ilastik4ij` called `DebugIJ.java` with the following contents:
   ```java
   package org.ilastik.ilastik4ij;

   import net.imagej.ImageJ;

   public class DebugIJ {
       public static void main(String[] args) {
           ImageJ ij = new ImageJ();
           ij.launch(args);
           ij.log().info("Hello from ilastik4ij!");

           // ij.command().run(IlastikCommand.class, true);
       }
   }
   ```
1. with this file open click on run to create a new run configuration. If you're successful, ImageJ should start up.