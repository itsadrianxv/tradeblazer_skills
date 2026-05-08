---
title: "Combbox-工具栏Combbox控件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2636"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2636"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# Combbox-工具栏Combbox控件

### 3.9 Combbox-工具栏Combbox控件

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

​	在基于图表上自定义控件，方便与公式交互，交互的方式通过通用事件完成，所以控件触发到公式的OnEvent事件函数。

- 工具栏输出combbox控件

  ```cpp
  plt.toolBar(eventName,name,values,selectIndex = 0,component="combbox");//显示在组件工具栏
  ```

- 参数

  | 参数        | 类型          | 说明                                                         |
  | ----------- | ------------- | ------------------------------------------------------------ |
  | eventName   | String        | 通用事件名称                                                 |
  | name        | String        | 控件名称，唯一，不区分大小写                                 |
  | values      | Array<String> | 事件内容                                                     |
  | selectIndex | Integer       | 控件默认选择项索引,索引从0开始，默认为第0个                  |
  | component   | String        | 组件类型-参见[工具栏输出控件类型](### 3.14 工具栏输出控件类型) |

- 默认示例

  ```cpp
    Params
    Vars
    	//此处添加变量
    	plot plt;
    	Global String eventName("event_source");
  
    Events
    	//此处实现事件函数
    	
    	//初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
    	OnInit()
    	{
    		//订阅事件
    		SubscribeEvent(eventName);
    		Array<String> content = ["测试1","测试2","测试3","测试4","测试5"];
    		//在工具栏添加按钮
    		plt.toolBar(eventName,"下拉框",content);
    	}
    	
    	OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    	{
    		//处理事件
    		if(evtName == eventName)
    		{
    			print(TextMap(evtValue));
    		}
    	}
  ```

  

- 设置默认选中示例

  ```cpp
  Params
  Vars
  	//此处添加变量
  	plot plt;
  	Global String eventName("event_source");
  
  Events
  	//此处实现事件函数
  	
  	//初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
  	OnInit()
  	{
  		//订阅事件
  		SubscribeEvent(eventName);
  		Array<String> content = ["测试1","测试2","测试3","测试4","测试5"];
  		//在工具栏添加按钮
  		plt.toolBar(eventName,"下拉框1",content,3);
  		plt.toolBar(eventName,"下拉框2",content,1);
  	}
  	
  	OnEvent(StringRef evtName,MapRef<String,String> evtValue)
  	{
  		//处理事件
  		if(evtName == eventName)
  		{
  			print(TextMap(evtValue));
  		}
  	}
  ```
