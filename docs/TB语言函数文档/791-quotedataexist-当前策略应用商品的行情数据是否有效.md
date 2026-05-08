---
title: "QuoteDataExist-当前策略应用商品的行情数据是否有效"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=791"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "791"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# QuoteDataExist-当前策略应用商品的行情数据是否有效

### QuoteDataExist-当前策略应用商品的行情数据是否有效 

```cpp
Bool QuoteDataExist()
```

**说明：**

> 当前策略应用商品的行情数据是否有效，如果当前数据源订阅实时行情，并且是最后一根bar，则行情数据有效。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 如果数据已经准备好，返回True，则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Bool ret = QuoteDataExist();
            Print("QuoteDataExist:" + IIFString(ret, "True", "False"));
            if(ret)
            {
                Print("Q_Last:" + Text(Q_Last));
            }
        }
    }
```
