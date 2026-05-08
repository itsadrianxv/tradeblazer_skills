---
title: "Frequency-获取周期范围"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=971"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "971"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Frequency-获取周期范围

### Frequency-获取周期范围 

```cpp
String Frequency()
```

**说明：**

> 获取周期范围，用户也可以使用BarType+BarInterval来获取数据周期。<br>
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
| String | 周期范围 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Frequency:" + Frequency());
    }
```
