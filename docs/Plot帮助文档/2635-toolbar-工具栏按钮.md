---
title: "toolBar-工具栏按钮"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2635"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2635"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# toolBar-工具栏按钮

### 3.8 toolBar-工具栏按钮

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

​	在基于图表上自定义控件，方便与公式交互，交互的方式通过通用事件完成，所以控件触发到公式的OnEvent事件函数。

- 工具栏输出按钮控件

  ```cpp
  plt.toolBar(eventName,name,values,component="button");//显示在组件工具栏
  plt.button(eventName,name,values);//显示在图表工具栏
  ```

- 参数

  | 参数      | 类型   | 说明                                                         |
  | --------- | ------ | ------------------------------------------------------------ |
  | eventName | String | 通用事件名称                                                 |
  | name      | String | 控件名称，唯一，不区分大小写                                 |
  | values    | String | 事件内容                                                     |
  | component | String | 组件类型-参见[工具栏输出控件类型](### 3.14 工具栏输出控件类型) |

- 示例

  - 图表工具栏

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
    	}
    	
    	OnReady()
    	{
    		Range[0:DataSourceSize - 1]
    		{
    			plt.button(eventName,"button",SymbolName);
    		}
    	}
    
    	OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    	{
    		//事件处理
    		if(evtName == eventName)
    		{
    			print(TextMap(evtValue));
    		}
    	}
    ```

  - 全局工具栏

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
    		//在工具栏添加按钮
    		plt.toolBar(eventName,"button",Text(SystemDateTime));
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
    

    ```CPP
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
    		plt.figure();		
    		plt.setLayout(0,1);
    		plt.setOption("table","title-color",Yellow);
    		plt.setOption("table","column-index","时间=0");//设置时间所在列为行头，否则自动添加序号	
    		plt.setOption("table","column-index","最新=4");//
    		plt.setOption("table","column-precision","高价=3");//
    		plt.setOption("table","data-pagination",True);//
            //表格工具栏添加按钮
    		plt.toolBar(eventName,"button","table button click");
    	}
    
    	//Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    	OnBar(ArrayRef<Integer> indexs)
    	{
    		plt.table("table","开盘",Text(Open),DateTimeToString(Date+Time));
    		plt.table("table","高价",High,DateTimeToString(Date+Time));
    		plt.table("table","低价",Low,DateTimeToString(Date+Time));
    		plt.table("table","成交量",Text(Vol),DateTimeToString(Date+Time));
    		plt.table("table","持仓量",Text(OpenInt),DateTimeToString(Date+Time));	
    		plt.table("table","最新",Text(Close),DateTimeToString(Date+Time));
    		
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

- 控件类型表

  | 参数     | 类型   | 说明     |
  | -------- | ------ | -------- |
  | "button" | String | 按钮控件 |
