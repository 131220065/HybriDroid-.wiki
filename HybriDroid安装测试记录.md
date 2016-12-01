下载安装：

	下载Eclipse for RCP and RAP Developers版本（带有插件开发的） 

	git clone https://github.com/SunghoLee/HybriDroid

	eclipse导入git下来的工程


配置：

	在com.ibm.wala.core下，copy dat/wala.properties.sample to dat/wala.properties 编辑dat/wala.properties，设置java_runtime_dir和output_dir两个变量，其中java_runtime_dir是指jre的lib目录,jre1.7貌似才有效
	
	在com.ibm.wala.core.tests下，编辑dat/wala.examples.properties 修改pdf reader和Graphviz exe路径，没有则网上下载安装

	复制kr.ac.kaist.wala.hybridroid/wala.properties到kr.ac.kaist.wala.hybridroid/dat,并修改java_runtime_dir，output_dir，android_rt_jar，android_dx_tool路径。


运行测试：

	kr.ac.kaist.wala.hybridroid.test/src/kr.ac.kaist.wala.hybridroid.test.HybriDroidTestRunner.main，进行单元测试

	kr.ac.kaist.wala.hybridroid.types/src/kr.ac.kaist.wala.hybridroid.types.Shell.main，输出注入js环境中的类的信息

	kr.ac.kaist.wala.hybridroid/src//kr.ac.kaist.wala.hybridroid.shell.Shell.main是总入口，需输入参数，例如：
	-cfg -p D:/WALA/HybriDroid/workspace/HybriDroid/kr.ac.kaist.wala.hybridroid/wala.properties -t D:/WALA/MyTests/hybridroid/HelloHybrid.apk

	