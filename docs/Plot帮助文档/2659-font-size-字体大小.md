---
title: "\"font-size\"-字体大小"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2659"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2659"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "font-size"-字体大小

### 4.9 "font-size"-字体大小

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

#### 4.9.1 定义

-  属性名： "font-size"
-  属性表

| 属性值 | 类型 | 说明         | 应用场景 |
| ------ | ---- | ------------ | -------------- |
| value   | Integer | 字体字号   | 设置字体大小         |

#### 4.9.2 示例

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{	
		plt.setOption("text","font-size",15); //设置字体大小为15号
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		plt.text("text",High,"高");
	}
```

#### 4.9.3 大小渐变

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
			plt2.setOption("line2","font-size",32);//输出32号字体
		}
		else
		{
			plt2.setOption("line2","font-size",12);//输出12号字体
		}
		plt1.text("line1",(High+Low)/2,"text");
		plt2.text("line2",date+time,(High+Low)/2,"text");
	}
```
