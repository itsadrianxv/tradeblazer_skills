---
title: "LargestWinTrade-获得最大单次交易盈利数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=904"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "904"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LargestWinTrade-获得最大单次交易盈利数

### LargestWinTrade-获得最大单次交易盈利数

```cpp
Integer LargestWinTrade()
```

**说明：**

> 获得最大单次交易盈利数，已考虑交易费用。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 最大单次交易盈利数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("LargestWinTrade:" + Text(LargestWinTrade()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
