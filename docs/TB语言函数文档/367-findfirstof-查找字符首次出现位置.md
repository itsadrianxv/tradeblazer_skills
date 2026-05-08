---
title: "FindFirstOf-查找字符首次出现位置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=367"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "367"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FindFirstOf-查找字符首次出现位置

### FindFirstOf-查找字符首次出现位置

```cpp
Integer FindFirstOf(String str,String des)
```

**说明：**

> 查找字符串第一次出现在原字符串中的位置。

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
        Integer pos = FindFirstOf(str, "\\");
        Print("FindFirstOf,pos:" + Text(pos));
    }
```

**输出：**

> FindFirstOf,pos:8
