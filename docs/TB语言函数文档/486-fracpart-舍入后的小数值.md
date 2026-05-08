---
title: "FracPart-舍入后的小数值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=486"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "486"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FracPart-舍入后的小数值

### FracPart-舍入后的小数值

```cpp
Numeric FracPart(Numeric x)
```

**说明：**

> 返回实数舍入后的小数值。等于 x - IntPart(x)。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要计算其小数值的实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 实数舍入后的小数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回实数舍入后的小数值
        Print("FracPart:" + Text(FracPart(123.456)));
        Print("FracPart:" + Text(FracPart(0)));
        Print("FracPart:" + Text(FracPart(-123.456)));
    }
```

**输出：**

> FracPart:0.456<br>
> FracPart:0<br>
> FracPart:0.544
