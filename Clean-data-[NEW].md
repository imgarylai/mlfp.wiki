## Overview:      
###  552~893 Training  
* Clinical_train  72x552
* Mutation_train  61x777
* CNV_train       100x879
* Protein_train   216x686
* mRNA_train      17097x893  

###  199 Testing
* Clinical_test   72x199
* Mutation_test   61x199
* CNV_test        100x199
* Protein_test    216x199
* mRNA_test       17097x199


[Download here](https://www.dropbox.com/s/xeh0tiaz79y8m9p/clean.mat?dl=0)  


IMPORTANT: 请在降维training后不要忘记保存空间映射关系，否则testing无法降维。
如果空间映射关系只能作用于特定的样本数量，建议合并trainig和testing一块降维（I don't think this is cheating）

