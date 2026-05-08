---
title: "input-工具栏输出输入框控件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2637"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2637"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# input-工具栏输出输入框控件

### 3.10 input-工具栏输出输入框控件

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

​	在基于图表上自定义控件，方便与公式交互，交互的方式通过通用事件完成，所以控件触发到公式的OnEvent事件函数。

- 工具栏输出文本输入框

  ```cpp
  plt.toolBar(eventName,name,values,component="input");//显示在组件工具栏
  ```

- 参数

  | 参数      | 类型   | 说明                                                         |
  | --------- | ------ | ------------------------------------------------------------ |
  | eventName | String | 通用事件名称                                                 |
  | name      | String | 控件名称，唯一，不区分大小写                                 |
  | values    | String | 事件内容                                                     |
  | component | String | 组件类型-参见[工具栏输出控件类型](### 3.14 工具栏输出控件类型) |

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
    		plt.toolBar(eventName,"文本输入框","default","input");
    		plt.setOption("文本输入框", "fix-width", 100);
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
