---
title: "Value-字符转数值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=373"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "373"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Value-字符转数值

### Value-字符转数值

```cpp
Numeric Value(String str)
```

**说明：**

> 将代表数字的文字串转换成数字。

**参数：**

| 参数名 | 类型 | 说明  |
| ------ | ---- | ---- |
| str    | String | 需要进行格式转换的文本字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 转换后的数值 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str = "123.456";
        Numeric dest = Value(str);
        Print("Value,dest:" + Text(dest));
    } 
```

**输出：**

> Value,dest:123.456
