The following figure drafts a class diagram of the system, involving the most relevant classes and showing the different extension points of the tool.

![](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/general-classes.png)

[Click here to see the full size figure.](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/general-classes.png?raw=true)

As the Figure shows, there are four extension points. In case an additional index is to be added, both `Version` and `IndexComputation` should be extended. In case an additional type of smell appears, `IndexElement` should also be extended. 

### Version

`Version` can be extended to support the different features and loading options of the selected Debt Index to analyse. Currently, there are two already implemented versions `VersionADI`, which interacts with `Arcan` to compute the Architecture Debt Index features, and `VersionSonargraph` that interacts with `Sonargraph Integration Access` to compute the Structure Debt Index.

![](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/classes-version.png)

### IndexComputation

IndexComputation can be extended to support the different computation mechanisms of the selected Debt Index. In this case `ArcanIndex` and `SonargraphIndex` hold the logic for computing the corresponding Debt Index.

![](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/classes-indexcomputation.png)

### IndexElement

`IndexElement` holds the different types of smells and the abstractations representing the granularity levels of the análisis. It can be extended according to the smell types supported in the selected Debt Index, or to add additional granularity levels. 
In this case, ArchSmell is specialised in the three different smell types involded in both Debt Index, namely: `CDSmell` (Cyclic Dependency), `HLSmell` (Hub-Like) and `UDSmell` (Unstable Dependency). Similarly, `SmellGroup` is specialised in the three supported granularity levels, namely `PackageSmellGroup` (package-group, i.e. smells are grouped according to the package they affect), `SmellTypeGroup` (smell-type, i.e. smells are grouped according to their type) and `SingleSmellGroup` (smell-instance, i.e. smells are individually analysed).

![](https://github.com/tommantonela/Sen4Smells/blob/gh-pages/classes-indexelement.png)

### SAnalysis

SAnalysis can be extended to support additional sensitivity análisis methods. Currently, only the Sobol method is supported.
