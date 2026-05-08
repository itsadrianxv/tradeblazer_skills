---
title: "ExitDate-获得最近平仓位置Bar日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=884"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "884"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ExitDate-获得最近平仓位置Bar日期

### ExitDate-获得最近平仓位置Bar日期 

```cpp
TimeStamp ExitDate()
```

**说明：**

> 获得最近平仓位置Bar日期。<br>
> 只有当MarketPosition = 0时，即没有持仓的状况下，该函数才有意义，否则返回0。<br>
> v1.3.3.0版本修改。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 最近平仓位置Bar<a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("ExitDate:" + Text(ExitDate()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
