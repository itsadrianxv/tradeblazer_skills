---
title: "subplot-叠加"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2704"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2704"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# subplot-叠加

### 2.3 subplot-叠加

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ |  |
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

-  设置figure后叠加无效
-  不同画板可以叠加，共用同一个坐标系，y坐标取[0%-100%]相对占比
-  与通过设置“margin-top”、“margin-bottom”属性调整叠相对坐标系类似

~~~cpp
childPlt.subplot(parentPlt);
~~~

-  参数			

| 参数|类型|说明|
| ------- | ------ | ------|
| parentPlt |Plot对象 |主图对象 |

- 叠加到k线示例

```cpp
Vars
	Plot  plt;
Events
	OnBar(ArrayRef<Integer> indexs)
	{
		plt.line("MA1",AverageFC(Close,5));
	}
```

- 叠加到plot示例

~~~cpp
Vars
	Plot  parent;//主图
	Plot  child;//叠加对象
Events
	OnInit()
	{
		parent.figure();	//独立画板
		parent.setOption("x-format","time");//设置X为时间轴
		child.subplot(parent);//child叠加到parent主图上显示
	}
	OnBar(ArrayRef<Integer> indexs)
	{
		parent.line("MA1",date+time,AverageFC(Close,5));
		parent.line("MA11",date+time,AverageFC(Close,10));//同一个Plot画图
		child.barv("MA3",date+time,Vol);//subplot叠加
	}
~~~
