# AlexNet是什么
AlexNet是2012年ImageNet竞赛冠军获得者Hinton和他的学生Alex Krizhevsky设计的卷积神经网络算法，这个算法以巧妙的手法打破对神经网络的旧观念，不仅开创了图像识别的新局面，更引爆了Deep Learning的热潮。在AlexNet的基础上，全球多个团队开展了更为深入的研究，并开发出GoogleNet等更优秀的算法，因此学习AlexNet算法对于研究卷积神经网络具有重要的价值。本文将回顾AlexNet的架构并讨论它的主要贡献。

# AlexNet的技术突破
AlexNet之所以能一石激起千层浪，开拓CNN在图像识别的领导地位，主要是其使用了大量的新技术。
（1）成功使用ReLU作为CNN的激活函数，并验证其效果在较深的网络超过了Sigmoid，成功解决了Sigmoid在网络较深时的梯度弥散问题，虽然ReLU激活函数在很久之前就被提出了，但是直到AlexNet的出现才将其发扬光大。
（2）训练时使用Dropout随机忽略一部分神经元，以避免模型过拟合。Dropout虽有单独的论文论述，但是AlexNet将其实用化，通过实践证实了它的效果，在AlexNet中主要是最后几个全连接层使用了Dropout。
（3）在CNN中使用重叠的最大池化。此前CNN中普遍使用平均池化，AlexNet全部使用最大池化，避免平均池化的模糊化效果。并且AlexNet中提出让步长比池化核的尺寸小，这样池化层的输出之间会有重叠和覆盖，提升了特征的丰富性。
（4）提出了LRN层，对局部神经元的活动创建竞争机制，使得其中响应比较大的值变得相对更大，并抑制其他反馈较小的神经元，增强了模型的泛化能力。
（5）使用CUDA加速深度卷积网络的训练，利用GPU强大的并行计算能力，处理神经网络训练时大量的矩阵运算。AlexNet使用了两块GTX 580 GPU进行训练，单个GTX 580只有3GB显存，这限制了可训练的网络的最大规模。因此作者将AlexNet分布在两个GPU上，在每个GPU的显存中储存一半的神经元的参数。因为GPU之间通信方便，可以互相访问显存，而不需要通过主机内存，所以同时使用多块GPU也是非常高效的。同时，AlexNet的设计让GPU之间的通信只在网络的某些层进行，控制了通信的性能损耗。 
（6）数据增强，随机地从256*256的原始图像中截取224*224大小的区域（以及水平翻转的镜像），相当于增加了2*(256-224)^2=2048倍的数据量。如果没有数据增强，仅靠原始的数据量，参数众多的CNN会陷入过拟合中，使用了数据增强后可以大大减轻过拟合，提升泛化能力。进行预测时，则是取图片的四个角加中间共5个位置，并进行左右翻转，一共获得10张图片，对他们进行预测并对10次结果求均值。同时，AlexNet论文中提到了会对图像的RGB数据进行PCA处理，并对主成分做一个标准差为0.1的高斯扰动，增加一些噪声，这个Trick可以让错误率再下降1%。

# AlexNet架构
AlexNet架构如下图所示，由5个卷积层和3个全连接层组成。
![AlexNet架构示意图](https://baike.baidu.com/pic/AlexNet/22689612/23505797/10dfa9ec8a136327c1a18bc09d8fa0ec09fac7f1?fr=lemma&ct=cover#aid=23505797&pic=10dfa9ec8a136327c1a18bc09d8fa0ec09fac7f1)
总体概述如下：
AlexNet为8层结构，其中前5层为卷积层，后面3层为全连接层；学习参数有6千万个，神经元有650,000个
AlexNet在两个GPU上运行；
AlexNet在第2,4,5层均是前一层自己GPU内连接，第3层是与前面两层全连接，全连接是2个GPU全连接；
RPN层第1,2个卷积层后；
Max pooling层在RPN层以及第5个卷积层后；
ReLU在每个卷积层以及全连接层后。


# Reference
Krizhevsky A, Sutskever I, Hinton G E. ImageNet classification with deep convolutional neural networks[C]// International Conference on Neural Information Processing Systems. Curran Associates Inc. 2012:1097-1105. 

https://yq.aliyun.com/articles/602853

https://blog.csdn.net/qq_24695385/article/details/80368618