---
title: "setLayout-布局/设置布局位置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2706"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2706"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# setLayout-布局/设置布局位置

### 2.5 setLayout-布局/设置布局位置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  对象必须设置figure且非figure(0)否则布局无效
-  k线位置固定为0行，0列
-  表格布局

~~~cpp
setLayout(row,column);//k线默认(0,0)
~~~

- 参数

| 参数   | 类型    | 说明                    |
| ------ | ------- | ----------------------- |
| row    | Integer | 行号，从0开始，k线默认0 |
| column | Integer | 列号，从0开始，k线默认0 |

- 示例

~~~cpp
Vars
	Plot  plt1;
	Plot  plt2;
	Plot  plt3;
Events
	OnInit()
	{
        //K线行合并
        /*目标图形,K线默认(0,0)
			|K线	|MA1|
			|    |MA2|
			|    |MA3|
		*/
		plt1.figure();
		plt2.figure();
		plt3.figure();
		plt1.setLayout(0,1);//布局在第0行第1列
		plt2.setLayout(1,1);//布局在第1行第1列
         plt3.setLayout(2,1);//布局在第2行第1列)
		plt1.setOption("x-format","time");//设置X为时间轴
		plt2.setOption("x-format","time");//设置X为时间轴
		plt3.setOption("x-format","time");//设置X为时间轴
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt1.line("MA1",date+time,AverageFC(Close,5));
		plt2.line("MA2",date+time,AverageFC(Close,5));
		plt3.line("MA3",date+time,AverageFC(Close,5));
	}
~~~
