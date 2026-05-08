---
title: "Right-字符串右截取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=379"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "379"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Right-字符串右截取

### Right-字符串右截取

```cpp
String Right(String str,Integer lCount)
```

**说明：**

> 返回文本串的后lCount位字符串。

**参数：**

| 参数名 | 类型 | 说明  |
| ------ | ---- | ---- |
| str    | String  | 要进行截取的文本 |
| lCount | Integer | 从右开始截取的文本位数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 文本串的后lCount位字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str = "asdf\\ \"ghjkl;'";
        Print("Right,str:" + Right(str, 8));
    } 
```

**输出：**

> Right,str:"ghjkl;'
