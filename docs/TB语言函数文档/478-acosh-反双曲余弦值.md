---
title: "Acosh-反双曲余弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=478"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "478"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Acosh-反双曲余弦值

### Acosh-反双曲余弦值

```cpp
Numeric Acosh(Numeric x)
```

**说明：**

> 返回参数的反双曲余弦值。<br>
> 反双曲余弦值的双曲余弦即为该函数的参数，因此 Acosh (Cosh(x)) 等于 x

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 大于等于1的实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 反双曲余弦值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Acosh:" + Text(Acosh(2)));
    }
```

**输出：**

> Acosh:1.316958
