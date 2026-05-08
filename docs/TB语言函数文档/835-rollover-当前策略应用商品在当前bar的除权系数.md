---
title: "Rollover-当前策略应用商品在当前Bar的除权系数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=835"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "835"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Rollover-当前策略应用商品在当前Bar的除权系数

### Rollover-当前策略应用商品在当前Bar的除权系数 

```cpp
Numeric Rollover()
```

**说明：**

> 当前策略应用商品在当前Bar的除权系数， 除权系数=除权后价格/除权前价格，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的除权系数 |

**示例：**

```cpp
Events
    OnInit()
    {
        AddDataFlag(Enum_Data_RolloverBackWard);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Rollover:" + Text(Rollover()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
