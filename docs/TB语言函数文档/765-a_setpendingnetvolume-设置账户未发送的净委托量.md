---
title: "A_SetPendingNetVolume-设置账户未发送的净委托量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=765"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "765"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SetPendingNetVolume-设置账户未发送的净委托量

### A_SetPendingNetVolume-设置账户未发送的净委托量

```cpp
Bool A_SetPendingNetVolume(String symbol, Integer netVolume, String createSource = "", Integer accountIndex = 0)
```

**说明：**

> 设置账户未发送的净委托量。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| netVolume | Integer | 未发送的净委托量 |
| createSource | String | 操作源，默认为空，即所有操作源 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示设置成功，False表示设置失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Bool ret = A_SetPendingNetVolume(Symbol, 1);
        Print("A_SetPendingNetVolume:" + IIFString(ret, "True", "False") + "," + Text(1));
    }
```

<a href="/helper?product_id=999&search= [ 案例：设置账户未发送的净委托量 ] &type=search" target=_blank> [ 案例：设置账户未发送的净委托量 ] </a>
