![](https://raw.githubusercontent.com/beaucronin/sunshine/master/images/cesm_flow.png)

The process by which CESM prepares a model for execution is complex, using a mixture of CSH scripts, Perl scripts, and XML configuration settings. There are three basic reasons for this complexity:

1. CESM is a combination of many different model components, each of which requires its own build and configuration.
2. CESM allows for very many different kinds of modeling runs to be performed, including with different model components and resolutions.
2. CESM provides supports great flexibility in execution environment, including compilers, support libraries, processor architecture, operating system, etc.

Of these three sources of complexity, only the first is relevant in our situation. For this reason, it may be a good idea at some point to replace the configuration system with a stripped-down version. 