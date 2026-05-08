---
title: "check-工具栏添加勾选框"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2644"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2644"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# check-工具栏添加勾选框

### 3.17 check-工具栏添加勾选框

> plt.toolBar(eventName,name,value,component="checkbox");//显示在组件工具栏

- 示例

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
    		plt.toolBar(eventName,"勾选框","true","checkbox");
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
