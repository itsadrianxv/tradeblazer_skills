---
title: "FisherInv-反Fisher变换"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=573"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "573"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FisherInv-反Fisher变换

### FisherInv-反Fisher变换

```cpp
Numeric FisherInv(Numeric Price)
```

**说明：**

> 计算数值型值的反Fisher变换值。<br>
> 如果y=Fisher(x), 则FisherInv(y)=x。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求反Fisher变换的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数值型值的反Fisher变换值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //求反Fisher变换
        Print("FisherInv:" + Text(FisherInv(0.492249)));
        Print("FisherInv:" + Text(FisherInv(0)));
        Print("FisherInv:" + Text(FisherInv(-0.492249)));
    }
```

**输出：**

> FisherInv:0.456<br>
> FisherInv:0<br>
> FisherInv:-0.456
