---
title: "\"y-format\"-设置y坐标轴格式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2688"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2688"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "y-format"-设置y坐标轴格式

### 5.5 "y-format"-设置y坐标轴格式

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  Y轴属性名： "y-format"
-  属性表

| 属性值 | 类型 | 说明| 应用场景|
| ------ | ---- | -----------| ----------|
| numeric | String | 指定主图y轴数值 | plot对象 |
| numeric_s   | String | 指定主图y轴为数值缩写| plot对象 |

- 示例

```cpp
Vars
	Plot  plt;
Events
	OnInit()
	{
		plt.figure();//独立画板
		plt.setOption("y-format","numeric");//数值格式		
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt.line("MA1",date+time,AverageFC(Close,5));
	}
```
