1) 在老师给的 .m 文件中：%simulate feature selection by comparing two models: with/without NOTCH1
这里实际上是用的feature selection 中的 embedded 思想，即：用不同的特征子集去训练模型得到模型的参数，然后在用validation set 并通过cindex方法进行评估. 这里可以用forward and backward 算法进行子集搜索，是贪心算法的思想。细节参考周志华p248

 
