This page provides a walkthrough to the usage of the **Arcan & Architectural Debt Index** parameterisation.

A video demonstrating usage cases can be found at https://www.youtube.com/watch?v=6RL0qCqZYPM.

For an example based on Sonargraph & Structural Debt Index, check the [_CMD Usage Example: Sonargraph & Structural Debt Index_](https://github.com/tommantonela/Sen4Smells/wiki/CMD-Usage-Example:-Sonargraph-&-Structural-Debt-Index) page.

#### Preparing the files

All the files used in this examples can be found under the folder `sensitivity-analysis-pipeline-demonstration`.

This walkthrough assumes that all needed files were downloaded. Please refer to [Using Sen4Smells in your Java Code
](https://github.com/tommantonela/Sen4Smells/wiki/Using-Sen4Smells-in-your-Java-Code) for more information on how to download and build _Sen4Smells_.

For this example we will be using the following folder:
```
sensitivity-analysis-pipeline-demonstration/test-input-arcan/
├── camel-core-2.2.0_output
│   ├── classCyclesShapeTable.csv
│   ├── classCyclicDependencyMatrix.csv
│   ├── classCyclicDependencyTable.csv
│   ├── CM.csv
│   ├── mas.csv
│   ├── packageCyclesShapeTable.csv
│   ├── packageCyclicDependencyMatrix.csv
│   ├── packageCyclicDependencyTable.csv
│   ├── pkHL.csv
│   ├── PM.csv
│   ├── testADIResults.csv
│   ├── UD.csv
│   ├── UD30.csv
├── camel-core-2.3.0_output
│   ├── classCyclesShapeTable.csv
│   ├── classCyclicDependencyMatrix.csv
│   ├── classCyclicDependencyTable.csv
│   ├── CM.csv
│   ├── mas.csv
│   ├── packageCyclesShapeTable.csv
│   ├── packageCyclicDependencyMatrix.csv
│   ├── packageCyclicDependencyTable.csv
│   ├── pkHL.csv
│   ├── PM.csv
│   ├── testADIResults.csv
│   ├── UD.csv
│   ├── UD30.csv
├── camel-core-2.2.0.jar
├── camel-core-2.3.0.jar
├── camel-core-2.4.0.jar
├── camel-core-2.5.0.jar
├── smellRanking_camel-core-2.2.0_camel-core-2.4.0_smell-instance.txt
├── smell_evolution_arcan__camel-core-2.2.0_camel-core-2.4.0.csv
```
Note that for two versions, the smell information has been already extracted from Arcan, as the `camel-core-2.2.0_output` folder contains the information of version `camel-core-2.2.0.jar`, and `camel-core-2.3.0_output` the information of `camel-core-2.3.0.jar`.

For executing this analysis we will need the following configurations:
```
-path /PATH-TO-DOWNLOADED-FILES/sensitivity-analysis-pipeline-demonstration/test-input-arcan
-index arcan
-sobol
-level package-group
```
Note that:
* We are not specifying the range of versions to consider in the analysis, hence the analysis will be run for all the versions in the folder (i.e. from `camel-core-2.2.0` to `camel-core-2.5.0`).
* We are specifying the level of analysis to `package-group`.

So, the command line invocation will look like:
```
$ java -jar Sen4Smells.jar -path \sensitivity-analysis-pipeline\test-input-arcan -index arcan -sobol -level package-group
```

In the output we will be seeing:

##### Smell Information Extraction

First, the existence of the smell-evolution file will be checked. 
```
16:36:39.741 [main] WARN  smellhistory.SmellEvolution -  Smell Evolution file does not exist 
16:36:39.741 [main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis -  Selected versions to analyse: [camel-core-2.2.0, camel-core-2.3.0, camel-core-2.4.0, camel-core-2.5.0] 

```
As the file did not exist, i.e. the smells have not been previously analysed, the input `.jar` are loaded and analysed using the Arcan tool. Note that for versions `camel-core-2.2.0` and `camel-core-2.3.0`, computation is skipped as the smell information was already computed.

```
[main] INFO  version.VersionADI -   Starting computation for camel-core-2.2.0
[main] INFO  version.VersionADI -   Starting computation for camel-core-2.3.0
[main] INFO  version.VersionADI -   Starting computation for camel-core-2.4.0 
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - ***Start of Terminal Executor***
-projectFolder E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.4.0.jar
-outputDir E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.4.0_output
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - *** args:9***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start graph building*** - E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.4.0.jar
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start Opening Tinkerpop***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph initializated*** - graph:   tinkergraph[vertices:0 edges:0]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph initializated*** - builder: it.unimib.disco.essere.arcan.graphmanager.GraphBuilder@478ee483
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph created from compiled file*** - graph:tinkergraph[vertices:1460 edges:14428]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of graph building***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Creating Output folder***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Created Output Folder***E:\test_arcanSA\sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.4.0_output
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start cycles detection***tinkergraph[vertices:1460 edges:14428]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of cycles detection***tinkergraph[vertices:1792 edges:17110]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start cycles filtering***tinkergraph[vertices:1792 edges:17110]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of cycles filtering***tinkergraph[vertices:1869 edges:17271]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start Unstable dependencies detection***tinkergraph[vertices:1869 edges:17271]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Unstable dependencies detection***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start unstable dependency filtering***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Unstable dependencies filtering***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of Hub-Like dependencies detection***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.asengine.hublikedependency.HubLikePrinter - ***No Hub like Dependency smell detected on class, nothing to print***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Hub-Like dependencies detection***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of Hub-Like dependencies detection***tinkergraph[vertices:1883 edges:17337]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Hub-Like dependencies detection***tinkergraph[vertices:1886 edges:17487]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of MultipleSmells Detection***tinkergraph[vertices:1886 edges:17487]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of MultipleSmells Detection***tinkergraph[vertices:1900 edges:17501]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of index ADI Calculation***tinkergraph[vertices:1900 edges:17501]
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - adi sum of prod: 124771.61211176845
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - adi sum of sum: 64271.65620624123
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - hl: 3 ud: 14 cd: 332 tot: 349 vertex: 341
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of index ADI Calculation***tinkergraph[vertices:1900 edges:17501]
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - ***End of Terminal Executor***
[main] INFO  version.VersionADI -   Starting computation for camel-core-2.5.0 
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - ***Start of Terminal Executor***
-projectFolder \sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.5.0.jar
-outputDir \sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.5.0_output
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - *** args:9***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start graph building*** - \sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.5.0.jar
 [main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start Opening Tinkerpop***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph initializated*** - graph:   tinkergraph[vertices:0 edges:0]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph initializated*** - builder: it.unimib.disco.essere.arcan.graphmanager.GraphBuilder@338494fa
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Graph created from compiled file*** - graph:tinkergraph[vertices:1515 edges:15090]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of graph building***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Creating Output folder***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Created Output Folder***\sensitivity-analysis-pipeline\test-input-arcan\camel-core-2.5.0_output
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start cycles detection***tinkergraph[vertices:1515 edges:15090]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of cycles detection***tinkergraph[vertices:1861 edges:17889]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start cycles filtering***tinkergraph[vertices:1861 edges:17889]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of cycles filtering***tinkergraph[vertices:1939 edges:18058]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start Unstable dependencies detection***tinkergraph[vertices:1939 edges:18058]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Unstable dependencies detection***tinkergraph[vertices:1953 edges:18128]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start unstable dependency filtering***tinkergraph[vertices:1953 edges:18128]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Unstable dependencies filtering***tinkergraph[vertices:1953 edges:18128]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of Hub-Like dependencies detection***tinkergraph[vertices:1953 edges:18128]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Hub-Like dependencies detection***tinkergraph[vertices:1954 edges:18184]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of Hub-Like dependencies detection***tinkergraph[vertices:1954 edges:18184]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of Hub-Like dependencies detection***tinkergraph[vertices:1957 edges:18338]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of package metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of computation of class metrics***
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of MultipleSmells Detection***tinkergraph[vertices:1957 edges:18338]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of MultipleSmells Detection***tinkergraph[vertices:1972 edges:18353]
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***Start of index ADI Calculation***tinkergraph[vertices:1972 edges:18353]
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - adi sum of prod: 141600.71406491444
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - adi sum of sum: 69809.08935106508
[main] INFO  it.unimib.disco.essere.arcan.asindex.SeverityIndex - hl: 4 ud: 14 cd: 346 tot: 364 vertex: 375
[main] INFO  it.unimib.disco.essere.arcan.InterfaceModel - ***End of index ADI Calculation***tinkergraph[vertices:1972 edges:18353]
[main] INFO  it.unimib.disco.essere.arcan.TerminalExecutor - ***End of Terminal Executor***
```

##### Smell History Building

Once the information corresponding to the detected smells is processed, the smell evolution paths will be built and save into a `.csv` file. 

```
[main] INFO  smellhistory.SmellEvolution -  Building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Finish building smell evolution
[main] INFO  smellhistory.SmellEvolution -  Saving smell_evolution
[main] INFO  smellhistory.SmellEvolution -  Finished saving smell_evolution
```

The name of the file will follow the convention: `smell_evolution_INDEX__FIRST-VERSION_LAST-VERSION.csv`, where `INDEX` represents the selected Debt Index (in this case `sonargraph`) and `FIRST-VERSION` and `LAST-VERSION` represent the first and last version analysed (in this case `camel-core-2.2.0` and `camel-core-2.5.0`). Hence, in this case the following file will be created:

```
sensitivity-analysis-pipeline-demonstration/test-input-sonargraph/
├── smell_evolution_arcan__camel-core-2.2.0_camel-core-2.5.0.csv
```

The resulting file will have the following rows:
(The file was truncated in this table)

type | smell | camel-core-2.2.0 | camel-core-2.3.0 | camel-core-2.4.0 | camel-core-2.5.0
| --- | --- | --- | --- | --- | --- |
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_numbaddep | -Infinity | 0.0 | 0.0 | 0.0 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_numofcycle | -Infinity | 0.9 | 0.9 | 0.9 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_pagerank | -Infinity | 0.5 | 0.5 | 0.5 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_totaldep | -Infinity | 0.0 | 0.0 | 0.0 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_numberofverteces | -Infinity | 0.4 | 0.4 | 0.4 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_numsetofelement | -Infinity | 3.0 | 3.0 | 3.0 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_severityscore | -Infinity | 0.1 | 0.15 | 0.15 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.converter.jaxp_totnumofsetofelement | -Infinity | 321.0 | 341.0 | 375.0 | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_numbaddep | 0.0 | 0.0 | -Infinity | -Infinity |
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_numofcycle | 0.9 | 0.9 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_pagerank | 0.55 | 0.55 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_totaldep | 0.0 | 0.0 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_numberofverteces | 0.4 | 0.4 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_numsetofelement | 3.0 | 3.0 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_severityscore | 0.1 | 0.1 | -Infinity | -Infinity | 
cd | org.apache.camel;org.apache.camel.util;org.apache.camel.spi_totnumofsetofelement | 280.0 | 321.0 | -Infinity | -Infinity | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_numbaddep | 0.0 | 0.0 | 0.0 | 0.0 |
cd | org.apache.camel.impl;org.apache.camel.impl.converter_numofcycle | 0.9 | 0.9 | 0.9 | 0.9 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_pagerank | 0.3 | 0.3 | 0.35 | 0.35 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_totaldep | 0.0 | 0.0 | 0.0 | 0.0 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_numberofverteces | 0.25 | 0.25 | 0.25 | 0.25 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_numsetofelement | 2.0 | 2.0 | 2.0 | 2.0 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_severityscore | 0.05 | 0.05 | 0.05 | 0.05 | 
cd | org.apache.camel.impl;org.apache.camel.impl.converter_totnumofsetofelement | 280.0 | 321.0 | 341.0 | 375.0 | 
ud | org.apache.camel.model_numbaddep | 0.95 | 0.95 | 0.95 | 1.0 | 
ud | org.apache.camel.model_numofcycle | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.model_pagerank | 0.7 | 0.75 | 0.8 | 0.8 | 
ud | org.apache.camel.model_totaldep | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.model_numberofverteces | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.model_numsetofelement | 6.0 | 8.0 | 8.0 | 9.0 | 
ud | org.apache.camel.model_severityscore | 0.2 | 0.2 | 0.2 | 0.2 | 
ud | org.apache.camel.model_totnumofsetofelement | 280.0 | 321.0 | 341.0 | 375.0 | 
hl | org.apache.camel.processor_numbaddep | 0.0 | 0.0 | 0.0 | 0.0 |
hl | org.apache.camel.processor_numofcycle | 0.0 | 0.0 | 0.0 | 0.0 | 
hl | org.apache.camel.processor_pagerank | 0.3 | 0.35 | 0.4 | 0.4 | 
hl | org.apache.camel.processor_totaldep | 0.15 | 0.25 | 0.25 | 0.25 | 
hl | org.apache.camel.processor_numberofverteces | 0.0 | 0.0 | 0.0 | 0.0 | 
hl | org.apache.camel.processor_numsetofelement | 28.0 | 29.0 | 30.0 | 31.0 | 
hl | org.apache.camel.processor_severityscore | 0.35 | 0.35 | 0.35 | 0.35 | 
hl | org.apache.camel.processor_totnumofsetofelement | 280.0 | 321.0 | 341.0 | 375.0 | 
ud | org.apache.camel.processor_numbaddep | 0.95 | 0.95 | 1.0 | 1.0 |
ud | org.apache.camel.processor_numofcycle | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.processor_pagerank | 0.8 | 0.85 | 0.9 | 0.9 | 
ud | org.apache.camel.processor_totaldep | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.processor_numberofverteces | 0.0 | 0.0 | 0.0 | 0.0 | 
ud | org.apache.camel.processor_numsetofelement | 6.0 | 8.0 | 9.0 | 10.0 | 
ud | org.apache.camel.processor_severityscore | 0.2 | 0.25 | 0.25 | 0.25 | 
ud | org.apache.camel.processor_totnumofsetofelement | 280.0 | 321.0 | 341.0 | 375.0 | 

Note that:
* Each row represents a combination of a smell with a feature separated by `_`. For example, the last row holds the scores of the `` for the smell ``. 
* Each column represents one of the analysed system versions.
* -Infinity indicates that the corresponding smell was not present in such version. For example, the cycle `org.apache.camel;org.apache.camel.util;org.apache.camel.spi` was only present in versions `camel-core-2.2.0` and `camel-core-2.3.0`.
* Not every feature is relevant for every type of smell. For example, the feature `numberofverteces` is only relevant for `CD` smells, yielding zero values for the other types of smells.

As we are interesting in analysing the Architectural Smells appearing the current version (i.e., the last known
version), and how they affect the Debt Index, we will only keep the smells appearing in such version. As a result, we will be studying the current behaviour of smells as explained through the history of the smell features in the past versions. 

In this particular example, the filtering removes 167 smells that did not appeared in the last version (i.e. `camel-core-2.5.0`).

```
[main] INFO  smellhistory.SmellEvolution - Filtering smells not appearing in the last version
[main] INFO  smellhistory.SmellEvolution - Filtered 167 smells not appearing in camel-core-2.5.0 out of 272
[main] INFO  smellhistory.SmellEvolution - Remaining Smells: 105
```

##### Sensitivity Analysis

First, it will check the selected granularity level. For this example, we selected `package-group`.
```
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis -  The level to analyse was set to package-group 
```
Then, the Sensitivity Analysis starts by selecting the potential smells to analyse. For the particular case of cycles, strategies are adopted to trace the cycles across versions to check those cases in which a specific cycle seems to dissapear, but instead it growed or decreased its size, apparently becoming a different cycle without previous history.
```
[main] INFO  smellhistory.SmellFactory - Preparing smells for Sensitivity Analysis ...
[main] INFO  smellhistory.SmellFactory -  Versions to analyse: [camel-core-2.2.0, camel-core-2.3.0, camel-core-2.4.0, camel-core-2.5.0] 
[main] INFO  smellhistory.SmellFactory - Smells read: 105
    CD: 88
    UD: 14
    HL: 3
[main] INFO  smellhistory.TimedGraph - Creating timed graph ... for CDs (only)
[main] INFO  smellhistory.TimedGraph - Checking for blanks ...
[main] INFO  smellhistory.TimedGraph - blanks= 0
[main] INFO  smellhistory.TimedGraph - patcheable= 0
```

As the granularity level was set to `package-group`, the smells must be assigned to the top level package they belong to. To that end, the top level packages must be found. For finding the top level packages we selected those packages under the root package that contained at least one Java class. For example, in this case, we looked for packages under `org.apache.camel` having at least one class, which implies that not necessarily the first package under the root was selected. This was the case of `org.apache.camel.component.ref`, in which `org.apache.camel.component` was the first package under `org.apache.camel`, but as it did not contain any class it was not selected.

```
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis - Generating groups by packages (with smells) ...
[main] INFO  smellhistory.SmellEvolution - Getting top level packages for version: camel-core-2.2.0
[main] INFO  smellhistory.SmellEvolution - Getting top level packages with classes inside for: camel-core-2.2.0
[main] INFO  smellhistory.SmellEvolution - Top level packages for: camel-core-2.2.0 21
[main] INFO  smellhistory.SmellEvolution - Getting top level packages for version: camel-core-2.3.0
[main] INFO  smellhistory.SmellEvolution - Getting top level packages with classes inside for: camel-core-2.3.0
[main] INFO  smellhistory.SmellEvolution - Top level packages for: camel-core-2.3.0 22
[main] INFO  smellhistory.SmellEvolution - Getting top level packages for version: camel-core-2.4.0
[main] INFO  smellhistory.SmellEvolution - Getting top level packages with classes inside for: camel-core-2.4.0
[main] INFO  smellhistory.SmellEvolution - Top level packages for: camel-core-2.4.0 22
[main] INFO  smellhistory.SmellEvolution - Getting top level packages for version: camel-core-2.5.0
[main] INFO  smellhistory.SmellEvolution - Getting top level packages with classes inside for: camel-core-2.5.0
[main] INFO  smellhistory.SmellEvolution - Top level packages for: camel-core-2.5.0 23
[main] INFO  sensitivityAnalysis.index.PackageSmellGroup - High-level packages for last version= camel-core-2.5.0  [org.apache.camel.component.bean, org.apache.camel.component.browse, org.apache.camel.management, org.apache.camel.processor, org.apache.camel.component.file, org.apache.camel.component.timer, org.apache.camel.component.ref, org.apache.camel.util, org.apache.camel.model, org.apache.camel.view, org.apache.camel.builder, org.apache.camel.component.direct, org.apache.camel.component.properties, org.apache.camel, org.apache.camel.component.language, org.apache.camel.spi, org.apache.camel.converter, org.apache.camel.component.dataset, org.apache.camel.component.seda, org.apache.camel.component.vm, org.apache.camel.component.mock, org.apache.camel.component.log, org.apache.camel.language]
[main] INFO  sensitivityAnalysis.index.PackageSmellGroup - Groups by packages: 23 (448)
[main] INFO  sensitivityAnalysis.index.PackageSmellGroup - Smells inside packages: 448
[main] INFO  sensitivityAnalysis.index.PackageSmellGroup - Total elements (with overlapping): 448
[main] INFO  sensitivityAnalysis.InterfaceSensitivityAnalysis - 	Package smell groups: 23 ...
```

Once everything is set, the actual Sobol analysis starts. First, it will generate the ranges for each smell and feature, and in this particular case, the ranges for each package affected by smells and feature. As it can be observed, there are 9 top level packages that were skipped (e.g. `org.apache.camel.component.vm` and `org.apache.camel.component.seda`), as they either, were not affected by any smell, or the smells affecting it did not suffer modifications across versions. As a result, for those packages, the sensitivity analysis cannot be run. 

In the case no package (or smell) survived the filtering, no sampling will be possible and the execution will end.

```
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - SENSITIVITY ANALYSIS - default
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - ===============================
[main] INFO  sensitivityAnalysis.sobol.SAnalysis - 1. Generating parameters (2) and ranges ...
[main] INFO  sensitivityAnalysis.sobol.SAnalysis -         output file-->  \sensitivity-analysis-pipeline\test-input-sonargraph\sa\parameters.txt
...
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd48   0.15  0.6  7.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd69   0.15  0.55  6.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd92   0.15  0.5  6.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd102   0.2  0.65  8.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd71   0.2  0.7  9.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd39   0.2  0.7  7.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd38   0.15  0.3  3.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd78   0.15  0.6  5.0 375.0
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.model 7.999999999999999 384.0000000000001
...
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMinValue smell: cd85   0.15  0.6  7.0 341.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMinValue smell: cd92   0.15  0.5  6.0 341.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd85   0.15  0.6  7.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd92   0.15  0.5  6.0 375.0
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.component.direct 131.9648093841642 168.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMinValue smell: cd19   0.15  0.55  7.0 341.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMinValue smell: cd47   0.05  0.25  2.0 341.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMinValue smell: cd102   0.2  0.65  8.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd19   0.15  0.6  7.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd47   0.05  0.3  2.0 375.0
[main] DEBUG sensitivityAnalysis.index.ArcanIndex -     getMaxValue smell: cd102   0.2  0.65  8.0 375.0
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.component.properties 7.331378299120234 277.3333333333333
...
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.component.dataset Infinity 4.94066E-319
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.component.seda Infinity 4.94066E-319
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	range for org.apache.camel.component.vm Infinity 4.94066E-319
[main] DEBUG sensitivityAnalysis.sobol.SAnalysis - 	skipped: 9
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
[main] INFO  sensitivityAnalysis.sobol.DefaultSA - Elapsed time: 49 seconds.
[main] INFO  sensitivityAnalysis.sobol.SobolMOEAImpl - Generating ranking of elements (Sobol)...
```
The pipeline generates two outputs. In the standard output we will see the ranked smells (or packages or smell types according to the selected granularity analysis) according to their total effect size. In this case, as we could only analyse the effect of only one smell, only one smell is printed.
```
======================================
Top 10 ranked list of affected elements

1. org.apache.camel.builder
2. org.apache.camel
3. org.apache.camel.processor
4. org.apache.camel.model
5. org.apache.camel.component.bean
6. org.apache.camel.management
7. org.apache.camel.converter
8. org.apache.camel.language
9. org.apache.camel.util
10. org.apache.camel.component.file
```
An additional `.csv` file will be created, whose name will follow the convention `smellRanking__FIRST-VERSION_LAST-VERSION_LEVEL.csv`. In this case, the following file will be created:
```
sensitivity-analysis-pipeline-demonstration/test-input-arcan/
├── smellRanking__camel-core-2.2.0_camel-core-2.3.0_smell-instance.csv
```
The file includes:
* _Element_. A Smell identifier, the name of a package or a smell type.
* _Description_. At the `smell-instance` level, the packages affected by the smell.
* _First Order_. Reflect the main effect and measure the fractional contribution of a single variable to the output variance.
* _Confidence First Order_.
* _Total Order_. Consider the main, second-order and also higher-order effects of variables on the output variance.
* _Confidence Total Order_.

For this execution, we will obtain the following file:

element | description | firstOrder | confidenceFirstOrder | totalOrder | confidenceTotalOrder
| --- | --- | --- | --- | --- | --- |
org.apache.camel.builder | null | 0.22898578326832425 | 0.022732984562521447 | 0.22965356581716767 | 0.021658026788569196
org.apache.camel | null | 0.22999746044324668 | 0.021445011944216944 | 0.22923966739192747 | 0.021731192125260246
org.apache.camel.processor | null | 0.13323231354924758 | 0.017087978831856455 | 0.12981730589395157 | 0.016898683777684966
org.apache.camel.model | null | 0.052283619904273056 | 0.010859870670716955 | 0.05252513175685258 | 0.011205143482770278
org.apache.camel.component.bean | null | 0.051009146623490834 | 0.011825874261149094 | 0.05094168288081946 | 0.010909882164842812
org.apache.camel.management | null | 0.04837678067110012 | 0.010764262460501077 | 0.05062729286319534 | 0.010226292671205376
org.apache.camel.converter | null | 0.04955237409039288 | 0.011209685609638592 | 0.050350983782204595 | 0.011114367997861599
org.apache.camel.language | null | 0.04980238493140242 | 0.01120266965296022 | 0.05028508803609821 | 0.011033564082796024
org.apache.camel.util | null | 0.049653608910784124 | 0.011049221574185288 | 0.04783180952321342 | 0.010783207494006027
org.apache.camel.component.file | null | 0.03760786391410382 | 0.010235861774714465 | 0.03975773901076918 | 0.010095913136622637
org.apache.camel.component.properties | null | 0.027489880111206566 | 0.008162654444108138 | 0.02695709456473272 | 0.007953294681990712
org.apache.camel.component.mock | null | 0.02285841947910446 | 0.00799993774855436 | 0.022603217432090594 | 0.0072494490949488915
org.apache.camel.view | null | 0.01457605658451233 | 0.006076324885409222 | 0.014734859307966475 | 0.006172672385521013
org.apache.camel.component.direct | null | 5.018622200502705E-4 | 0.0010857623459526835 | 5.81758087935258E-4 | 0.0010680307530144535
