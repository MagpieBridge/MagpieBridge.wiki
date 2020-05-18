The class `ServerConfiguration` allows user to configure the timing when `MagpieServer` should run registered analysis. 

## 1. Configure when analysis should be triggered
The `MagpieServer` allows multiple ways when analysis should be triggered based on user actions in the clients (IDE/Editors). The user actions are based on what the language server protocol supports. 
- `doAnalysisByOpen`: analysis will be triggered when the user opens a source file for the first time in a project. This is by default **true**. To turn it off, use the following code.
```java
    ServerConfiguration config = new ServerConfiguration();
    config.setDoAnalysisByOpen(false);
    MagpieServer server = new MagpieServer(config);
```
- `doAnalysisBySave`: analysis will be triggered whenever the user saves a source file. This is by default **true**. Tu turn it off, use the following code.
```java
    ServerConfiguration config = new ServerConfiguration();
    config.setDoAnalysisBySave(false);
    MagpieServer server = new MagpieServer(config);
```
- `doAnalysisByIdle`: analysis will be triggered whenever the user is idle (doing nothing in the IDEs) for a given time period. This is by default **false**. The following code turns this option on and the analysis will be triggered when the user is idle for 5 minutes in the IDEs. 
```java
    ServerConfiguration config = new ServerConfiguration();
    config.setDoAnalysisByIdle(true, 5 * 60 * 1000);
    MagpieServer server = new MagpieServer(config);
```
 
## 2. Configure the configuration and controller page 
Above you have learned that `MagpieServer` automatically runs the analysis based on user actions. However, sometimes we would like to allow the user to control when the analysis should be started. Even more, we would like to let the user to configure the analysis by herself. MagpieBridge leverages the fact that every computer should have a browser nowadays and generates a HMTL page which allows the user to configure and interact with the anaylsis. An example page for a Tool A 
![configurationPage](https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/configurationPage.PNG)
 
## 3. Configure code actions attached to diagnostics
 
## 4. Configure LSP Message Tracer
