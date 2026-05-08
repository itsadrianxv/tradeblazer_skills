---
title: "ContractUnit-当前策略应用商品的每张合约包含的基本单位数量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=984"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "984"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ContractUnit-当前策略应用商品的每张合约包含的基本单位数量

### ContractUnit-当前策略应用商品的每张合约包含的基本单位数量 

```cpp
Integer ContractUnit()
```

**说明：**

> 当前策略应用商品的每张合约包含的基本单位数量，支持bar回溯。对于股票来说，基本单位数量是1股，对于铜铝商品期货来说是1张合约包含多少吨标的物。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品的每张合约包含的基本单位数量 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("ContractUnit:" + Text(ContractUnit()));
    }
```
