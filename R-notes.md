intstall packages:

    R CMD INSTALL miXGENE -l /home/kost/res/mixgene_workdir/data/R

use from R:

    .libPaths(c("/home/kost/res/mixgene_workdir/data/R",.libPaths()))
    library("miXGENE")