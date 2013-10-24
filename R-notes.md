intstall packages:

    source("http://bioconductor.org/biocLite.R")
    biocLite()
    biocLite('e1071')
    biocLite('globaltest')
    q()
    R CMD INSTALL miXGENE -l /home/kost/res/mixgene_workdir/data/R

use from R:

    .libPaths(c("/home/kost/res/mixgene_workdir/data/R",.libPaths()))
    library("miXGENE")