---
title: "Upper-字符串转大写"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=372"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "372"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Upper-字符串转大写

### Upper-字符串转大写

```cpp
String Upper(String str)
```

**说明：**

> 将一个文字串中的所有小写字母转换为大写字母，不改变文字串中的非字母的字符。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| str    | String | 要转换为大写字母的文字串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 转换后的字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str = "你好 asdf";
        String dest = Upper(str);
        Print("Upper,dest:" + dest);
    } 
```

**输出：**

> Upper,dest:你好 ASDF
