---
title: "SetSlippage-设置滑点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1045"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1045"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetSlippage-设置滑点

### SetSlippage-设置滑点 

```cpp
Bool SetSlippage(Integer flag, Numeric slippage)
```

**说明：**

> 设置滑点, 在OnInit之后调用，会重新运行公式。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag     | Integer | Enum_Rate_AmountPerHand(每手N元)、Enum_Rate_PointPerHand(每手N跳) 、Enum_Rate_ByFillAmount(成交金额比率)|
| slippage | Numeric | 滑点 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，设置失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Integer flag = 0;
        Numeric slippage = 0;
        //获取滑点
        Bool ret = GetSlippage(flag, slippage);
        Print("GetSlippage:" + IIFString(ret, "True", "False") + ",flag:" + Text(flag) + ",slippage:" + Text(slippage));
        //设置滑点
        ret = SetSlippage(Enum_Rate_AmountPerHand, 4);
        Print("SetSlippage:" + IIFString(ret, "True", "False"));
        //获取滑点
        ret = GetSlippage(flag, slippage);
        Print("GetSlippage:" + IIFString(ret, "True", "False") + ",flag:" + Text(flag) + ",slippage:" + Text(slippage));
    }
```
