---
title: "Intrinsic-获取期权的内在价值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1111"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1111"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Intrinsic-获取期权的内在价值

### Intrinsic-获取期权的内在价值 

```cpp
Numeric Intrinsic(Numeric AssetPr,Numeric PutCall,Numeric StrikePr)
```

**说明：**

> 获取期权的内在价值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| AssetPr | Numeric | 期权标的的价格 |
| PutCall | Numeric | <a href="/helper?product_id=999&search=期权的类型&type=search" target=_blank>期权的类型</a>，是看涨还是看跌期权 |
| StrikePr | Numeric | 期权的执行价格 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 期权的内在价值 |

**示例：**

```cpp
Vars
    Global Integer id(0);
    Global Bool subFlag(False);

Events
    OnReady()
    {
        if(!subFlag)
        {
            id = SubscribeBar(RelativeSymbol, "1d", BeginDateTime);
            subFlag = True;
        }
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Intrinsic:" + Text(Intrinsic(data[id].Close, Enum_CallOption, StrikePrice)));
    }
```
