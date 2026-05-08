---
title: "\"x-format\"-设置x坐标轴格式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2687"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2687"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "x-format"-设置x坐标轴格式

### 5.4 "x-format"-设置x坐标轴格式

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  X轴属性名： "x-format", 当前画板groupid为0 时，默认为time格式，不能修改
-  属性表

| 属性值 | 类型 | 说明| 应用场景|
| ------ | ---- | -----------| ----------|
| numeric | String | 指定主图x轴数值，为默认值(画板id不为0时） | plot对象 |
| time   | String | 指定主图x轴为时间轴| plot对象 |

- 示例

```cpp
Vars
	Plot  plt;
Events
	OnInit()
	{
		plt.figure();//独立画板
		plt.setOption("x-format","time");//时间格式	
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt.line("MA1",date+time,AverageFC(Close,5));
	}
```
