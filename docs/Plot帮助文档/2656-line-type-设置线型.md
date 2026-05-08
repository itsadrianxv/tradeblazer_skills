---
title: "\"line-type\"-设置线型"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2656"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2656"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "line-type"-设置线型

### 4.6 "line-type"-设置线型

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||
####  4.6.1 定义

-  属性名： "line-type"
-  属性表

| 属性值     | 类型 | 说明   | 应用场景 |
| --------- | ---- | ------ | ------------ |
| Enum_Dot   | 枚举 | 点     | 画线           |
| Enum_Line  | 枚举 | 线     | 画线           |
| Enum_Cross | 枚举 | 十字线 | 画线           |

#### 4.6.2 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
Events
	OnInit()
	{
		plt1.setOption("MA1","line-type",Enum_Dot);//将指标“MA1”的线型设置为点
		plt2.setOption("MA2","line-type",Enum_Cross);//将指标“MA2”的线型设置十字线
		plt2.figure();//独立画板
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));
		plt2.line("MA2",date+time,AverageFC(Close,5));
	}
```
