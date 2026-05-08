---
title: "BarType-当前策略应用商品数据的周期类型值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=970"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "970"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarType-当前策略应用商品数据的周期类型值

### BarType-当前策略应用商品数据的周期类型值 

```cpp
Integer BarType()
```

**说明：**

> 当前策略应用商品数据的周期类型值，该值通常和BarInterval一起使用进行数据周期的判别。数据周期的获取也可以直接使用Frequency。<br>
> 返回值如下定义：<br>
> 0 日线<br>
> 1 分钟线<br>
> 2 TICK线<br>
> 3 量线（暂不支持）<br>
> 4 周线<br>
> 5 月线<br>
> 当前数据周期为6日线，Frequency为6d，BarType等于0，BarInterval等于6；<br>
> 当前数据周期为70分钟线，Frequency为70m，BarType等于1，BarInterval等于70；<br>
> 当前数据周期为1TICK线，Frequency为tick，BarType等于2，BarInterval等于1；<br>
> 当前数据周期为10秒线，Frequency为10s，BarType等于2，BarInterval等于20；<br>
> 当前数据周期为1周线，Frequency为1w，BarType等于4，BarInterval等于1；<br>
> 当前数据周期为1月线，Frequency为1mon，BarType等于5，BarInterval等于1；<br>
> 当前数据周期为N秒(N >=60)、N日(N>=7)，建议使用Frequency，表达周期更为准确。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品数据的周期类型值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("BarType:" + Text(BarType()));
    }
```
