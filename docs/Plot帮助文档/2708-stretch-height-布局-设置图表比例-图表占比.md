---
title: "\"stretch-height\"-布局/设置图表比例/图表占比"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2708"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2708"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "stretch-height"-布局/设置图表比例/图表占比

### 2.7 "stretch-height"-布局/设置图表比例/图表占比

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 所有版本 | ✖ ||

```
plt.setOption("stretch-height"，Numeric value);
```

- 参数

| 参数    | 类型    | 说明          |
| ------- | ------- | ------------- |
| "stretch-height"    | String | 属性名称 |
| value | Numeric | 设置相对主图比例，主图为1，如值为2 表现为1：2 |

- 示例

```CPP
Vars
	Plot  plt1;
	Plot  plt2;
	Plot  plt3;
Events
	OnInit()
	{
        Range[0:DataCount - 1]
        {  
            plt1.figure(0); //与k线同一个画板，独立图表
            plt2.figure(0); //与k线同一个画板，独立图表
            plt3.figure(0); //与k线同一个画板，独立图表
            plt1.setOption("stretch-height",1); //设置plt1图表高度与k线图表高度比1：1
            plt2.setOption("stretch-height",0.5); //设置plt2图表高度与k线图表高度比1：2
            plt3.setOption("stretch-height",3); //设置plt3图表高度与k线图表高度比3：1
        }
	}
	OnBar(ArrayRef<Integer> indexs)
	{
        Range[0:DataCount - 1]
        {
            plt1.line("MA1",date+time,AverageFC(Close,5));
            plt2.line("MA2",date+time,AverageFC(Close,10));
            plt3.line("MA3",date+time,AverageFC(Close,15));
        }
	}
```
