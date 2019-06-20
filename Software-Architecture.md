The main contribution of _Sen4Smells_ is the assistance for engineers to interpret DI metrics in terms of problematic AS
and system packages, as indicators of system quality trends. _Sen4Smells_ is designed as a pipeline architecture with three
stages, as shown in the following Figure:

![Tool Pipeline](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/general_pipeline.png)

### Smell Information Extraction

This stage processes a sequence of Java system versions for the project under analysis, in order to detect instances of AS and to compute features associated to these Architectural Smells. The system versions (project files) to analyze are provided as input by the tool user. We assume she/he is looking for design problems at the current version (i.e., the latest provided version). The version processing is delegated to wrappers of existing tools. The user also specifies the debt index to be used. The tool already provides two instatiations for two Debt Indexes, namely ADI (Architecture Debt Index) and SDI (Structural Debt Index).

### Smell History Building
This stage builds the evolution history of the different AS across the range of versions. This evolution history can be seen as a matrix, in which each column represents a version at time t and each row represents a smell instance. As each row is the combination of a smell and a feature, the cells of the matrix keep the values of the smell features across versions. This way, we can trace paths of smell variations over time. Note that the user’s focus is on AS appearing in the current version (i.e., the last known version), whose behavior can be explained through the history of the smell features in past versions. Once computed, the evolution history of the AS is stored in a CSV file to be processed by the Sensitivity Analysis.

### Sensitivity Analysis
This final stage takes as input the smell evolution paths and the chosen Debt Index to report a ranking of smells (or other system elements) to the user. Given a Debt Index formulation, we see it as a black-box model that relates inputs (the feature values) to a numeric output (the index value for each system version). This model is exercised with the Sobol method, which is a global Sensitivity Analysis method for measuring the contribution of the inputs to the output variance (other SA methods are also possible). As a result, a sensitivity score (also known as Sobol index) is assigned to each AS. The higher the smell score, the higher the chance that variations in the DI are due to that smell. Thus, we interpret the score as the architecture sensitiveness of each smell regarding the whole system design.
The SA can be performed at the level of AS (which is a fine-grained level) but also at other granularity levels. For instance, the user can be interested in grouping the AS according to the system packages or smell types. In the former case, the smell features are grouped accordingly, and the SA returns a ranking of critical packages. In terms of the tool concepts, this means that the DI can be decomposed using different criteria, and then adjust the SA processing.

During the execution of this stage, several auxiliary files will be created:
* _parameters_. Each variable (smell) and its range of value.
* _parameterValues_. The values sampled by the sensitivity method for the parameters.
* _objectiveValues_. The global Debt Index scores computed out of the parameter values.
* _sobolIndices_. The Sobol indices for the parameter and objective values.
All files will be deleted before finishing the execution.

#### Index Decomposition Strategy
For analyzing DI values, we propose a decomposition of the (global) index formula into its constituent parts. These parts
(or elements) can refer to different granularity levels, namely:

1. The Architectural Smells themselves (bottom level).
2. Groups of Architectural Smells using a predefined criterion. 

For example, we might group the Architectural Smells based on either their type or the package structure of the system. At each level, the corresponding elements are characterized by the features of the index formula, which altogether provide index values for the elements. The decomposition strategy is sketched in the following Figure, with an example of an intermediate level of Architectural Smells grouping.

![](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/di-decompapproach.png)

From a temporal perspective, our strategy looks at the index values over a range of system versions, independently of
the granularity level under consideration. This way, we can analyze trends in the evolution of Architectural Smells, or in the evolution of packages (as groups of Architectural Smells). Departing from the index decomposition, the elements at each level are seen as variables whose values follow a particular distribution over time. These distributions are fed into the Sensitivity Analysis for interpreting the Debt Index.

##### Background

For additional information see:
* [Architectural Smells](https://ieeexplore.ieee.org/abstract/document/8530719/)
* [SonarGraph](https://www:hello2morrow:com/products/sonargraph)
* [Arcan](http://essere.disco.unimib.it/wiki/arcan)