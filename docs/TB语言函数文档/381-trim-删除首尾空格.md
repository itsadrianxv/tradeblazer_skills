---
title: "Trim-删除首尾空格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=381"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "381"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Trim-删除首尾空格

### Trim-删除首尾空格

```cpp
String Trim(String str)
```

**说明：**

> 将给定字符串首尾的空格去除

**参数：**

| 参数名 | 类型   | 说明       |
| ------ | ------ | ---------- |
| str    | String | 原始字符串 |

**返回值：**

| 类型   | 说明                   |
| ------ | ---------------------- |
| String | 去除手尾空格后的字符串 |

**示例：**

```cpp
Events
    OnInit()
    {
        String src = " asdfASDF 你好 ";
        String dest = Trim(src);
        Print("Trim,size:" + Text(Len(dest)) + ",dest:" + dest);
    }
```

**输出：**

> Trim,size:11,dest:asdfASDF 你好
