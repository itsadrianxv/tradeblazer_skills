---
title: "\"style\"-风格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2655"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2655"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "style"-风格

### 4.5 "style"-风格

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

#### 4.5.1 定义

-  属性名： "style"
-  属性表

| 属性值        | 类型   | 说明                 | 应用场景 |
| ------------- | ------ | -------------------- | -------- |
| Enum_Solid    | 枚举   | 实线                 | 线       |
| Enum_Dash     | 枚举   | 虚线                 | 线       |
| Enum_Broken   | 枚举   | 破折线               | 线       |
| Enum_Dash_Dot | 枚举   | 点划线               | 线       |
| Enum_Hollow 	| 枚举   | 中空               | 柱状图       |
| Enum_Fill 	| 枚举   | 填充               | 柱状图       |
| “candel”      | 字符串 | 蜡烛图（默认）       | K线      |
| “hollow”      | 字符串 | 中空蜡烛图（待支持） | K线      |
| “amer”        | 字符串 | 美国线（待支持）     | K线      |
| “close”       | 字符串 | 收盘线（待支持）     | K线      |

####  4.5.2 示例

```cpp
Vars
	Plot  plt1;
	Plot  plt2;
    Array<Bar> klines;
    Bar myKline;
Events
	OnInit()
	{
		plt1.setOption("MA1","style",Enum_Dash);	//将指标“MA1”的输出线风格设置为虚线		
		plt2.setOption("Kline","style","hollow");	//将“Kline”的风格设置为中空蜡烛图
		plt2.setOption("x-format","time");	//定义为时间轴
		plt2.setOption("MA2","style",Enum_Broken);	//将指标“MA2”的输出线风格设置为破折线
		plt2.figure();//独立画板
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",AverageFC(Close,5));
		
		GetBar(myKline);
		klines[0]=myKline;
		plt2.kline("Kline",klines);
		plt2.line("MA2",date+time,AverageFC(Close,10));
	}
```
