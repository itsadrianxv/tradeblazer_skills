---
title: "A_SetBlackList-设置账户报单黑名单"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=786"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "786"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SetBlackList-设置账户报单黑名单

### A_SetBlackList-设置账户报单黑名单

```cpp
Bool A_SetBlackList(Integer blackCreateID, Array<String> whiteCreateSources, Integer accountIndex = 0)
```

**说明：**

> 设置账户报单黑名单。<br>
> 需要开启自动交易才会生效，可在 交易 =》黑白名单 中查看。<br>
> v1.3.3.7.p5版本新增。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| blackCreateID      | Integer  | 黑名单操作源ID |
| whiteCreateSources | Array&lt;String&gt; | 白名单操作源集合 |
| accountIndex       | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Vars
    Global Integer sendCount(0);
Events
    OnReady()
    {
        Array<String> whiteCreateSources;
        ArrayPushBack(whiteCreateSources, A_GetOrderCreateSource);
        Bool ret = A_SetBlackList(Enum_Trade_Source_Program, whiteCreateSources);
        Print("A_SetBlackList:" + IIFString(ret, "True", "False") );
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2 && sendCount == 0)
        {
	        //发开仓单
            Array<Integer> orders;
            //指定账户指定合约开多头单
            Bool ret = A_Buy(Symbol, 1, Q_AskPrice, orders, "", "");
            Print("A_Buy:" + IIFString(ret, "True", "False") + "," + TextArray(orders));
            if(ret)
            {
                sendCount = sendCount + 1;
            }
        }
    }

```
