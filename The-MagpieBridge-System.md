MagpieBridge needs to support various analysis tools that were built on top of different frameworks, e.g., TAJ, Andromeda and HybriDroid use WALA, while CogniCrypt, FlowDroid and DroidSafe rely on Soot and many other analyses are based on Doop. These analysis frameworks have different IRs, which MagpieBridge needs to use to generate analysis results. One key requirement for all the frameworks supported by MagpieBridge is very precise source-code mappings, since in LSP all the messages communicate using starting and ending line and column numbers. The following figure shows how MagpieBridge achieves this requirement for analyses based on different frameworks for analyzing Java applications. 

<p align="center">
    <img src="https://github.com/MagpieBridge/MagpieBridge/blob/master/doc/system.PNG">
</p>
