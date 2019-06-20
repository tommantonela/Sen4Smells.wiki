This page provides a walkthrough to two usage examples. One for each available parameterisations.

A video demonstrating usage cases can be found at https://youtu.be/XKmj7RQRvn4.

All the files used in this examples can be found under the folder `sensitivity-analysis-pipeline-demonstration`.

This walkthrough assumes that all needed files were downloaded. Please refer to [Using Sen4Smells in your Java Code
](https://github.com/tommantonela/Sen4Smells/wiki/Using-Sen4Smells-in-your-Java-Code) for more information on how to download and build _Sen4Smells_.

### SonarGraph & Structural Debt Index Example

For this example we will be using the following files:
```
sensitivity-analysis-pipeline-demonstration/test-input-sonargraph/
├── hadoop-0.14.0-core_2019-06-18_21-33-29.xml
├── hadoop-0.15.0-core_2019-06-18_21-35-10.xml
├── hadoop-0.16.0-core_2019-06-18_21-37-01.xml
├── hadoop-0.17.0-core_2019-06-18_21-40-32.xml
```

For executing this analysis we will need the following configurations:
```
-path /PATH-TO-DOWNLOADED-FILES/sensitivity-analysis-pipeline-demonstration/test-input-sonargraph
-index sonargraph
-sobol
-versions hadoop-0.14.0-core_2019-06-18_21-33-29 hadoop-0.15.0-core_2019-06-18_21-35-10
```
Note that we are specifying that only two versions are included in the analysis. As we are not specifying `level` the default `smell-instace` will be used.

So, the command line invocation will look like:
```
$ java -jar ArchitecturalDebtSensitivityAnalysis-1.0.0-runnable.jar -path E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph -index sonargraph -versions hadoop-0.14.0-core_2019-06-18_21-33-29 hadoop-0.15.0-core_2019-06-18_21-35-10 -sobol
```
In the output we will be seeing:

##### Smell Information Extraction

```
[main] WARN  smellhistory.SmellEvolution -  Smell Evolution file does not exist
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis -  Selected versions to analyse: [hadoop-0.14.0-core_2019-06-18_21-33-29, hadoop-0.15.0-core_2019-06-18_21-35-10]
```


```
INFO [main|com.hello2morrow.sonargraph.integration.access.persistence.JaxbAdapter] Using JAXBContext implementation: com.sun.xml.bind.v2.runtime.JAXBContextImpl
```
##### Smell History Building

```
[main] INFO  smellhistory.SmellEvolution -  Building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Finish building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Saving smell_evolution
[main] INFO  smellhistory.SmellEvolution -  Finished saving smell_evolution
```

type | smell | hadoop-0.14.0-core_2019-06-18_21-33-29 | hadoop-0.15.0-core_2019-06-18_21-35-10
| --- | --- | --- | --- |
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_structuraldebtindex | 866.0 | 885.0
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_parserdependenciestoremove | 286.0 | 255.0
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_componentdependenciestoremove | 58.0 | 63.0
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_structuraldebtindex | 26.0 | 26.0  
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_parserdependenciestoremove | 6.0 | 6.0 
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_componentdependenciestoremove | 2.0 | 2.0


##### Sensitivity Analysis
```
[main] WARN  sensitivityAnalysis.InterfaceSensitivityAnalysis -  The level to analyse is missing. The default smell-instance was selected.
```
```
[main] INFO  smellhistory.SmellEvolution -  Filtering smells not appearing in the last version
```
```
[main] INFO  smellhistory.SmellFactory -  Preparing smells for Sensitivity Analysis ...
[main] INFO  smellhistory.SmellFactory -   Versions to analyse: [hadoop-0.14.0-core_2019-06-18_21-33-29, hadoop-0.15.0-core_2019-06-18_21-35-10]
[main] INFO  smellhistory.SmellFactory - Smells read: 2
    CD: 2
    UD: 0
    HL: 0
[main] INFO  smellhistory.TimedGraph - Creating timed graph ... for CDs (only)
[main] INFO  smellhistory.TimedGraph - Checking for blanks ...
[main] INFO  smellhistory.TimedGraph - blanks= 0
[main] INFO  smellhistory.TimedGraph - patcheable= 0
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis - Generating groups by individual smells ...
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis -     Individual smell groups: 2
```
```
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - SENSITIVITY ANALYSIS - default
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - ===============================
[main] INFO  sensitivityAnalysis.sobol.SAnalysis - 1. Generating parameters (2) and ranges ...
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         output file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
```
```
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - 2. Sampling parameters (MOEA)...
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     input file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     output file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameterValues.txt
```
```
[main] INFO  sensitivityAnalysis.sobol.SAnalysis - 3. Reading (and evaluating) sampled parameters ...
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         input file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameterValues.txt
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         output file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\objectiveValues.txt
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -   End of model runs
```
```
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - 4. Running Sobol (MOEA) ...
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     parameters file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     input file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\objectiveValues.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     output file-->  E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-sonargraph\sa\sobolIndices.txt
```
```
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - == Done!
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - Elapsed time: 3 seconds.
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - Generating ranking of elements (Sobol)...
```
```
======================================
Top 1 Ranked List of smells
1. cd1 org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util
```

### Arcan & Architectural Debt Index Example


##### Smell Information Extraction

##### Smell History Building

##### Sensitivity Analysis
