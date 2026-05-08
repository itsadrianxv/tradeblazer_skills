---
title: "kline-绘制K线图"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2631"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2631"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# kline-绘制K线图

### 3.4 kline-绘制K线图

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  K线输出

```cpp
plt.kline(name,bars);
```

-  参数

| 参数   | 类型       | 说明     |
| ------ | ---------- | -------- |
| name   | string     | K线名称 |
| bars   | Array\<Bar\>或Bar | K线数据数组  |

-  示例

```cpp
Vars
	Plot  	plt;
	Bar 	myBar;
Events
	OnReady()
	{
		plt.figure();
		plt.setOption("x-format","time");//K线不需要显示设置
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		myBar.dateTime=date+time;
		myBar.open=Open()/10;
		myBar.high=High()/10;
		myBar.low=Low()/10;
		myBar.close=Close()/10;
		myBar.volume=Vol()/10;
		myBar.openInt=OpenInt();
		myBar.turnOver=turnOver();
		plt.kline("kline",myBar);
	}
```
