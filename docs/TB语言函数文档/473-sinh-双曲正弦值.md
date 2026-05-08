---
title: "Sinh-双曲正弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=473"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "473"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Sinh-双曲正弦值

### Sinh-双曲正弦值

```cpp
Numeric Sinh(Numeric x)
```

**说明：**

> 返回某一数字的双曲正弦值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 任意实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 双曲正弦值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Sinh:" + Text(Sinh(2)));
    }
```

**输出：**

> Sinh:3.62686
