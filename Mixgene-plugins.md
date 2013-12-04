# Meta plugins
[[Cross validation in Python and R]]

# Plugin properties

Plugins
-------
* load gene expression data
	* collapse into gene symbols or ENTREZ IDs
	* normalize data
	* show boxplot
	* **accepts**:
	* **returns**: ExpressionSet
* impute/remove missing values
	* methods
	* **accepts**: ExpressionSet (also in pair container)
	* **returns**: transformed ExpressionSet (also in pair container)
* apply set aggregation
	* mean, median, pca, setsig (generally arguments can be: ES_tr, ES_tt, C_tr, C_tt)
	* **accepts**: annotation, wu set, ExpressionSet (also in pair container)
	* **returns**: transformed ExpressionSet (also in pair container)
* apply feature selection
	* SVMRFE (select n param), infgain, t-test
	* **accepts**: ExpressionSet (also  the first member from the pair container)
	* **returns**: ranking
* apply threshold
	* %, n of selected features
	* **accepts**: ranking , ExpressionSet (also in pair container)
	* **returns**:  transformed ExpressionSet (also in pair container)
* cross validation (meta plugin)
	* set # of folds, stratification, random seed generator
	* **accepts**: dependent variable description , ExpressionSet (also the first member from the pair container)
	* **returns**: set of results
* visualization
	* PCA	
		* **accepts**: dependent variable description , ExpressionSet (also the first member from the pair container)
	* model
		* **accepts**: model
	* CV results
		* **accepts**: statistic on set of CV numeric results
* ML algorithms
	* number of folds in case of just one input dataset
	* **accepts**: dependent variable description , ExpressionSet (also in pair container)
	* **returns**: model, acc, AUC, ... 
* Statistical test
	* **accepts**: dependent variable description , ExpressionSet (also the first member from the pair container)
	* **returns**: ranking, result table




