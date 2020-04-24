In this tutorial we will extend the code from Tutorial 2 to write a trace file that can be used to visualize the client server communication using the [LSP Inspector](https://microsoft.github.io/language-server-protocol/inspector/). Then we will also add our own logger, that can be used to log messages in our own custom format.

To add the tracing, all we need to do is to create a `PrintWriter`that specifies, where the log is written to and add it to our [ServerConfiguration](https://github.com/MagpieBridge/MagpieBridge/blob/develop/src/main/java/magpiebridge/core/ServerConfiguration.java) in [TutorialMain.java](https://github.com/jonasmanuel/Tutorial4/blob/master/src/main/java/TutorialMain.java):

~~~
    try {
      File logFile = Files.createTempFile("magpie_server_trace", ".lsp").toFile();
      defaultConfig.setLSPMessageTracer(new PrintWriter(logFile));
    } catch (IOException e) {
      ...
    }
~~~~

Once the server is started, there will now be a log file created in the temp directory. When the file is finished, it can be openened with the web based [LSP Inspector](https://microsoft.github.io/language-server-protocol/inspector/) to visualize the requests and responses exchanged between the client and the server:

![lspInspector screenshot](https://github.com/jonasmanuel/Tutorial4/blob/master/lspInspector.png)

An example trace file is available here: [magpie_server_trace.lsp](https://raw.githubusercontent.com/jonasmanuel/Tutorial4/master/magpie_server_trace.lsp)

The finished code can be downloaded at [Tutorial4](https://github.com/jonasmanuel/Tutorial4)