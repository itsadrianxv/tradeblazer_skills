---
title: "Rerun的应用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2769"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2769"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# Rerun的应用

Rerun应用：参数自动优化及应用

**学习焦点：**

通过这个案例主要理解下rerun函数的使用。

1. Rerun重新运行公式，但并不运行oninit

2. 全局变量也不进行初始化

3. rerun只能在策略交易应用，在策略研究无效

**策略思路：**

普通的高低点通道策略，如何在代码中根据历史行情选择最优参数，应用到接下来的交易当中。

**代码如下：**

~~~cpp
Params
    Numeric nums(5);        //确定参数数组的最大下标
Vars
    Series<Numeric> highline;     //高点通道
    Series<Numeric> lowline;    //低点通道
    Global Array<Numeric> hllen;    //通道参数的数组
    Global Array<Numeric> profit;    //每个参数对应的历史测试的净利润
    Global Array<Integer> id1;        //排序数组下标
    Global Array<Integer> id2;        //排序数组下标
    Global Integer i;                //循环变量
    Global Numeric optdone(0);        //是否完成优化
Defs
    //写文件函数的定义
    Integer LogFile(String str)
    {
        FileAppend("d://"+FormulaName()+".tbf","["+Text(SystemDateTime())+"] "+ str);
        Return 0;
    }
Events
    //此处实现事件函数
    //初始化事件函数，策略运行期间，首先运行且只有一次
    OnInit()
    {
        //订阅行情
        SubscribeBar("rb888.SHFE","1d",DateTimeAdd(SystemDateTime(),-300*24*3600));
        //设置参数优化的范围，以及排序下标数组的初始化
        for i=0 to nums        
        {
            hllen[i]=5*(i+1);
            id1[i]=i;
        }
        id2=id1;
        i=0;
        FileDelete("d://"+FormulaName()+".txt");
    }
    OnReady()
    {
        SetMarginRate(0.1);                                //将保证金比率设置为10%。
        SetCommissionRate(Enum_Rate_ByFillAmount, 5.0);  //手续费设置为成交金额的万分之5
        SetSlippage(Enum_Rate_PointPerHand, 1.0);            //滑点设置为一手1跳
    }
    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    OnBar(ArrayRef<Integer> indexs)
    {
        //计算指标
        highline=Highest(High[1],hllen[i]);
        lowline=Lowest(Low[1],hllen[i]);
        PlotNumeric("highline",highline);
        PlotNumeric("lowline",lowline);                
        //进行交易
        If(MarketPosition <>1 && high>=highline)
        {
            Buy(1,max(highline,Open));
        }
        If(MarketPosition <>-1 && low<=lowline)
        {
            SellShort(1,min(lowline,Open));
        }
        //是否改变参数进行优化
        If(Date==20190730 and optdone==0)
        {
            profit[i]=NetProfit;
            //继续优化
            if(i<nums)
            {
                LogFile("ReRun...i="+Text(i));
                i=i+1;
                ReRun();
            }    
            Else//优化完成，排序选择最优参数进行交易。
            {
                SortIds(profit,id1,id2,0,nums,False);
                i=id1[0];
                optdone=1;
                LogFile("ReRun...thebest="+Text(i));
                LogFile(TextArray(profit));
                ReRun();
            }
        }
    }
~~~

**运行结果：**

<img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_010.png"  width="" />

<img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_011.png"  width="" />
