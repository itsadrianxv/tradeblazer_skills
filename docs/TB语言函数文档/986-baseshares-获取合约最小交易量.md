---
title: "BaseShares-获取合约最小交易量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=986"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "986"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BaseShares-获取合约最小交易量

### BaseShares-获取合约最小交易量 

```cpp
Integer BaseShares()
```

**说明：**

> 获取合约最小交易量，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 合约最小交易量 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("BaseShares:" + Text(BaseShares()));
    }
```
