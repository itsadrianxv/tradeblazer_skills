---
title: "GetGlobalVar2-获取某个字符串索引的全局变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=361"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "361"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetGlobalVar2-获取某个字符串索引的全局变量值

### GetGlobalVar2-获取某个字符串索引的全局变量值

```cpp
Numeric GetGlobalVar2(String strKey)
```

**说明：**

> 获取某个字符串索引的全局变量值。暂时只支持存储数字，可自己通过0和1来表示bool型的true和false

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strKey | String | 要获取全局变量的字符串索引，请自行保证其唯一性 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 某个索引的全局变量值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetGlobalVar2:" + Text(GetGlobalVar2("b")));
        Bool ret = SetGlobalVar2("b", 10);
        Print("SetGlobalVar2:" + IIFString(ret, "True", "False"));
        Print("GetGlobalVar2:" + Text(GetGlobalVar2("b")));
    }
```

**输出：**

> GetGlobalVar2:N/A<br>
> SetGlobalVar2:True<br>
> GetGlobalVar2:10
