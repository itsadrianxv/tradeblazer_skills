---
title: "clear-清空一段绘图"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2698"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2698"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# clear-清空一段绘图

### 7.2 clear-清空一段绘图  

```cpp
Params
	Numeric FastLength(5);// 短期指数平均线参数
	Numeric SlowLength(20);// 长期指数平均线参数
Vars
	Series<Numeric> AvgValue1; 
	Series<Numeric> AvgValue2;
	
	Plot plt;
Events
	OnBar(ArrayRef<Integer> indexs)
	{
		AvgValue1 = AverageFC(Close,FastLength);
		AvgValue2 = AverageFC(Close,SlowLength);
		plt.line("MA1",AvgValue1);
		plt.line("MA2",AvgValue2);		
        if(BarStatus == 2)
        {
            plt.clear("MA1",date[100] + Time[100],Date+Time); //清理MA1保留MA2
        }
	}
```

### 7.2 clear-清空plot对象上所有绘图  

```cpp
Params
	Numeric FastLength(5);// 短期指数平均线参数
	Numeric SlowLength(20);// 长期指数平均线参数
Vars
	Series<Numeric> AvgValue1; 
	Series<Numeric> AvgValue2;
	
	Plot plt;
Events
	OnBar(ArrayRef<Integer> indexs)
	{
		AvgValue1 = AverageFC(Close,FastLength);
		AvgValue2 = AverageFC(Close,SlowLength);
		plt.line("MA1",AvgValue1);
		plt.line("MA2",AvgValue2);		
        if(BarStatus == 2)
        {
            plt.clear();
        }
	}
```

### 7.2 clear-清空plot对象上某一个绘图  

```cpp
Params
	Numeric FastLength(5);// 短期指数平均线参数
	Numeric SlowLength(20);// 长期指数平均线参数
Vars
	Series<Numeric> AvgValue1; 
	Series<Numeric> AvgValue2;
	
	Plot plt;
Events
	OnBar(ArrayRef<Integer> indexs)
	{
		AvgValue1 = AverageFC(Close,FastLength);
		AvgValue2 = AverageFC(Close,SlowLength);
		plt.line("MA1",AvgValue1);
		plt.line("MA2",AvgValue2);		
        if(BarStatus == 2)
        {
            plt.clear("MA1");
        }
	}
```
