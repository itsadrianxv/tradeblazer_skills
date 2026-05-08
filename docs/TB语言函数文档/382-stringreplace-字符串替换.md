---
title: "StringReplace-字符串替换"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=382"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "382"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StringReplace-字符串替换

### StringReplace-字符串替换

```cpp
String StringReplace(StringRef str,String search,String target)
```

**说明：**

> 将str中指定的字符串替换成目标字符串

**参数：**

| 参数名 | 类型   | 说明         |
| ------ | ------ | ------------ |
| str    | String | 原始字符串   |
| search | String | 待替换字符串 |
| target | String | 目标字符串   |

**返回值：**

| 类型   | 说明                           |
| ------ | ------------------------------ |
| String | 返回用目标字符串替换后的字符串 |

**示例：**

```cpp
Events
    OnInit()
    {
        String str = " asdfASDF 你好 ";
        String ret = StringReplace(str, "你好", "大家好");//替换字符串
        Print("StringReplace:" + ret);
        ret = StringReplace(str, " ", "");//替换字符串
        Print("StringReplace:" + ret);
    }
```

**输出：**

> StringReplace: asdfASDF 大家好 <br>
> StringReplace:asdfASDF大家好
