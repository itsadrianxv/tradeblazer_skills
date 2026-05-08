---
title: "SetTBProfileString2File-把给定的键名及其值写入到指定文件的相应块中"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1140"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1140"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetTBProfileString2File-把给定的键名及其值写入到指定文件的相应块中

### SetTBProfileString2File-把给定的键名及其值写入到指定文件的相应块中 

```cpp
Bool SetTBProfileString2File(String strPath,String strSection,String strKey,String strValue,Bool anync = True)
```

**说明：**

> 把给定的键名及其值写入到指定文件的相应块中，写入字符串长度不能超过256字节，否则无法正常读出，配合GetTBProfileString2File使用。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strPath    | String | 指定文件的路径，请使用全路径表示，并使用\\做路径分割符，否则会执行失败|
| strSection | String | 指定的信息块的块名 |
| strKey     | String | 指定的信息的键名 |
| strValue   | String | 写入的字符串信息|
| anync	     | Bool   | 异步方式写入|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool  | 执行成功返回True，执行失败返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Bool ret = SetTBProfileString2File("D:\\aaa", Symbol, "Close", Text(Close));
        Print("SetTBProfileString2File:" + IIFString(ret, "True", "False"));
    }
```
