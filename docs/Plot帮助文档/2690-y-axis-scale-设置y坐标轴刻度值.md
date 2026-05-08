---
title: "\"y-axis-scale\"-设置y坐标轴刻度值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2690"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2690"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "y-axis-scale"-设置y坐标轴刻度值

### 5.7 "y-axis-scale"-设置y坐标轴刻度值

- 应用版本

| 软件版本 | 版本号  | 支持 | 说明 |
| -------- | ------- | ---- | ---- |
| TBLeader | 1.0.0.0 | ✔    |      |
| TBQuant  | 1.x.x.x | ✖    |      |

- 设置Y轴刻度属性名： "y-axis-scale"
- 属性表

| 类型                          | 说明类型      | 应用场景 |
| ----------------------------- | ------------- | -------- |
| Array<Integer>/Array<Numeric> | 指定y轴刻度值 | plot对象 |

- 示例

```cpp
Vars
	Plot  plt1;
Events
	OnInit()
	{
	    plt1.figure();//独立画板
    	Array<Numeric> scales;
    	ArrayPushBack(scales, 1);
    	ArrayPushBack(scales, 3);
    	ArrayPushBack(scales, 5);
    	ArrayPushBack(scales, 7);
    	ArrayPushBack(scales, 9);
    	plt1.setOption("y-axis-scale",scales);
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1", currentBar, AverageFC(Close,5) % 10);	
	}
```
