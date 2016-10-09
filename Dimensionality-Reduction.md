## Defination
Dimensionality reduction or dimension reduction is the process of reducing the number of random variables under consideration, and can be divided into **feature selection** and **feature extraction**.
  
 *  **feature selection**: select a subset of the original feature set.
  * filter: **衡量**每个特征的重要性，然后对其进行排序，筛选的时候或者选择前N个，或者前%X
    * PCA/FA/LDA
  * wrapper: 将子集的选择看作是一个搜索寻优问题，生成不同的组合，对组合进行评价，再与其他的组合进行比较
    * SVM
    * RandomForest
  * embedded: 
    * forward and backwards selection 
    * Lasso
    * Elastic Net
 *  **feature extraction**: build a new set of features from the original feature set. (some information is lost)

## What is the difference between feature selection and dimensionality reduction?

Feature selection yields a subset of features from the original set of features, which are best representatives of the data. It is an exhaustive search.
Dimensionality reduction transforms the original feature space to yield a subspace, but the basis of the subspace cant be interpreted as a particular feature.
In text data, features might be size of characters or some global features of the text. Feature selection will keep only certain features of those. Dimensionality reduction will give you a geometric transform that will give you 'features' which cannot be easily interpreted as say, size or vertical projections, etc. This technique might reduce the correlation or higher order statistics between the features by representing in a different way.


## Methods
### Linear:  

- PCA (**P**rincipal **C**omponent **A**nalysis)  
  - [PCA原理](http://blog.sina.com.cn/s/blog_61b8694b0101jg4f.html)
- MDS (**M**ulti**D**imensional **S**caling)
- LDA (**L**inear **D**iscriminant **A**nalysis)
  - [Supervised dimensionality reduction](http://stats.stackexchange.com/a/161396/133817)

### Non-Linear:  

- ISOMAP (**I**sometric **F**eature **M**apping)
- LLE (**L**ocally **L**inear **E**mbedding)
- LE (**L**aplacian **E**igenmap)
- LPP (**L**ocality **P**reserving **P**rojections)

## Reference:
- [多种降维算法](http://chenrudan.github.io/blog/2016/04/01/dimensionalityreduction.html)
- [干货：结合Scikit-learn介绍几种常用的特征选择方法](http://www.tuicool.com/articles/ieUvaq)