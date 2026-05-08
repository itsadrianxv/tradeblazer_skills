---
title: "\"y-axis-type\"-设置y坐标类型"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2691"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2691"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "y-axis-type"-设置y坐标类型

### 5.8 "y-axis-type"-设置y坐标类型

- 应用版本

| 软件版本 | 版本号  | 支持 | 说明 |
| -------- | ------- | ---- | ---- |
| TBLeader | 1.0.0.0 | ✔    |      |
| TBQuant  | 1.x.x.x | ✖    |      |

- 设置Y轴类型属性名： "y-axis-type"
- 属性表

| 类型   | 说明类型        | 应用场景 |
| ------ | --------------- | -------- |
| String | 指定y轴坐标类型 | plot对象 |

- 示例

```cpp

Events
	//此处实现事件函数
    OnInit()
	{
        SubscribeBar("000001.SSE", "1d", 19900101);
        Integer layerIx = SubscribeBar("000001.SSE", "1d", 19900101);
        data[layerIx].setPlotOption("y-axis-type", "logarithm");//对数坐标
	}
```
