---
title: "Atan-反正切值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=480"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "480"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Atan-反正切值

### Atan-反正切值

```cpp
Numeric Atan(Numeric x)
```

**说明：**

> 返回参数的反正切值。反正切值为角度，其正切值即等于参数值。返回的角度值将以弧度表示，范围为 -pi/2 到 pi/2。如果要用度表示反正切值，需将结果再乘以 180/π( )。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 角度的正切值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 角度，用弧度表示 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Atan:" + Text(Atan(1) * 180 / Pi) + "°");
    }
```

**输出：**

> Atan:45°
