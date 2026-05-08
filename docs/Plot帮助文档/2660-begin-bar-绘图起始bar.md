---
title: "\"begin-bar\"-绘图起始bar"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2660"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2660"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "begin-bar"-绘图起始bar

### 4.10 "begin-bar"-绘图起始bar

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 所有版本 | ✖ ||

#### 4.10.1 定义

-  属性名： "begin-bar"
-  属性表

| 属性值 | 类型 | 说明         | 应用场景 |
| ------ | ---- | ------------ | -------------- |
| value   | Integer | 绘图起始bar大小   | 从绘图起始bar开始绘图有效         |

#### 4.10.2 示例

```cpp
Events
	OnReady()
	{
		Range[0:DataSourceSize() - 1]
		{
			setPlotOption("AdpMa", "begin-bar", 10);
		}
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		Range[0:DataSourceSize() - 1]
		{
           PlotNumeric("AdpMa",High());	
		}
	}
```
