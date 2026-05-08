---
title: "button-图表按钮"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2634"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2634"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# button-图表按钮

### 3.7 button-图表按钮

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

​	在基于图表上自定义控件，方便与公式交互，交互的方式通过通用事件完成，所以控件触发到公式的OnEvent事件函数。

- 图层输出按钮控件

  ```cpp
  plt.button(eventName,name,x,y,values);
  plt.button(eventName,name,y,values);
  ```

- 参数

  | 参数      | 类型    | 说明                         |
  | --------- | ------- | ---------------------------- |
  | eventName | String  | 通用事件名称                 |
  | name      | String  | 控件名称，唯一，不区分大小写 |
  | x         | Numeric | x坐标点                      |
  | y         | Numeric | y坐标点                      |
  | values    | String  | 事件内容                     |

- 示例

  - 图表K线按钮控件
  
    ```cpp
    Vars
    	//此处添加变量
    	Plot plt;
    	Global String eventName("event_source");
    Events
    	//此处实现事件函数
    	
    	//初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
    	OnInit()
    	{
    		//订阅事件
    		SubscribeEvent(eventName);
    		plt.setOption("button1","x-format","time");
    	}
    
    	//Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    	OnBar(ArrayRef<Integer> indexs)
    	{
    		if(CurrentBar() % 10 == 0)
    		{
    			plt.button(eventName,"button1",High,Text(High));
    			Plt.button(eventName,"button2",Low,Text(Low));
    		}
    	}
    
    	OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    	{
    		//处理事件
    		Print(evtName);
    		if(evtName == eventName)
    		{
    			print(TextMap(evtValue));
    		}
    	}
    ```
  
  - 图表k线位置偏移
  
    ```cpp
    Vars
    	//此处添加变量
    	Plot plt1;
        plot plt2;
    	Global String eventName("event_source");
    Events
    	//此处实现事件函数
    	
    	//初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
    	OnInit()
    	{
    		//订阅事件
    		SubscribeEvent(eventName);
    		//设置偏移
    		plt1.setOption("button1","margin-top","99%");
    		plt1.setOption("button1","margin-bottom","95%");
    		plt2.setOption("button2","margin-top","5%");
    		plt2.setOption("button2","margin-bottom","1%");
    	}
    
    	//Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    	OnBar(ArrayRef<Integer> indexs)
    	{
    		if(CurrentBar() % 10 == 0)
    		{
    			plt1.button(eventName,"button1",1,Text(High));
    			plt2.button(eventName,"button2",1,Text(Low));
    		}
    	}
    
    	OnEvent(StringRef evtName,MapRef<String,String> evtValue)
    	{
    		//处理事件
    		Print(evtName);
    		if(evtName == eventName)
    		{
    			print(TextMap(evtValue));
    		}
    	}
    ```
