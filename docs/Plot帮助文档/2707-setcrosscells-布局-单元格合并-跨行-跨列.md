---
title: "setCrossCells-布局/单元格合并/跨行/跨列"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2707"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2707"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# setCrossCells-布局/单元格合并/跨行/跨列

### 2.6 setCrossCells-布局/单元格合并/跨行/跨列

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

```
setCrossCells(rows,columns);
```

- 参数

| 参数    | 类型    | 说明          |
| ------- | ------- | ------------- |
| rows    | Integer | 跨行数，默认1 |
| columns | Integer | 跨列数，默认1 |

- 示例

~~~cpp
Vars
	Plot  plt1;
	Plot  plt2;
	Plot  plt3;
	Plot  plt4;
	Plot  plt5;
Events
	OnInit()
	{
		//K线列合并
		//Plot行、列合并
		/*目标图形,K线默认(0,0)
			|K线	   |MA1|
			|M2 |MA3    |
			|   |MA4|MA5|
		*/
		
		plt1.figure();
		plt2.figure();
		plt3.figure();
		plt4.figure();
		plt5.figure();
		plt1.setLayout(0,2);//布局在第0行第2列
		plt2.setLayout(1,0);//布局在第1行第0列
		
		plt3.setLayout(1,1);//布局在第1行第1列
		plt3.setCrossCells(1,2);//跨2列
		
		plt4.setLayout(2,1);//布局在第2行第1列
		plt5.setLayout(2,2);//布局在第2行第2列
		
		plt1.setOption("x-format","time");//设置X为时间轴
		plt2.setOption("x-format","time");//设置X为时间轴
		plt3.setOption("x-format","time");//设置X为时间轴
		plt4.setOption("x-format","time");//设置X为时间轴
		plt5.setOption("x-format","time");//设置X为时间轴
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",date+time,AverageFC(Close,5));
		plt2.line("MA2",date+time,AverageFC(Close,5));
		plt3.line("MA3",date+time,AverageFC(Close,5));
		plt4.line("MA4",date+time,AverageFC(Close,5));
		plt5.line("MA5",date+time,AverageFC(Close,5));
	}
~~~
