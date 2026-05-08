---
title: "Saturday-星期六的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=600"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "600"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Saturday-星期六的值

### Saturday-星期六的值

```cpp
Integer Saturday()
```

**说明：**

> 获得星期六的值：6。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 星期六的值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Saturday:" + Text(Saturday()));
    }
```

**输出：**

> Saturday:6
