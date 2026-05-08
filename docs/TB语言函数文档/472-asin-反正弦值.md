---
title: "Asin-反正弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=472"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "472"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Asin-反正弦值

### Asin-反正弦值

```cpp
Numeric Asin(Numeric x)
```

**说明：**

> 返回参数的反正弦值。反正弦值为一个角度，该角度的正弦值即等于此函数的参数。返回角度的单位为弧度，且范围在 - Pi /2 到 Pi /2 之间。如果要用度表示反正弦值，需将结果再乘以 180/PI()。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 角度的正弦值，必须介于 -1～1 之间 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 角度，以弧度表示 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Asin:" + Text(Asin(0.5) * 180 / Pi) + "°");
    }
```

**输出：**

> Asin:30°
