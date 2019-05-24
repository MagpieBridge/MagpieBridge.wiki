In this tutorial we show you how to integrate a soot-based analysis into IDEs with MagpieBridge

The tutorial project can be found on [`https://github.com/MagpieBridge/Tutorial1.git`](https://github.com/MagpieBridge/Tutorial1)

1. Create an empty maven project
2. Add dependencies as specified in this [pom.xml](https://github.com/MagpieBridge/Tutorial1/blob/master/pom.xml)
3. Create a main class [``HelloWorld.java``](https://github.com/MagpieBridge/Tutorial1/blob/master/src/main/java/HelloWorld.java) which creates an instance of `magpiebridge.core.MagpieServer`. The main method should look like this. It adds a `magpiebridge.projectservice.java.JavaProjectService` and a `SimpleServerAnalysis` to the server. `JavaProjectService` is used for resolving source code path and library code path of a Java project. 
~~~
    MagpieServer server = new MagpieServer();
    String language = "java";
    IProjectService javaProjectService = new JavaProjectService();
    server.addProjectService(language, javaProjectService);
    ServerAnalysis analysis = new SimpleServerAnalysis();
    server.addAnalysis(language, analysis);
    server.launchOnStdio();
~~~

4. Create a class [`SimpleTransformer.java`](https://github.com/MagpieBridge/Tutorial1/blob/master/src/main/java/SimpleTransformer.java) which performs a very simple intra-procedural [Taint Analysis](https://github.com/MagpieBridge/Tutorial1/blob/master/src/main/java/TaintAnalysis.java) using soot. 
The results of the analysis must implement `magpiebridge.core.AnalysisResult`, see [`Result.java`](https://github.com/MagpieBridge/Tutorial1/blob/master/src/main/java/Result.java). The source code position from wala is preserved in each corresponding Jimple Unit in form of Tag. Use the following lines to get the source code position of a Jimple Unit.
~~~ 
    Unit n = ...;
    PositionInfoTag tag = (PositionInfoTag) n.getTag("PositionInfoTag");
    Position stmtPos = tag.getPositionInfo().getStmtPosition();
~~~ 

5. Create a class [`SimpleServerAnalysis.java`](https://github.com/MagpieBridge/Tutorial1/blob/master/src/main/java/SimpleServerAnalysis.java) which implements `magpiebridge.core.ServerAnalysis`. You need the following lines to parse java source code and load classes into the Scene.
~~~
    WalaClassLoader loader = new WalaClassLoader(srcPath, libPath, null);
    List<SootClass> sootClasses = loader.getSootClasses();
    JimpleConverter jimpleConverter = new JimpleConverter(sootClasses);
    jimpleConverter.convertAllClasses(); 
~~~

6. In `SimpleServerAnalysis.java`, add a `SimpleTransformer` instance to the corresponding soot pack "jtp", for inter-procedural analysis add it to "wjtp". Run the corresponding soot packs. 
~~~
    Transform transform = new Transform("jtp.analysis", t);
    PackManager.v().getPack("jtp").add(transform);
    PackManager.v().runBodyPacks();
~~~

7. Use maven shade plugin to build a jar file, specify `HelloWorld` as mainClass in the [pom.xml](https://github.com/MagpieBridge/Tutorial1/blob/master/pom.xml).

8. `mvn install` in the project root. 

9. A jar file will be created in the `target` directory. If you built the tutorial project, it is `HelloWorld-1.0-SNAPSHOT.jar`. 

10. Use this jar file as langauge server in IDEs.
