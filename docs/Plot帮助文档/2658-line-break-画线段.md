---
title: "“line-break”-画线段"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2658"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2658"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# “line-break”-画线段

### 4.8 “line-break”-画线段

#### 4.8.1 定义

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 所有版本 | ✖ ||

-  属性名： "line-break"

-  属性表

| 属性值 | 类型 | 说明         | 应用场景 |
| ------ | ---- | ------------ | -------------- |
| true   | bool | 画线打断   | 当前点与前面点之间不连线         |

#### 4.8.2 示例

```cpp
Vars
	Plot  plt1;
Events
	OnBar(ArrayRef<Integer> indexs)
	{
        if(currentBar%10 == 3){ 
           plt1.setOption("MA1","line-break",true);
        }
        plt1.line("MA1",Close);
	}
```

#### 4.8.3 画线段-无数据断链
-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✖ ||
| TBQuant3 | 3.x.x.x | ✖ ||
| TBQuant | 1.x.x.x | ✔ ||

-  属性名： "line-display"
-  属性表

| 属性值 | 类型 | 说明         | 应用场景 |
| ------ | ---- | ------------ | -------------- |
| interval   | String | 画线打断   | 没有数据输出时中间不连线|
| series   | String | 画线打断   | 没有数据输出时中间连线|

```cpp
Params
	//此处添加参数
Vars
	//此处添加变量
	Plot plt1;

Events
	//此处实现事件函数
	
	//初始化事件函数，策略运行期间，首先运行且只有一次，应用在订阅数据等操作
	OnInit()
	{
		plt1.setOption("MA1","color",Yellow());
		plt1.setOption("MA1","width",Enum_4Pix());
		plt1.setOption("MA1","line-display","interval");
	}


	//Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
	OnBar(ArrayRef<Integer> indexs)
	{
		if( time > 0.090000 && time < 0.110000)
		{
			plt1.line("MA1",Date+Time,High);
		}
		
		
	}
```
