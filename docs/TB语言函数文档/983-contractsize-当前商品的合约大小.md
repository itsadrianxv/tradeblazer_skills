---
title: "ContractSize-当前商品的合约大小"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=983"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "983"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ContractSize-当前商品的合约大小

### ContractSize-当前商品的合约大小 

```cpp
Numeric ContractSize()
```

**说明：**

> 当前商品的合约大小，仅对外汇有效，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前商品的合约大小 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("ContractSize:" + Text(ContractSize()));
    }
```
