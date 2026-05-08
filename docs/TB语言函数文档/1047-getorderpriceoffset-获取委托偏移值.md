---
title: "GetOrderPriceOffset-获取委托偏移值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1047"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1047"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetOrderPriceOffset-获取委托偏移值

### GetOrderPriceOffset-获取委托偏移值 

```cpp
Integer GetOrderPriceOffset()
```

**说明：**

> 获取委托偏移值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 获取的委托偏移值，返回无效值表示没启用委托偏移 |

**示例：**

```cpp
Events
    OnInit()
    {
        //获取委托偏移值
        Print("GetOrderPriceOffset:" + Text(GetOrderPriceOffset()));
    }
```
