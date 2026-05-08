---
title: "\"color\"-设置颜色"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2652"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2652"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "color"-设置颜色

### 4.2 "color"-设置颜色

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

#### 4.2.1 定义

-  属性名： "color"
-  属性表

| 属性值    | 类型 | 说明    |
| --------- | ---- | ------- |
| Black | 枚举 | 黑色 |
| Blue  | 枚举 | 蓝色 |
| Red  | 枚举 | 红色 |
| White  | 枚举 | 白色 |
| Yellow  | 枚举 | 黄色 |
| N  | 数值 | ARGB值 |

#### 4.2.2 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
Events
	OnInit()
	{
		plt1.setOption("MA1","color",White);//将指标“MA1”的输出颜色设置为白色
		plt2.setOption("MA2","color",Yellow);//将指标“MA2”的输出颜色设置为黄色
		plt2.figure();//独立画板
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));
		plt2.line("MA2",date+time,AverageFC(Close,5));
	}
```
