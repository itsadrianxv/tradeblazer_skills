---
title: "Monday-星期一的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=595"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "595"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Monday-星期一的值

### Monday-星期一的值

```cpp
Integer Monday()
```

**说明：**

> 获得星期一的值：1。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 星期一的值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Monday:" + Text(Monday()));
    }
```

**输出：**

> Monday:1
