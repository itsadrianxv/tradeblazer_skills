---
title: " “color”-颜色渐变"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2653"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2653"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

#  “color”-颜色渐变

### 4.3  “color”-颜色渐变

#### 4.3.1 画线

```cpp
Vars
	Plot plt1;
	Plot plt2;
Events
	OnInit()
	{	
		plt2.figure();//独立画板
		plt2.setOption("x-format","time");//设置x轴为时间轴
	}
	
	OnBar(ArrayRef<Integer> indexs)
	{
		if(open > close)
		{
			plt1.setOption("line1","color",green);
			plt2.setOption("line2","color",green);
		}
		else
		{
			plt1.setOption("line1","color",Red);
			plt2.setOption("line2","color",Red);
		}
		plt1.line("line1",(High+Low)/2);
		plt2.line("line2",date+time,(High+Low)/2);
	}
```

#### 4.3.2 文本

```cpp
Vars
	Plot plt1;
	Plot plt2;
Events
	OnInit()
	{	
		plt2.figure();//独立画板
		plt2.setOption("x-format","time");//设置x轴为时间轴
		plt2.setOption("line2","color",Red());//设置颜色
	}
	
	OnBar(ArrayRef<Integer> indexs)
	{
		if(open > close)
		{
			plt1.setOption("line1","color",Green);
			plt2.setOption("line2","color",green);
		}
		else
		{
			plt1.setOption("line1","color",Red);
			plt2.setOption("line2","color",Yellow);
		}
		plt1.text("line1",(High+Low)/2,"text");
		plt2.text("line2",date+time,(High+Low)/2,"text");
	}
```
