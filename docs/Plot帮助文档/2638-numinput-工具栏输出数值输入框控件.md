---
title: "numinput-工具栏输出数值输入框控件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2638"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2638"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# numinput-工具栏输出数值输入框控件

### 3.11 numinput-工具栏输出数值输入框控件

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

​	在基于图表上自定义控件，方便与公式交互，交互的方式通过通用事件完成，所以控件触发到公式的OnEvent事件函数。

- 工具栏输出数值输入框控件

  ```cpp
  plt.toolBar(eventName,name,values,component="numinput");//显示在组件工具栏
  ```

- 参数

  参考3.10参数部分

- 示例

  ```cpp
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
    		//在工具栏添加按钮
    		plt.toolBar(eventName,"数值输入框","10","numinput");
    		plt.setOption("数值输入框", "decimal", 0);
    		plt.setOption("数值输入框", "min-value", 1);
    		plt.setOption("数值输入框", "max-value", 500);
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
