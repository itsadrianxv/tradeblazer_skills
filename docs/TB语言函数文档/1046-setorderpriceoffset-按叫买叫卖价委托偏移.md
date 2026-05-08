---
title: "SetOrderPriceOffset-按叫买叫卖价委托偏移"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1046"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1046"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetOrderPriceOffset-按叫买叫卖价委托偏移

### SetOrderPriceOffset-按叫买叫卖价委托偏移 

```cpp
Bool SetOrderPriceOffset(Integer offset)
```

**说明：**

> 按叫买叫卖价委托偏移。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| offset | Integer | 委托偏移 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        //获取委托偏移值
        Print("GetOrderPriceOffset:" + Text(GetOrderPriceOffset()));
        //按叫买叫卖价委托偏移
        Bool ret = SetOrderPriceOffset(5);
        Print("SetOrderPriceOffset:" + IIFString(ret, "True", "False"));
        //获取委托偏移值
        Print("GetOrderPriceOffset:" + Text(GetOrderPriceOffset()));
    }
```
