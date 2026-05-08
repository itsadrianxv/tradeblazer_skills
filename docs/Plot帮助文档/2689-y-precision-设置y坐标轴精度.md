---
title: "\"y-precision\"-设置y坐标轴精度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2689"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2689"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "y-precision"-设置y坐标轴精度

### 5.6 "y-precision"-设置y坐标轴精度

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✖ ||

-  设置Y轴精度属性名： "y-precision"
-  属性表

| 属性值 | 类型 | 说明| 应用场景|
| ------ | ---- | -----------| ----------|
| 0~5 | Integer | 指定y轴有效精度 | plot对象 |

- 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
Events
	OnInit()
	{
		plt1.figure();//独立画板
		plt2.figure();//独立画板
		plt1.setOption("x-format","time");//时间格式
        plt2.setOption("x-format","time");//时间格式
        plt1.setOption("y-precision",0);//有效精度
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));		
		plt2.line("MA2",AverageFC(Close,5));
	}
```
