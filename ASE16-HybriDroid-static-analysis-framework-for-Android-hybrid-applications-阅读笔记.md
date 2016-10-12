摘要：安卓java和js，HybriDroid分析框架

1.介绍：
	集native app和web app的优势，hybrid app有希望。
	支持像web app那样通过js与用户交互，也提供了特定平台的特性。
	
	Apache Cordova（原来的PhoneGap）

	简化了开发成本，但增加了开发难度（静态语言java和动态语言js之间的交互），且不可信的js代码可能通过本土代码达到特定设备的特性，可能受到安全攻击。

	HybriDroid，一个静态分析框架for安卓混合app。
	互操作机制（java和js）

	安卓文档都没有清楚地指出java和js的语义关系。

	设计和实现了一个静态分析框架，通过构建调用图for java和js，通过动态指针分析。
	
	实现建立在WALA基础之上，一个开源分析框架for java和js。

	提供了两个工具：一个bug检测工具，和一个污点分析工具。
	我们的经验评估显示这两个工具实际上在之前发现的现实世界中的混合安卓app上无法使用，缺少一些通过广泛使用广告平台的一些信息。

	这个文章做出的贡献：
		
		详细说明了java和js之间的互操作机制。
	
		拿出了HybriDroid，一个开源静态分析框架for混合安卓

		使用HybriDroid开发了实际的工具，检测之前在现实世界谷歌商店中混合安卓暴露的bug


HybriDroid is available at https://githubcom/wala/WALA


2.综述：

2.1 安卓混合app语义

	一个安卓app由可单独调用的app元素组成。一个Activity是一个用过一个用户接口表示一个单屏幕的app元素。

	WebView基于谷歌浏览器开源项目。

	区分在线web页面和那些本地web页面：http:// https:// file:///


	一个WebView在它自己的线程上跑来加载一个web页面；它执行页面上的js是用java代码来异步执行。

	java代码可以访问WebView的状态，通过调用回调函数，实现在WebViewClient和WebChromeClient类中的。

	WebViewClient提供的回调函数在影响呈现的内容的事件发生时调用

	WebChromeClient提供的回调函数在影响浏览器UI的事件发生时调用

	
2.2 js从java的执行

	在安卓混合app中，java启动了与js之间的互操作性。像js eval函数从一个string创建代码并在运行时评估生成的代码一样，WebView这个类提供了从java string中创建js代码并在js环境中运行的方法。

	WebView类提供了两个这样的方法：loadUrl 和 evaluateJavascript。
	
	loadUrl不仅加载一个页面，而且执行js代码。如果它的参数以"javascript:"开头，这个方法就会参数当做js执行。

	类似的，evaluateJavascript从它的第一个参数创建js代码，并执行js，并用js执行结果调用它的第二个回调参数。



2.3 java和js之间的交互

	java和js之间的通信能力使js能访问特定平台的信息。安卓提供了两种java和js通信的方式：回调函数方式和桥方式

	
	回调函数方式：
	
	WebViewClient和WebChromeClient提供的回调函数来进行java和js之间的通信。

	开发者首先选择特定的事件用来交互的，然后重写回调函数。然后js可以调用事件来调用java的回调函数，并传递一些信息给java作为参数。


	桥交流方式：

	支持java和js之间直接交流，而不是利用那些其他目的的回调函数。

	桥交流机制中，java代码向一个WebView的js环境注入一个对象，js代码在WebView上直接调用java对象的方法。

	WebView类的addJavascriptInterface方法注入它的第一个java对象参数到js环境，用第二个参数作为注入的java对象的js名称。然后，js代码可以调用注入对象里地方法。

	桥交流机制不允许js访问注入对象的字段。

	桥交流机制中注入的java对象在WebView中是全局的。

	既然addJavascriptInterface方法使js控制java环境，那么就可能打开安全漏洞的大门。
	官方也指明要小心使用这个方法，有风险。

	因此，从android17开始，js代码只能访问有JavascriptInterface annotation的public方法。

	此篇论文重点在桥交流机制。


3.桥交流机制

3.1 桥对象（js环境中的注入对象）的初始化

	一个java对象可能有多个js名称，一个js名称只能对应一个java对象

	桥方法：伪装工事for带JavascriptInterface注释的public方法

3.2 独一无二的桥对象的语义

	js中，对象可以动态添加，删除，编辑属性根据它的性质：
	[[Vaule]],[[Writable]],[[Enumerable]],[[Configurable]]

	删除和编辑桥方法是不允许的，被静悄悄地忽视

3.3 桥交流中的函数调用

	安卓系统并不维护桥方法到java方法之间的映射。因此，当调用桥方法时，安卓混合机制找到一个目标java方法，使用java反射机制通过桥方法的名称找到：
	1.检查一个给定的接收器对象是否是一个桥对象，如果不是，就抛出NonInjectedReceiver异常
	2.找到一个桥方法名称的java方法列表（通过反射机制），如果列表为空，抛出MethodNotFound异常
	3.找到一个目标java函数，从函数列表中，用参数个数找到。如果没有匹配的函数，抛出MethodNotFound异常，如果多个函数被匹配到，从它们之间选一个。
	4.转换js参数到java值
	5.调用目标java函数，用与接收器相当的注入对象作为this对象，和转换的参数值
	6.转换java方法结果值到它的相当的js值，并返回转换的js值到js环境。

	
	注意桥方法支持部分过载。java支持同样函数名，不同参数数量或相同参数数量但不同参数类型和顺序，但js不支持。js是最后一个重写之前的所有函数。
	桥方法仅支持不同参数数量的情形。

	一个有趣的点是，桥方法仅维护他的java方法的名称，而没有类的信息，故可能产生不符合直觉的结果。

	桥方法不能赋值给桥对象的属性？

