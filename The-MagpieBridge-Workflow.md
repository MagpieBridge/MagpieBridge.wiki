MagpieBridge uses the Language Server Protocol to integrate program analyses into editor and IDE clients. MagpieBridge is implemented using the Eclipse LSP4J LSP implementation based on JSON-RPC, but MagpieBridge hides LSP4J details and
presents an interface in terms of high-level analysis abstractions. The overall workflow is shown in the following figure.

<p align="center">
    <img src="https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/workflow.PNG" width="800">
</p>