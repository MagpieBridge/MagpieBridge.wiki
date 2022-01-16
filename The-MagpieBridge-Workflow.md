MagpieBridge uses the Language Server Protocol to integrate program analyses into editor and IDE clients. MagpieBridge is implemented using the Eclipse LSP4J LSP implementation based on JSON-RPC, but MagpieBridge hides LSP4J details and
presents an interface in terms of high-level analysis abstractions. The overall workflow is shown in the following figure.

<p align="center">
    <img src="https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/workflow.PNG" width="800">
</p>

## MagpieBridge is **more** than a language server implementation. 
It is tailored to whole-program analyses and it allows the user to have control over the analysis that runs on the MagpieServer. Instead of triggering the analysis based on user interactions (open a source file, edit a file, save a file) in the clients, we would like to allow the user to have more control over the analysis, such as   control the timing when the analysis should be started by herself. Even more, we would like to support the user to configure the analysis by herself. However, this cannot be achieved by only using the language server protocol, because it doesn't allow to change the look of clients (e.g. add a button, add a widget for configuration).

MagpieBridge decouples this desire from the language server protocol and leverages the fact that every computer should have a browser nowadays and generates an HTML page which allows the user to configure and interact with the analysis. The overall workflow with a customised web interface is shown in the figure below. 
<p align="center">
     <img src="https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/workflow-web.PNG"  width="800">
</p>

The video below also explains the workflow. 

[![UserControl](https://img.youtube.com/vi/h-ShGKY7N1I/0.jpg)](http://www.youtube.com/watch?v=h-ShGKY7N1I)