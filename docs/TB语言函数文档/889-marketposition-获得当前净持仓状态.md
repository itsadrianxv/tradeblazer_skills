---
title: "MarketPosition-获得当前净持仓状态"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=889"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "889"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MarketPosition-获得当前净持仓状态

### MarketPosition-获得图表上信号的当前净持仓状态 

```cpp
Integer MarketPosition()
```

**说明：**

> 获得图表上信号的当前净持仓状态。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 图表上信号的当前净持仓状态，-1表示当前位置为持空仓，0表示当前位置为持平，1表示当前位置为持多仓 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("MarketPosition:" + Text(MarketPosition()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
