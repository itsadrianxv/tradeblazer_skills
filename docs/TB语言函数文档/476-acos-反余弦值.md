---
title: "ACos-反余弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=476"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "476"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ACos-反余弦值

### ACos-反余弦值

```cpp
Numeric Acos(Numeric x)
```

**说明：**

> 返回参数的反余弦值。反余弦值为一个角度，而该角度的余弦值即为该函数的参数。返回的角度值以弧度表示，范围是0到Pi。如果要用度表示反余弦值，需将结果再乘以 180/PI()。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 角度的余弦值，必须介于 -1～1 之间 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 角度，用弧度表示 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Acos:" + Text(Acos(0.5) * 180 / Pi) + "°");
    }
```

**输出：**

> Acos:60°
