---
title: "MarkSymbol-根据指定合约选股"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1015"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1015"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MarkSymbol-根据指定合约选股

### MarkSymbol-根据指定合约选股 

```cpp
Bool MarkSymbol(String symbol)
```

**说明：**

> 根据指定合约选股。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 指定合约 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示标记合约选股成功，False表示失败 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:Datacount - 1]
        {
            if(Close > AverageFC(Close) * 1.05)
            {
                Bool ret = MarkSymbol(RelativeSymbol);
                Print("MarkSymbol:" + IIFString(ret, "True", "False"));
            }
        }
    }
```
