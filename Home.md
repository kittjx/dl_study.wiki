numpy中的argmax

armax返回最大值的索引，当使用np.argmax(axis)，这里方向axis的指定往往让人不理解

一维情况，np.argmax()直接返回最大值的索引，不指定axis可以认为是将数组拉平之后寻找最大值的索引

二维数组情况:
指定axis=0就是比较列，返回行索引中的最大值