3.4 java和js中的类型不匹配

	java是静态语言而js是动态语言。

	java桥方法返回array类型，js识别为undefined

4.安卓混合app静态分析的挑战

	此篇论文关注于桥交流中的静态分析

4.1 多个js环境
	
	一个java环境和多个js环境间的交互

	方法：分别分析；同时分析所有

	因为一个page可以通过影响java环境影响另一个page，所以采用同时分析所有js环境的方法。

4.2 动态获得的源代码

	其中一个主要困难for静态分析，就是编译时缺少源代码去分析。

	string analysis 分析loadUrl的参数：
	1. 本地页面地址
	2. 网上页面地址
	3. js代码
	4. unknown


4.3 多语言分析敏感性

	上下文敏感，对象敏感。。

	不同的上下文敏感分析来生成调用图。不同的敏感分析方法。

4.4 安卓版本特定的语义

	向下兼容

	用apktool反编译，在AndroidManifest.xml中提取安卓版本信息。

5.HybriDroid 分析框架

	两个用HybriDroid的样例工具：一个bug detector和一个taint analyzer

5.1 HybriDroid的架构

	WALA的扩展，流迟钝和上下文敏感的分析。

	String Analyzer输入apk包，提取loadUrl的参数：先建立依赖图，用一个向后切片的方法。然后用依赖图定点交互计算loadUrl参数的值。


5.2 bug detector

	没有完整、彻底的IDEfor混合安卓开发，且bugs发生时，不会反常终止，所以难catch。

	可以找出四种bug：
	MethodNotFound, TypeOverloadedBridgeMethod, NotCompatibleTypeConversion, MethodNotExecuted

5.3 Taint Analyzer

	跟踪数据和控制流在桥交流中。

	Taint Policy（污点策略）：
	根据java，js和桥交流的语义值传播来传播污点信息。
	join the taint information of all their elements（一个数组元素是污点，则将整个数组考虑成污点）

	Sources and Sinks（来源和污水池）：
	可能跨语言界限。
	可能跨app界限。
	
	Android-Specific Additional Control Flows：
	1.为了支持更多元素之间的流，加了所有activity start method调用
	2.支持更多在不同app之间的元素流，对每个activity，添加了从startActivityForResult到它的onActivityResult的边。
	Class Hierarchy Analysis。。

5.4 讨论

	String Analyzer还可以提升，HybriDroid不局限于特定的String Analyzer。

	WebView回调的支持。

	安卓java和js分析。WALA是流迟钝的，且不支持大量的DOM建模。

6.评估
	
	展示HybriDroid的用处

6.1 真实世界的bug检测

	用PlayDrone（谷歌商店爬虫）收集了真实世界的安卓app

	ProGuard谷歌官方支持的混乱app，将变量函数名等变成无意义的名字，但只混乱了java，没有换乱js。

6.2 私有数据泄露检测

	InMobi（一个桥交流开发的广告平台）样例测试成功

7.相关工作

	讨论静态分析安卓app，js程序和混合安卓app的文化

7.1 静态分析安卓app
	
	安卓app提供了多层信息流，如跨应用的流，跨元素的流，或清晰或模糊。

	Soot是一个开源java和安卓app的分析框架，提供调用图，指针分析和数据流分析。

	SCanDroid是第一个基于WALA的分析安卓app的工具。它追踪数据流包括跨元素的交流和跨应用的交流，来检查特定安全的一致性，在安卓manifest文件中。

	Droidel提供了一个扩展的安卓分析框架，基于WALA。自动生成特定应用的安卓框架存根。

	在不同的基于Soot的安卓分析器里面，Epicc提供ICC（跨元素交流）的检查，通过将跨元素交流减少到跨程序分配的环境问题上来。为了分析更多安卓app中的流，GATOR考虑了GUI对象，时间和回调处理器来分析跨元素的控制流。FlowDroid也扩大了控制流，通过准确地分析活动生命周期。DroidSafe改善了安卓信息流分析的准确性和精确度，通过精确的分析存根。Apposcopy建议了一个新的基于语义的检查私有数据泄露的方法，通过指定恶意软件的语义性质。

7.2 静态分析js程序

	改善可扩展性。JSAI是一个js抽象解释器，使用一个抽象基于机器的语义，但它支持嵌入的有限制的建模，DOM和浏览器接口，在分析真是世界的js webapp是无用的。SAFE支持使用不同的js库，DOM，浏览器接口和特定平台的接口来分析js web应用，并且它可以分析所有出现的jquery版本。TAJS追踪传递到eval函数中的string值，分析事件，通过考虑所有可能的事件调用结合。然而，SAFE和TAJS不支持java分析。最后，WALA支持java和js分析。它只提供声音指针分析forjava程序，提供声音基于传播的分析和无声音的基于字段的分析for js。

	尽管HybriDroid基于WALA，但它的设计和分析java和js与WALA并没有什么特定的关联。

7.3 静态分析Hybrid Apps

	存在分别分析java和js的工具，然后不同的启发式添加边在java和js之间。


8.总结

	编程错误；安全缺陷。
	