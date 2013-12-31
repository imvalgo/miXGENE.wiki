
library(globaltest) # load a package with the function global test


library(miXGENE) # Use the miXGENE package only as a source of gene-expression data

data(leukemia.symbols)
data(leukemia.pheno)
data(msigdb.symbols)

# get data
dataset <- leukemia.symbols@data # dataset; samples are in columns 
genesets <- msigdb.symbols@gene.sets # R list structure with gene set definitions
pheno <- as.character(leukemia.pheno@phenotype) # vector of strings with phenotype classes ("ALL", "ALL", ..., "AML", "AML", "AML", ...)

# NOTE_1: The response y (class variable) must be defined as a R factor object or vector of 0,1
response <- factor(pheno) # as factor
response <- as.numeric(pheno=="ALL") # or, alternatively, as a numeric vector (e.g., where "ALL" samples=1 and  "AML"=0)

# NOTE_2: The gene sets cannot contain genes not present in the dataset.
gene.symbols <- rownames(dataset)
genesets.filtered <- lapply(genesets, function(X){
    X[X %in% gene.symbols]
  })

# NOTE_3: the dataset passed in the Global test function must have samples-in-rows format. You can use the funciton t() for transposition.


## EXAMPLE: Global test for binary response (with logistic model)
gt.instance <- gt(response, t(dataset), subsets=genesets.filtered, model="logistic", permutations=100) # call of the global test function from the package globaltest
results <- gt.instance@result # extracts result as matrix



