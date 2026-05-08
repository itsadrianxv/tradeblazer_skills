---
title: "Portfolio_CurrentCapital-获得按当前Bar开盘价计算的可用资金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=854"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "854"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_CurrentCapital-获得按当前Bar开盘价计算的可用资金

### Portfolio_CurrentCapital-获得按当前Bar开盘价计算的可用资金 

```cpp
Numeric Portfolio_CurrentCapital()
```

**说明：**

> 获得按当前Bar开盘价计算的可用资金。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 按当前Bar开盘价计算的可用资金 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_CurrentCapital:" + Text(Portfolio_CurrentCapital()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
