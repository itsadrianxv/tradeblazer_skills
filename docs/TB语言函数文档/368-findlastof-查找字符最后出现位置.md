---
title: "FindLastOf-查找字符最后出现位置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=368"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "368"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FindLastOf-查找字符最后出现位置

### FindLastOf-查找字符最后出现位置

```cpp
Integer FindLastOf(String str,String des)
```

**说明：**

> 查找字符串最后一次出现在原字符串中的位置。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| str    | String | 原字符串 |
| des    | String | 查找字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 原字符串该位置的下标索引，下标索引从0开始，查找失败返回无效值 |

**示例：**

```cpp
Events
    OnReady()
    {
        String str = "你好 asdf\"\\ghjkl ;'\\\"";
        Integer pos = FindLastOf(str, "\\");
        Print("FindLastOf,pos:" + Text(pos));
    }
```

**输出：**

> FindLastOf,pos:17
