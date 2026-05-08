---
title: "数据源和RANGE"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言基础&content_id=2306"
product_id: "991"
keyword: "TB语言基础"
content_id: "2306"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# 数据源和RANGE

# 数据源

| 保留字         | 说明                                                     |
| -------------- | -------------------------------------------------------- |
| Data0-Data99** | 支持多个数据源（具体数目及支持效率与本地电脑配置相关）。 |
| Data           | 数据源数组(格式为：Data[i]，i为整数，用法同上)。         |
# RANGE扩展语法说明
格式1：range[m:n] 

格式2：range[m] m为数值一维数组变量，表示遍历数组中元素

格式3：range[i=m:n]

range[i in m:n] 与之前range[i=m:n]功能相同

range[i in m] m为数值一维数组变量 表示遍历数组中元素，通过i可以访问图层信息

```cpp
Range[i:j]
{
	代码段codes1；
}
```

如果使用range[i:j]把代码段codes1括起来，则代表这一段代码只在数据源datai到dataj的数据源运行。I要小于j,比如range[1:2]，则代表代码段codes1只在数据源data1和data2上运行。

具体例子如下：

```cpp
Range[0:1]
    {
        AvgValue1 = AverageFC(Close,FastLength);
        AvgValue2 = AverageFC(Close,SlowLength);
        PlotNumeric("MA1",AvgValue1);
        PlotNumeric("MA2",AvgValue2);        
    }
```

上面代码会在Data[0]和Data[1]上都运行，分别画出Data[0]和Data[1]的双均线。

注意：Range[i:j]内的代码运行说明如下：

-  没有指定数据源的代码，依次在Data [i]到Data [j]的bar上运行。

-  有指定数据源的代码，则在指定的数据源的bar上运行。

-  同一个公式内，可有多个并列的Range代码块，Range内不支持Range嵌套。

-  Range[m:n]中，数据源起始位置m及结束位置n可以指定，也可以为变量和参数声明，类型为简单变量。

-  如果想要得到数据源的编号，则可以这样使用

   ```cpp
   Range[i=0:1]
   {
   	Commentary(“i=”+text(i));
   }
   ```
