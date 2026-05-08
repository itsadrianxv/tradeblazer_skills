---
title: "Exact-字符串相等判断"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=369"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "369"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Exact-字符串相等判断

### Exact-字符串相等判断

```cpp
Bool Exact(String str1,String str2)
```

**说明：**

> 测试两个字符串是否完全相同，区分大小写。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| str1   | String | 待比较的第一个字符串 |
| str2   | String | 待比较的第二个字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 完全相同，则返回True；否则，返回False |

**示例：**

```cpp
Events
    OnReady()
    {
        String str1 = "你好 asdf\"\\\0001;ghjk;\0l:\";";
        String str2 = "你好 asdf\"\\\000ghjkl:\"";
        Bool ret = Exact(str1, str2);
        Print("Exact,ret:" + IIFString(ret, "True", "False"));
        
        String str3 = "你好 asdf\"\\\001;ghjk;\0l:\";";
        String str4 = "你好 asdf\"\\\00ghjkl:\"";
        ret = Exact(str3, str4);
        Print("Exact,ret:" + IIFString(ret, "True", "False"));
    } 
```

**输出：**

> Exact,ret:True<br>
> Exact,ret:False
