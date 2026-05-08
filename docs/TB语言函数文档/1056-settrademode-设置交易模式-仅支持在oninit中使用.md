---
title: "SetTradeMode-设置交易模式，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1056"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1056"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetTradeMode-设置交易模式，仅支持在OnInit中使用

### SetTradeMode-设置交易模式，仅支持在OnInit中使用

```cpp
void SetTradeMode(Integer mode)
```

**说明：**

> 设置交易模式，仅支持在OnInit中使用。（暂不支持）

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mode   | Integer | 交易模式：0-普通模式(默认),1-选股测试模式 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        //设置选股测试交易模式
        SetTradeMode(1);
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
