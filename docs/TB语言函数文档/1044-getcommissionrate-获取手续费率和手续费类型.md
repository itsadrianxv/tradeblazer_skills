---
title: "GetCommissionRate-获取手续费率和手续费类型"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1044"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1044"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetCommissionRate-获取手续费率和手续费类型

### GetCommissionRate-获取手续费率

```cpp
Bool GetCommissionRate(CommissionRateRef rate)
```

**说明：**

> 获取手续费率, 在OnInit之后调用，会重新运行公式。<br>
> v1.3.3.1版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| rate   | CommissionRateRef | <a href="/helper?product_id=999&search=手续费率&type=search" target=_blank>手续费率</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，获取失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        CommissionRate rate;
        //当前策略应用商品的默认手续费率
        GetCommissionRate(rate);
        Print("GetCommissionRate:" + Text(rate));
    }
```
