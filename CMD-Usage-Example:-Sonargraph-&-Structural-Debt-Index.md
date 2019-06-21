This page provides a walkthrough to the usage of the **Sonargraph & Structural Debt Index** parameterisation.

A video demonstrating usage cases can be found at https://www.youtube.com/watch?v=6RL0qCqZYPM.

For an example based on Arcan & Architectural Debt Index, check the [_CMD Usage Example: Arcan & Architectural Debt Index_](https://github.com/tommantonela/Sen4Smells/wiki/CMD-Usage-Example:-Arcan-&-Architectural-Debt-Index) page.

#### Preparing the files

All the files used in this examples can be found under the folder `sensitivity-analysis-pipeline-demonstration`.

This walkthrough assumes that all needed files were downloaded. Please refer to [Using Sen4Smells in your Java Code
](https://github.com/tommantonela/Sen4Smells/wiki/Using-Sen4Smells-in-your-Java-Code) for more information on how to download and build _Sen4Smells_.

For this example we will be using the following folder:
```
sensitivity-analysis-pipeline-demonstration/test-input-sonargraph/
├── hadoop-0.14.0-core_2019-06-18_21-33-29.xml
├── hadoop-0.15.0-core_2019-06-18_21-35-10.xml
├── hadoop-0.16.0-core_2019-06-18_21-37-01.xml
├── hadoop-0.17.0-core_2019-06-18_21-40-32.xml
```

#### Running the command

For executing this analysis we will need the following configurations:
```
-path /PATH-TO-DOWNLOADED-FILES/sensitivity-analysis-pipeline-demonstration/test-input-sonargraph
-index sonargraph
-sobol
-versions hadoop-0.14.0-core_2019-06-18_21-33-29 hadoop-0.15.0-core_2019-06-18_21-35-10
```
Note that:
* We are specifying that only two versions are included in the analysis. 
* As we are not specifying `level` the default `smell-instace` will be used.

So, the command line invocation will look like:
```
$ java -jar Sen4Smells.jar -path \sensitivity-analysis-pipeline\test-input-sonargraph -index sonargraph -versions hadoop-0.14.0-core_2019-06-18_21-33-29 hadoop-0.15.0-core_2019-06-18_21-35-10 -sobol
```
In the output we will be seeing:

##### Smell Information Extraction

First, the existence of the smell-evolution file will be checked. 
```
[main] WARN  smellhistory.SmellEvolution -  Smell Evolution file does not exist
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis -  Selected versions to analyse: [hadoop-0.14.0-core_2019-06-18_21-33-29, hadoop-0.15.0-core_2019-06-18_21-35-10]
```
As the file did not exist, i.e. the smells have not been previously analysed, the input `.xml` are loaded and analysed using the Sonar Integration Access tool. 
```
INFO [main|com.hello2morrow.sonargraph.integration.access.persistence.JaxbAdapter] Using JAXBContext implementation: com.sun.xml.bind.v2.runtime.JAXBContextImpl
```

##### Smell History Building

Once the information corresponding to the detected smells is processed, the smell evolution paths will be built and save into a `.csv` file. 

```
[main] INFO  smellhistory.SmellEvolution -  Building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Finish building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Saving smell_evolution
[main] INFO  smellhistory.SmellEvolution -  Finished saving smell_evolution
```

The name of the file will follow the convention: `smell_evolution_INDEX__FIRST-VERSION_LAST-VERSION.csv`, where `INDEX` represents the selected Debt Index (in this case `sonargraph`) and `FIRST-VERSION` and `LAST-VERSION` represent the first and last version analysed (in this case `hadoop-0.14.0-core_2019-06-18_21-33-29` and `hadoop-0.15.0-core_2019-06-18_21-35-10`). Hence, in this case the following file will be created:

```
sensitivity-analysis-pipeline-demonstration/test-input-sonargraph/
├── smell_evolution_sonargraph__hadoop-0.14.0-core_2019-06-18_21-33-29_hadoop-0.15.0-core_2019-06-18_21-35-10.csv
```

The resulting file will have the following content:

type | smell | hadoop-0.14.0-core_2019-06-18_21-33-29 | hadoop-0.15.0-core_2019-06-18_21-35-10
| --- | --- | --- | --- |
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_structuraldebtindex | 866.0 | 885.0
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_parserdependenciestoremove | 286.0 | 255.0
cd | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util_componentdependenciestoremove | 58.0 | 63.0
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_structuraldebtindex | 26.0 | 26.0  
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_parserdependenciestoremove | 6.0 | 6.0 
cd | org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi_componentdependenciestoremove | 2.0 | 2.0

Note that:
* Each row represents a combination of a smell with a feature separated by `_`. For example, the last row holds the scores of the `componentdependenciestoremove` for the smell `org.apache.hadoop.metrics;org.apache.hadoop.metrics.spi`. 
* Each column represents one of the analysed system versions. 

As we are interesting in analysing the Architectural Smells appearing the current version (i.e., the last known
version), and how they affect the Debt Index, we will only keep the smells appearing in such version. As a result, we will be studying the current behaviour of smells as explained through the history of the smell features in the past versions. In this particular example, the filtering will not have any effect as all discovered smells appear in the last selected version.

```
[main] INFO  smellhistory.SmellEvolution -  Filtering smells not appearing in the last version
```

##### Sensitivity Analysis

First, it will check the selected granularity level. As we did not specified it in the input, the default `smell-instance` was selected.
```
[main] WARN  sensitivityAnalysis.InterfaceSensitivityAnalysis -  The level to analyse is missing. The default smell-instance was selected.
```
Then, the Sensitivity Analysis starts by selecting the potential smells to analyse. For the particular case of cycles, strategies are adopted to trace the cycles across versions to check those cases in which a specific cycle seems to dissapear, but instead it growed or decreased its size, apparently becoming a different cycle without previous history.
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
Once everything is set, the actual Sobol analysis starts.
 As it can be observed from the two smells that were discovered for this two versions, only 1 can be actually analysed. This corresponds to the fact that for the other smell the feature scores across versions did not suffer modifications. As a result, the sensitivity analysis cannot be run. In the case no smell survived the filtering, no sampling will be possible and the execution will end.

```
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - SENSITIVITY ANALYSIS - default
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - ===============================
[main] INFO  sensitivityAnalysis.sobol.SAnalysis - 1. Generating parameters (2) and ranges ...
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         output file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for cd2 0.4 0.4
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for cd1 336.40000000000003 396.90000000000003
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	skipped: 1
```
 Once the ranges are defined, parameters are sampled.
```
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - 2. Sampling parameters (MOEA)...
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     input file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     output file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameterValues.txt
```
```
[main] INFO  sensitivityAnalysis.sobol.SAnalysis - 3. Reading (and evaluating) sampled parameters ...
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         input file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameterValues.txt
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         output file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\objectiveValues.txt
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -   End of model runs
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - 4. Running Sobol (MOEA) ...
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     parameters file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     input file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\objectiveValues.txt
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl -     output file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\sobolIndices.txt
```

Finally, the analysis is done! From experiments with projects with a large number of smells, we observed that the computational efforts required by Sobol might increase rapidly with the number of variables. Hence, more computationally efficient alternatives will be explored in the future.

```
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - == Done!
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - Elapsed time: 3 seconds.
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - Generating ranking of elements (Sobol)...
```
The pipeline generates two outputs. In the standard output we will see the ranked smells (or packages or smell types according to the selected granularity analysis) according to their total effect size. In this case, as we could only analyse the effect of only one smell, only one smell is printed.
```
======================================
Top 1 ranked list of affected elements

1. cd1 org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util
```
An additional `.csv` file will be created, whose name will follow the convention `smellRanking__FIRST-VERSION_LAST-VERSION_LEVEL.csv`. In this case, the following file will be created:
```
sensitivity-analysis-pipeline-demonstration/test-input-sonargraph/
├── smellRanking__hadoop-0.14.0-core_2019-06-18_21-33-29_hadoop-0.15.0-core_2019-06-18_21-35-10_smell-instance.csv
```
The file includes:
* _Element_. A Smell identifier, the name of a package or a smell type.
* _Description_. The packages affected by the smell.
* _First Order_. Reflect the main effect and measure the fractional contribution of a single variable to the output variance.
* _Confidence First Order_.
* _Total Order_. Consider the main, second-order and also higher-order effects of variables on the output variance.
* _Confidence Total Order_.

For this execution, we will obtain the following file:

element | description | firstOrder | confidenceFirstOrder | totalOrder | confidenceTotalOrder
| --- | --- | --- | --- | --- | --- |
cd1 | org.apache.hadoop.conf;org.apache.hadoop.dfs;org.apache.hadoop.filecache;org.apache.hadoop.fs;org.apache.hadoop.io;org.apache.hadoop.io.compress;org.apache.hadoop.io.compress.lzo;org.apache.hadoop.io.compress.zlib;org.apache.hadoop.io.retry;org.apache.hadoop.ipc;org.apache.hadoop.mapred;org.apache.hadoop.mapred.lib;org.apache.hadoop.net;org.apache.hadoop.util | 0.9992403263943789 | 0.03729718563806034 | 0.9992399669769156 | 0.03588585171200465