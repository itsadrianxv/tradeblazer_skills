---
title: "GetSessionCount-获取交易时间段的个数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=644"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "644"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSessionCount-获取交易时间段的个数

### GetSessionCount-获取交易时间段的个数

```cpp
Integer GetSessionCount()
```

**说明：**

> 获取公式应用商品的交易时间段的个数，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 交易时间段的个数 |

**示例：**

```cpp
Vars
    Global Integer id(0);

Events
    OnInit()
    {
         id = SubscribeBar("000001.SZSE", "1d", 20201029, 20210101);
    }

    OnReady()
    {
        Integer ret = data[id].GetSessionCount();
        Print("GetSessionCount:" + Text(ret));
    }
```
