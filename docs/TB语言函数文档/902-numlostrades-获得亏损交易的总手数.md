---
title: "NumLosTrades-获得亏损交易的总手数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=902"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "902"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NumLosTrades-获得亏损交易的总手数

### NumLosTrades-获得亏损交易的总手数

```cpp
Integer NumLosTrades()
```

**说明：**

> 获得亏损交易的总手数，已考虑交易费用。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 亏损交易的总手数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("NumLosTrades:" + Text(NumLosTrades()));
    }
```
<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
