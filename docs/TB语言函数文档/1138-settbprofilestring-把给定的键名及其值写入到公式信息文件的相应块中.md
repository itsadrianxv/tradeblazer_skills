---
title: "SetTBProfileString-把给定的键名及其值写入到公式信息文件的相应块中"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1138"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1138"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetTBProfileString-把给定的键名及其值写入到公式信息文件的相应块中

### SetTBProfileString-把给定的键名及其值写入到公式信息文件的相应块中 

```cpp
Bool SetTBProfileString(String strSection,String strKey,String strValue,Bool anync = True)
```

**说明：**

> 把给定的键名及其值写入到公式信息文件的相应块中，写入字符串长度不能超过256字节，否则无法正常读出，配合GetTBProfileString使用。 

**参数：**

| 参数名     | 类型   | 说明               |
| ---------- | ------ | ------------------ |
| strSection | String | 指定的信息块的块名 |
| strKey     | String | 指定的信息的键名   |
| strValue   | String | 写入的字符串信息   |
| anync   	 | Bool   | 异步方式写入   |

**返回值：**

| 类型 | 说明                                |
| ---- | ----------------------------------- |
| Bool | 执行成功返回True，执行失败返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        SetTBProfileString("MySection","Close",Text(Close));
        //建议:配合商品代码（函数Symbol）使用。
        SetTBProfileString(Symbol,"Close",Text(Close));
    }
```
