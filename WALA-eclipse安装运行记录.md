wala主页：http://wala.sourceforge.net/wiki/index.php/Main_Page
wala github：https://github.com/wala/WALA

1.从github上下载zip到本地
2.下载jdk1.7 jdk1.8 for winx64(有的包比如com.ibm.wala.core.testdata需要用jdk1.8编译）
3.下载eclipse 64位 Eclipse for RCP and RAP Developers版本（带有插件开发的）
[注意]java和eclipse必须都是64位或32位的，否则eclipse启动不起
4.安装maven
5.安装svn

命令行到WALA工程根目录
[cmd]mvn clean verify -DskipTests=true -q
如果想看到调试信息及其他详细信息：
[cmd]mvn clean verify -DskipTests=true -q -e -X

出现org.eclipse...macosx not found，这个问题我觉得是平台的问题
在com.ibm.wala.ide.jdt.test/pom.xml里，删除关于macos的东西，可能在MANIFEST.MF里也删除org.eclipse...macosx的依赖包（带警告信息的），然后再输入上面的cmd，继续。

[ERROR] Failed to execute goal org.eclipse.tycho:tycho-packaging-plugin:0.23.1:package-plugin (default-package-plugin) on project com.ibm.wala.util: Execution default-package-plugin of goal org.eclipse.tycho:tycho-packaging-plugin:0.23.1:package-plugin failed: One of setGitDir or setWorkTree must be called. -> [Help 1]



转为git clone下载，果然下载了很多依赖包。。比起直接在github WALA主页下载zip来

下载dexlib-1.3.4-dev.jar,改名为dexlib-1.3.4.jar,复制到com.ibm.wala.dalvik\lib
下载地址：https://github.com/SCanDroid/SCanDroid/blob/master/lib/dexlib-1.3.4-dev.jar

mvn运行成功，但eclipse上出现：
Plugin execution not covered by lifecycle configuration: org.eclipse.tycho:t

_`<build>添加</build>`_
_`<pluginManagement>`_
    	_`<plugins>`_
    		_`<!--This plugin's configuration is used to store Eclipse m2e settings only. It has no influence on the Maven build itself.-->`_
    		_`<plugin>`_
    			_`<groupId>org.eclipse.m2e</groupId>`_
    			_`<artifactId>lifecycle-mapping</artifactId>`_
    			_`<version>1.0.0</version>`_
    			_`<configuration>`_
    				_`<lifecycleMappingMetadata>`_
    					_`<pluginExecutions>`_
    						_`<pluginExecution>`_
    							_`<pluginExecutionFilter>`_
    								_`<groupId>org.eclipse.tycho</groupId>`_
    								_`<artifactId>`_
    									_`tycho-source-plugin`_
    								_`</artifactId>`_
    								_`<versionRange>`_
    									_`[0.23.1,)`_
    								_`</versionRange>`_
    								_`<goals>`_
    									_`<goal>plugin-source</goal>`_
    								_`</goals>`_
    							_`</pluginExecutionFilter>`_
    							**`<action>`**
    								**`<execute>`**
                  						**`<runOnIncremental>true</runOnIncremental>`**
                						**`</execute>`**
     							**`</action>`**
    						_`</pluginExecution>`_
    					_`</pluginExecutions>`_
    				_`</lifecycleMappingMetadata>`_
    			_`</configuration>`_
    		_`</plugin>`_
    	_`</plugins>`_
    _`</pluginManagement>`_


文件夹上有叉叉，但文件夹下面木有，则右键-Maven-Update Projects，全选更新即可

成功所有都没有叉叉。


以上是build WALA
--------------------------------------------------------------------------------
以下是运行WALA

在com.ibm.wala.core下，copy dat/wala.properties.sample to dat/wala.properties
编辑dat/wala.properties，设置java_runtime_dir和output_dir两个变量，其中java_runtime_dir是指jre的lib目录,jre1.7貌似才有效

在com.ibm.wala.core.tests下，编辑dat/wala.examples.properties
修改pdf reader和Graphviz exe路径，没有则网上下载安装
