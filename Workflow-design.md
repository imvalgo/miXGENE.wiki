Objects
-------

### ExpressionSet

[ExpressoinSet introduction](http://www.bioconductor.org/packages/release/bioc/vignettes/Biobase/inst/doc/ExpressionSetIntroduction.pdf)  by Seth Falcon et al.



Dissecting an ExpressionSet object 
http://telliott99.blogspot.cz/2011/08/dissecting-expressionset-object.html

abbrevs:
features F, samples S, covariates V,

contains:

* assayData (gene expression matrix FxS) 
* phenotypeData (qualitative and quantitative data SxV) + metadata
* annotation (e.g., hgu95v2)
* featureData
* experimentData (minimum information about microarray experiment)
* protocolData

methods:

* get feature names
* get sample names
* access phenotype (e.g., gender)
* subsetting
* subset by phenotype (e.g.,  only male samples)
* transform into R object
note: the minimal ExpressionSet object can be initialized by a gene expression matrix only.

### Dependent variable (class)
* type: qualitative, quantitative
* 1xS

### PlatformAnnotation
* allows conversion into a collection of WU sets

### Containers
* training and testing pair (training ExpressionSet, testing ExpressionSet)
	* also includes dependent variable definition
* set (e.g. set of traning and tesing pairs)
* ranking
	* note that some methods return only "limited" ranking (e.g. only the first top 200 from 4000 possible)
* wu set 
	* head type, head description (e.g., URL), tail type, tail members
	* in future, working units able represent "inhibition" or "activation"

Plugins
-------
The plugin definition is here [here](https://github.com/evilkost/miXGENE/wiki/Mixgene-plugins).

Design tool visualization
---------------
![Workflow definition](https://raw.github.com/evilkost/miXGENE/master/docs/workflow_design/Workflow_definition.png)

### Example

![Workflow example](https://raw.github.com/evilkost/miXGENE/master/docs/workflow_design/Workflow_example.png)


































