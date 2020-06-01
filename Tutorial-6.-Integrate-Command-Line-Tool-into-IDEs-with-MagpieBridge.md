To integrate a CLI tool X, you need to implement the `getCommand`, `convertToolOutput` and `analysis` methods in [ToolAnalysis](https://github.com/MagpieBridge/MagpieBridge/blob/develop/src/main/java/magpiebridge/core/ToolAnalysis.java) interface.
```java
class MyTool implements ToolAnalysis{
   Stream<String> lines = null;

   @Override
   public String[] getCommand(){
   //TODO: You should give the command line for executing the tool X. 
   //This method will be used in the default method runCommand or runCommandAndReturnOutput 
   }

   @Override
   public Collection<AnalysisResult> convertToolOutput(){
   //TODO: Here you should convert the results of the tool X to a list of AnalysisResult objects. 
   //This method should be used in the analyze method to forward the results to the MagpieServer. 
   lines.foreach(line->{
    //TODO: Convert each line of output to AnalysisResult
    });
   }

   @Override
    public void analyze(
      Collection<? extends Module> files, AnalysisConsumer consumer, boolean rerun) {
      //TODO: call either the default method runCommand or runCommandAndReturnOutput of the ToolAnalysis interface.
      String projectRootPath=...
      this.lines = this.runCommandAndReturnOutput (new File(projectRootPath));
      //TODO: 
      if (consumer instanceof MagpieServer) {
         MagpieServer server = (MagpieServer) consumer;
         Collection<AnalysisResult> results = convertToolOutput();
         server.consume(results, source());
      }
    }

}
```
An example for integrating the facebook infer analyzer can be found [here](https://github.com/MagpieBridge/InferIDE/blob/master/src/main/java/magpiebridge/finfer/InferServerAnalysis.java).

