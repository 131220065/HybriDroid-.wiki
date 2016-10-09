摘要：

优点：适合数据密集型的app，跨平台，给用户感觉和本土app差不多 缺点：用户体验来看，性能弱，bug多

开发语言：html5,css3,javascript

开发框架：Apache Cordova

包装为本地app：native wrapper,打包，部署，发布在android,ios,or windows phone

difference: value， performance， bugginess， initial download overhead

终端用户比例，评论情绪，和评分反映了app的价值

rating：谷歌商店评分1-5

reviewsPolarity：评论极性，代表终端用户对app的情绪 Pa = (posa - nega) / (posa + nega) posa：积极评论数量，nega：消极评论数量

reviewsCount：“高质量的app倾向于获得更多评论在它的生命周期”

performance：e.g., fast UI, quick tasks execution, etc. 提到性能的评论，如评论极性般定义

bugginess：bug or failure的存在

size：apk的大小

1.app识别分类
2.app评论挖掘
3.评论数据析取

采用了一个向量空间模型，余弦相似度
tf-idf

	人力从300评论中找keywords，代表以上变量
	向量建立和余弦相似度计算
	评论的价值评估

最后一步，考虑相关的评论有个实验门槛的余弦相似度

Apache Mahout 计算tf-idf向量和余弦相似度，预定义的变量，更喜欢无监督学习方法


数据验证：
	析取的数据是否完整地、合理地，可接受界限的
1.断言检查 值域
2.一致性检查： 一个变量和其他变量逻辑上兼容
皮尔森系数 两变量相关
app平均分和评论极性


结果：
	混合安卓式远没有被广泛使用，但也没有被顶尖的安卓开发者疏忽

	此外，在Finance, Medical, Transportation, Business, Lifestyle, Social使用更多，这些类别都是数据加强的手机app
	
	data-intensive(数据加强的）手机app和其他app不同：1.关注浏览数据和基本的数据交互
	2.关注信息组织和易于操作 3.支持一对一的内容发布 4.简化事务需求，大多数情况受限于高性能的只读和标准写操作
	5.支持发布内容到多平台

	photography，music，audio，tools，game，和personalization是混合安卓用得最少的

	
