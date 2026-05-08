---
title: "SetTradeSide-设置交易方向，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1055"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1055"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetTradeSide-设置交易方向，仅支持在OnInit中使用

### SetTradeSide-设置交易方向，仅支持在OnInit中使用

```cpp
void SetTradeSide(Integer side)
```

**说明：**

> 设置交易方向，仅支持在OnInit中使用。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| side   | Integer | 交易方向：0-普通(默认),1-双向持仓,(还未支持：2-单向多头,3-单向空头,4-空转多头,5-多转空头) |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //设置双向持仓交易方向
        SetTradeSide(1);
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        if(MarketPosition <>1 && Close > AvgPrice * 1.001)
        {
            Buy(0,Open);
        }
        if(MarketPosition <>-1 && Close < AvgPrice * 1.001)
        {
            SellShort(0,Open);
        }
    }
```
