---
title: "Wednesday-星期三的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=597"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "597"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Wednesday-星期三的值

### Wednesday-星期三的值

```cpp
Integer Wednesday()
```

**说明：**

> 获得星期三的值：3。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 星期三的值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Wednesday:" + Text(Wednesday()));
    }
```

**输出：**

> Wednesday:3
