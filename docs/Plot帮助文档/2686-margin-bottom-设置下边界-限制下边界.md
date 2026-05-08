---
title: "\"margin-bottom\"-设置下边界/限制下边界"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2686"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2686"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "margin-bottom"-设置下边界/限制下边界

###  5.3 "margin-bottom"-设置下边界/限制下边界

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  属性名： "margin-bottom"
-  属性表

| 属性值 | 类型   | 说明  | 应用场景 |
| ------ | ------ | ---------- | -----------|
| “-10%” | 字符串 | 以主图层下限向下10%等数值个单位为输出图形的下限 | plot对象 |
| “10%”  | 字符串 | 以主图层下限向下10%等数值个单位为输出图形的下限 | plot对象 |

- 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
	Plot  plt3;
Events
	OnInit()
	{
		//指标MA1在主图的[100%,120%]内显示
		plt1.setOption("margin-top","120%");	
		plt1.setOption("margin-bottom","100%");
		
		//指标MA2 MA3在主图的[0%,20%]内显示
		plt2.setOption("margin-top","20%");	
		plt2.setOption("margin-bottom","0%");
		
		//指标Vol在主图的[-20%,0%]内显示
		plt3.setOption("margin-top","0%");	
		plt3.setOption("margin-bottom","-20%");
		
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));		
		plt2.line("MA2",AverageFC(Close,10));		
		plt2.line("MA3",AverageFC(Close,30));
		plt3.barv("Vol",Vol);
	}
```
