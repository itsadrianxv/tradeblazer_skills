---
title: "A_GetPosition-获取当前商品的仓位"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=713"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "713"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetPosition-获取当前商品的仓位

### A_GetPosition-获取当前商品的仓位

```cpp
Bool A_GetPosition(PositionRef pos, String createSource = "", Integer accountIndex = 0)
```

**说明：**

> 获取当前仓位。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| pos    | PositionRef | 用于存放仓位数据的变量 |
| createSource | String | 操作源，默认为空，即所有操作源 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Range[0:DataCount - 1]
            {
                Position pos;
                //获取当前商品的仓位
                Bool ret = A_GetPosition(pos, "", i);
                Print("A_GetPosition:" + IIFString(ret, "True", "False") + "," + Text(pos));
            }
        }
    }
```

<a href="/helper?product_id=999&search=  [ 案例：设置账户未发送的净委托量 ]&type=search" target=_blank>  [ 案例：设置账户未发送的净委托量 ]</a>
