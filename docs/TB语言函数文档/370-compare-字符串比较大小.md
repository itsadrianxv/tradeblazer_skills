---
title: "Compare-字符串比较大小"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=370"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "370"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Compare-字符串比较大小

### Compare-字符串比较大小

```cpp
Integer Compare(String str0,String str1)
```

**说明：**

> 字符串比较大小。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| str0   | String | 比较字符串1 |
| str1   | String | 比较字符串2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 结果为0，表示字符串相等；为1，表示str0大于str1；为-1，表示str0小于str1 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str1 = "你好 asdf\"\\\0001;ghjk;\0l:\";";
        String str2 = "你好 asdf\"\\\000ghjkl:\"";
        Integer ret = Compare(str1, str2);
        Print("Compare,ret:" + Text(ret));
        
        String str3 = "你好 asdf\"\\\001;ghjk;\0l:\";";
        String str4 = "你好 asdf\"\\\00ghjkl:\"";
        ret = Compare(str3, str4);
        Print("Compare,ret:" + Text(ret));
    } 
```

**输出：**

> Compare,ret:0<br>
> Compare,ret1
