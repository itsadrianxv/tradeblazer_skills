---
title: "ReStart应用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2770"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2770"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# ReStart应用

ReStart应用：选股加波段交易的系统实现

**学习焦点：**

通过这个案例主要了解下restart的应用，可以很方便地把之前必须通过多次手工设置才能实现的繁琐工作全部自动化。

1. restart是重启策略交易，所以所有变量包括全局变量都会初始化。所以运行过程中要把需要保留的信息写到本地。

2. restart是重启策略交易，所以数据源也可以全部初始化。这个需要自己加条件进行区分。 

**策略思路：**

1. 给定初始股票池，根据一定规则进行选股，确定子股票池；

2. 对自股票池加载波段交易策略，进行波段交易。

**代码实现：**

~~~cpp
Params
    //此处添加参数
    Numeric choosedate(20200102);         //选股日期
    Numeric beginTime(20190101.090000);   //开始时间
    String dicname1("F1010010006");       //板块节点（科创板）
    string base1("stocktrade");           //股票池存储标志的块名
    String name1("choosecode");           //股票池存储标志的键名
    String freq1("1d");                   //选股周期
    String freq2("5m");                   //交易周期
    Numeric hllen(20);                    //波段参数
Vars
    //此处添加变量
    Global String myfreq;                //数据周期
    Global Integer i(0);                 //循环变量
    Global Integer n;                    //股票池个数
    Global Array<String> myArray;        //股票池代码
    Global Array<String> subarray;       //子股票池代码
    Global Array<Numeric> zdf;           //涨跌幅
    Global Array<Integer> id1;           //数组下标
    Global Array<Integer> id2;           //数组下标
    Series<Numeric> highline;            //高点通道
    Series<Numeric> lowline;             //低点通道
    Global string choosecode;            //选股时间
    Global string dicsymbol;             //基础数据关联标的
    Global string dicname;               //基础数据的键名
Defs
    //写文件函数的定义
    Integer LogFile(String str)
    {
        FileAppend("d://"+FormulaName()+".tbf","["+Text(SystemDateTime())+"] "+ str);
        Return 0;
    }
Events
    OnInit()
    {
        //从数据库读取子股票池是否有选好的标志 无效值则没有选好，choosedone则表示选好了
        choosecode=GetTBProfileString(base1,name1);
        LogFile("begin...choosecode="+choosecode);
        //根据股票池是否确立，确定行情订阅
        if(choosecode==InvalidString)
        {
            FileDelete("d://"+FormulaName()+".txt");
            LogFile("init1...choosecode="+choosecode);
            myfreq=freq1;
            dicsymbol=dicname1;
            dicname="TB_INDUSTRY";
        }
        Else
        {
            myfreq=freq2;
            dicsymbol="myindustry";
            dicname="001";
        }  
        GetDicValue(dicname,dicsymbol,SystemDateTime(),myArray);
        n=GetArraySize(myArray);
        LogFile("myArray="+TextArray(myArray));
        //订阅行情
        For i=0 To n-1
        {    //加载所有成分合约到图层
            SubscribeBar(myArray[i],myfreq,beginTime);
        }
        SetBackBarMaxCount(1);
        //SetInitCapital(20000000);
    }
     OnBar(ArrayRef<Integer> indexs)
    {
        //选股
        if(choosecode==InvalidString)
        {
            //涨跌幅排序筛选股票
            if(date==choosedate)
            {
                //涨跌幅排序选取跌幅前三名作为股票池
                Range[i=0:n-1]
                {    
                    zdf[i]=Close/Open-1;
                    id1[i]=i;
                    id2[i]=i;
                }
                SortIds(zdf,id1,id2,0,n-1,True);
                for i=0 to 2
                {
                    subarray[i]=myArray[id1[i]];
                }
                LogFile("subarray="+TextArray(subarray));
                SetDicValue("001","myindustry",SystemDateTime(),subarray,True);
                LogFile("subarray write done!");
                SetTBProfileString(base1,name1,"choosedone!");
                ReStart;
            }
        }
        Else //波段交易
        {
            Range[0:n-1]
            {
                highline=highest(High[1],hllen);
                lowline=Lowest(Low[1],hllen);
                PlotNumeric("highline",highline);
                PlotNumeric("lowline",lowline);
                if(MarketPosition<>1 and High>=highline)
                    Buy(200,Max(Open,highline));
                If(MarketPosition==1 and DateDiff(entrydate,Date)>0 and Low<=lowline)
                    Sell(0,Min(Open,lowline));
            }
        } 
    }
~~~

**运行结果：**

<img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_012.png"  width="" />

<img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_013.png"  width="" />

#### 案例十三：事件发送

**学习焦点：**

这个案例主要是演示用户如何使用事件发送函数。在这个案例中我们使用了一个简单的四周法则来进行选股，然后利用事件发送函数将选股结果发送到自定义的行情报价。

**【注意】** 事件发送的内容存储在一个MAP里面。这个MAP需要给两个键值进行赋值，一个是instruments这个是用户选出的股票代码，格式以逗号进行分割。另一个是industry，这个是行情报价的板块名称，需要指定二级和三级板块名，格式以下划线分割。

**工作区设置：**

工作区分为左右两个部分，左边是行情报价，右边是策略交易单元。

策略交易单元，我们数据源选择上证50的成分股。

<img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_014.png"  width="" />

**公式代码：**

~~~cpp
Params
	Numeric length(20);	   //四周周期
Vars  
	Map<String,String> context;   //推送自定义合约的MAP
	Global String tmpSyms; 		  //自定义合约的股票	
	Global Numeric senddatetime;  //推送的时间	
	Series<Numeric> highline;	  //四周高点
Events
OnBar(ArrayRef<Integer> indexs)    
{        
	Range[0:DataSourceSize -1]        
	{            
		highline=highest(high[1],length);
		PlotNumeric("highline",highline);
		if(barstatus==2 and High>highline)   //根据四周进行选股
			tmpSyms = tmpSyms+Symbol+",";                   
	}        
	//最后一根BAR推送一次	
	if(BarStatus==2 and senddatetime<>Date+Time)
	{
		Commentary(tmpSyms);
		context["合约集合"]=tmpSyms;//选股合约
		context["板块名称"]="选股板块_自定义1";//自定义行情设置，格式是：一级板块_二级板块
		context["添加方式"]="override";//更新方式：override,append 
		PublishEvent("系统-选股事件",context,"行情报价");//发送选股事件到行情报价
		senddatetime=Date+time;
	}   
}
~~~
