---
title: "onbar事件的应用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言编程技巧&content_id=2763"
product_id: "991"
keyword: "TB语言编程技巧"
content_id: "2763"
downloaded_at: "2026-05-07T08:05:07.851Z"
---

# onbar事件的应用

# onbar事件的应用

**学习焦点：**

通过这个案例主要了解onbar事件的三个细节：

##### 1. 引用参数indexs是什么？

   Indexs在历史行情存储的是所有数据源的图层号，在实时行情存储的是实时时刻接收到TICKS对应的数据源图层号。这里需要对onbar的运行机制稍微了解一下，对于历史BAR则是每根BAR只运行一次，对于实盘行情正在形成的BAR则每接收到一个新的TICK都会运行一次。

   结合本节案例，我们叠加的三个品种，历史K线的起始日期是20190716.0930，我在20190717.1000的时刻启动了这个策略交易开始接收实时TICK行情。

   在代码中我们有下面这个输出语句： 

   ~~~cpp
   FileAppend("d:/indexs.tbf",Text(data0.Time)+","+Text(data1.Time)+","+Text(data2.Date)+","+TextIntegerArray(indexs));
   ~~~

   可以看到下图的输出中从20190717.1000的时点，输出记录分为两个部分，上面是历史K线的记录，Indexs的内容是【0，1，2】；下面是实时TICK的记录，indexs的内容则是实时的时刻接收到TICKS对应的数据源图层号。比如实盘第一个时刻只接收到了1个tick,这个tick来自于图层2，所以indexs的内容就是【2】，长度为1的数组。

   <img src="https://attch.tbquant.net/attach/help/Help_Doc/TBL/img/03_007.png"  width="" />

##### 2. getbar函数如何获取bar数据，BAR属性有哪些？

   获取bar数据的函数是getbar通过在getbar前面加上data[i].的前缀来确定调取的BAR的数据源的图层号。

   Bar的属性在代码后段的commentary语句我们可以看到有8种属性。

##### 3. onbar与beginend的兼容

   可以说onbar是完全兼容beginend的。所以之前版本的beginend的代码可以完全copy到onbar中直接运行。

   不同之处在于onbar增加了indexs的引用参数，可以识别下实时TICK的接收。

**代码如下：**

~~~cpp
Params

Vars
    Numeric index;
    Bar curBar;
    Numeric i;
    Global Array<Numeric> layers;
    Global Numeric sub;
Events
OnInit()
{
    layers[0]=SubscribeBar("rb1910.SHFE", "15m", 20190716.0930);
    layers[1]=SubscribeBar("i1909.DCE", "1h", 20190716.0930);
} 
//OnBar事件，同之前版本的Begin-End，在操作界面添加商品，或者在公式中订阅Bar数据。
//收到K线行情时触发OnBar事件，参数为有更新的图层的下标数组。
Onbar(ArrayRef<Integer> indexs)
{
     if(sub == 0)
    {
        //在OnInit以外的事件中也可以订阅行情，公式自动从第一根Bar重新运行，全局变量不重置，不会再次执行OnInit
        layers[3]=SubscribeBar("IF1908.CFFEX", "1d", 20190716.0930);
        //将全局变量置为1，防止重新运行时多次订阅，形成死循环
        sub = 1;
        FileDelete("d:/indexs.txt");
    } 
    FileAppend("d:/indexs.tbf",Text(data0.Time)+","+Text(data1.Time)+","+Text(data2.Date)+","+TextArray(indexs));
    for index = 0 to GetArraySize(indexs) - 1
    {
        //GetBar函数用于获取图层的Bar结构
        //参数1为Bar结构，传出参数，用于接收Bar数据
        //参数2为回溯，取前面第几个Bar的数据
        //回溯可以不填，默认为获取当前Bar
        data[indexs[index]].GetBar(curBar);

        //回溯6，获取前面第6根bar
        data[indexs[index]].GetBar(curBar,6);
        
        //可以根据Bar获取K线的开高低收
        i = indexs[index];            //indexs[index]为图层号
        
        data[i].commentary(Text(curBar.datetime));            //bar时间 
        data[i].commentary(Text(curBar.open));            //bar开盘价
        data[i].commentary(Text(curBar.high));             //bar最高价
        data[i].commentary(Text(curBar.low));            //bar最低价
        data[i].commentary(Text(curBar.close));            //bar收盘价
        data[i].commentary(Text(curBar.volume));        //bar成交量
        data[i].commentary(Text(curBar.openInt));        //bar持仓量
        data[i].commentary(Text(curBar.turnOver));        //bar成交金额
    }
}
~~~
