---
title: "AddTradeFlag-忽略自动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1028"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1028"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AddTradeFlag-忽略自动

### AddTradeFlag-忽略自动 

```cpp
void AddTradeFlag(Integer flag)
```

**说明：**

> 忽略自动。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | <a href="/helper?product_id=999&search=忽略自动方向&type=search" target=_blank>忽略自动方向</a> |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        AddTradeFlag(Enum_Trade_Ignore_Buy());//忽略多开
        AddTradeFlag(Enum_Trade_Ignore_Sell());//忽略多平
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Buy(1);
            Sell(1);
            SellShort(1);
            BuyToCover(1);
        }
    }
```
