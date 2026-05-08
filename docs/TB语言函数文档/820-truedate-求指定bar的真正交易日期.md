---
title: "TrueDate-求指定bar的真正交易日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=820"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "820"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TrueDate-求指定bar的真正交易日期

### TrueDate-求指定bar的真正交易日期 

```cpp
Numeric TrueDate(Numeric Length)
```

**说明：**

> 求指定bar的真正交易日期，该函数针对夜盘设计，返回指定Bar的真正交易日期，格式为YYYYMMDD的整数。周期小于日线时，该函数计算结果以18点为界，之前返回当前交易日日期，之后返回下一个交易日日期。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Length | Numeric | 要计算的bar距离当前bar的回溯数目，默认值为1 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定bar的真正交易日期 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TrueDate:" + Text(TrueDate(2)));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
