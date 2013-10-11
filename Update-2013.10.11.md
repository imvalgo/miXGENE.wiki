Done:
* Parsing SOFT format into probe expression table, probe <-> entrez_gene_id mapping.
* Parsing and generation .gmt format, and basic support for gene sets.
* PCA, SVM, Ttest and global test can be applied to arbitrary GSE (here is problem with sample classes, now we try to infer class from sample title as prefix ended by "\_" or "," ). Small and good example [GSE25724](http://147.32.125.108:10330/experiment/299/) used entrez_gene_id units.
* Routine update in UI: now configuration parameters can be grouped.
* [Bugfix:] Context update is now atomic action.

What's next:
* [Issue 17: Fetch same file only once.](https://github.com/evilkost/miXGENE/issues/17)
* [Issue 18: Order inputs on configuration page.](https://github.com/evilkost/miXGENE/issues/18)
* [Issue 19: Unified page for input parameters and show results](https://github.com/evilkost/miXGENE/issues/19)
* [Issue 21: Workflow monitoring](https://github.com/evilkost/miXGENE/issues/21)