---
title: "SetGlobalVar2-设置某个字符串索引的全局变量值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=359"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "359"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetGlobalVar2-设置某个字符串索引的全局变量值

### SetGlobalVar2-设置某个字符串索引的全局变量值

```cpp
Bool SetGlobalVar2(String strKey,Numeric dVal)
```

**说明：**

> 设置某个字符串索引的全局变量值。暂时只支持存储数字，可自己通过0和1来表示bool型的true和false。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strKey | String  | 要设置全局变量的字符索引，请自行保证其唯一性 |
| dVal   | Numeric | 要设置变量的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = SetGlobalVar2("b", 10);
        Print("SetGlobalVar2:" + IIFString(ret, "True", "False"));
        Print("GetGlobalVar2:" + Text(GetGlobalVar2("b")));
    }

```

**输出：**

> SetGlobalVar2:True<br>
> GetGlobalVar2:10
