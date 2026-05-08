---
title: "GetTBProfileString-读取公式信息文件指定块中的键名对应的字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1139"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1139"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetTBProfileString-读取公式信息文件指定块中的键名对应的字符串

### GetTBProfileString-读取公式信息文件指定块中的键名对应的字符串 

```cpp
String GetTBProfileString(String strSection,String strKey)
```

**说明：**

> 读取公式信息文件指定块中的键名对应的字符串，读取字符串长度不能超过256字节，配合SetTBProfileString使用。 

**参数：**

| 参数名     | 类型   | 说明               |
| ---------- | ------ | ------------------ |
| strSection | String | 指定的信息块的块名 |
| strKey     | String | 指定的信息的键名   |

**返回值：**

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| String | 返回值为读取的字符串，不成功则返回字符串的<a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a> InvalidString |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        SetTBProfileString(Symbol,"Close",Text(Close));
        String val = GetTBProfileString(Symbol, "Close");
        Print("GetTBProfileString:" + val);
    }
```
