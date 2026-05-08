---
title: "Lower-字符串转小写"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=371"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "371"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Lower-字符串转小写

### Lower-字符串转小写

```cpp
String Lower(String str)
```

**说明：**

> 将一个文字串中的所有大写字母转换为小写字母，不改变文字串中的非字母的字符。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| str    | String | 要转换为小写字母的文字串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 转换后的字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str = "你好 ASDF";
        String dest = Lower(str);
        Print("Lower,dest:" + dest);
    } 
```

**输出：**

> Lower,dest:你好 asdf
