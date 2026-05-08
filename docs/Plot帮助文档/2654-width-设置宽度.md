---
title: "\"width\"-设置宽度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2654"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2654"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "width"-设置宽度

### 4.4 "width"-设置宽度

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

#### 4.4.1 定义

-  属性名： "width"， 仅支持画线类型设置
-  属性表 

| 属性值    | 类型 | 说明    | 应用场景               |
| --------- | ---- | ------- | ---------------------- |
| Enum_1Pix | 枚举 | 1个像素 | 线 |
| Enum_2Pix | 枚举 | 2个像素 | 线 |
| Enum_3Pix | 枚举 | 3个像素 | 线 |
| Enum_4Pix | 枚举 | 4个像素 | 线 |
| Enum_5Pix | 枚举 | 5个像素 | 线 |
| Enum_6Pix | 枚举 | 6个像素 | 线 |
| Enum_7Pix | 枚举 | 7个像素 | 线 |

#### 4.4.2 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
Events
	OnInit()
	{
		plt1.setOption("MA1","width",Enum_2Pix);//将指标“MA1”的输出线宽设置为2像素
		plt2.setOption("MA2","width",Enum_5Pix);//将指标“MA2”的输出线宽设置为5像素
		plt2.figure();//独立画板
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));
		plt2.line("MA2",date+time,AverageFC(Close,5));
	}
```
