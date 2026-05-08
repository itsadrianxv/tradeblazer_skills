---
title: "Sunday-星期日的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=601"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "601"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Sunday-星期日的值

### Sunday-星期日的值

```cpp
Integer Sunday()
```

**说明：**

> 获得星期日的值：0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 星期日的值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Sunday:" + Text(Sunday()));
    }
```

**输出：**

> Sunday:0
