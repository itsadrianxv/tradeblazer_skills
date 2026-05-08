---
title: "CurrentContracts-当前净持仓合约数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=892"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "892"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrentContracts-当前净持仓合约数

### CurrentContracts-当前净持仓合约数 

```cpp
Integer CurrentContracts()
```

**说明：**

> 获得当前净持仓合约数。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。<br>
> 多头持仓返回正数，空头持仓返回负数。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前净持仓合约数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("CurrentContracts:" + Text(CurrentContracts()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
