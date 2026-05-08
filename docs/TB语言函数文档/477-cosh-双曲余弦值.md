---
title: "Cosh-双曲余弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=477"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "477"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Cosh-双曲余弦值

### Cosh-双曲余弦值

```cpp
Numeric Cosh(Numeric x)
```

**说明：**

> 返回参数的双曲余弦值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 要为其找到双曲线余弦的任意实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 双曲余弦值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Cosh:" + Text(Cosh(2)));
    }
```

**输出：**

> Cosh:3.762196
