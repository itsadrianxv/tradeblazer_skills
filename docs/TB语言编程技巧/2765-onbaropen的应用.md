---
title: "onbaropen的应用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2765"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2765"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# onbaropen的应用

onbaropen的应用

**学习焦点：**

通过这个案例主要了解下onbaropen的使用，以及onbar和onbaropen的区别。

Onbaropen与onbar运行机制的唯一区别在于在实时行情的BAR上，onbar是每个TICK都会驱动代码运行一次，而onbaropen只在这根BAR的第一个TICK才会驱动代码运行一遍。

**代码如下:**

~~~cpp
Params
    //此处添加参数
    Numeric FastLength(5);
    Numeric SlowLength(20);
Vars
    Numeric AvgValue1; 
    Numeric AvgValue2;
    Global Integer i(0);
    Global Integer currentbarlast(0);
Defs
    Integer LogFile(String str)
    {
        FileAppend("d:/"+FormulaName()+".tbf","["+Text(SystemDateTime())+"] "+ str);
        Return 0;
    }

Events
    //此处实现事件函数
    
    //初始化事件函数，策略运行期间，首先运行且只有一次
    OnInit()
    {
        SubscribeBar("rb1910.SHFE","1m",DateTimeAdd(SystemDateTime(),-300*60));
    }
    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组.
    //区别于onbar的地方在于只在实时行情bar的第一个TICK运行
    OnBarOpen(ArrayRef<Integer> indexs)
    {        
        If(CurrentBar>CurrentBarlast)
        {
	    	LogFile("newbar begin!");
            i=0;
        }
        Else
            i=i+1;
        CurrentBarlast=CurrentBar;
        LogFile("newbar ticksnum ="+Text(i));
        AvgValue1 = Average (Close,FastLength);
        AvgValue2 = Average(Close,SlowLength);
        PlotNumeric("MA1",AvgValue1);
        PlotNumeric("MA2",AvgValue2);                
        
        If(MarketPosition <>1 && AvgValue1 > AvgValue2)
        {
            Buy(1,Open);
        }
        
        If(MarketPosition <>-1 && AvgValue1 < AvgValue2)
        {
            SellShort(1,Open);
        }
    }
~~~
