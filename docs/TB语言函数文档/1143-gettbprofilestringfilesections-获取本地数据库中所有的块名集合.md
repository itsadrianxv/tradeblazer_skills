---
title: "GetTBProfileStringFileSections-获取本地数据库中所有的块名集合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1143"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1143"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetTBProfileStringFileSections-获取本地数据库中所有的块名集合

### GetTBProfileStringFileSections-获取本地数据库中所有的块名集合

```cpp
Bool GetTBProfileStringFileSections(String strPath, ArrayRef<String> sections)
```

**说明：**

> 获取本地数据库中所有的块名集合。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strPath    | String | 文件路径 |
| sections | ArrayRef&lt;string&gt; | 块名集合 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，获取失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> sections;
        Bool ret = GetTBProfileStringFileSections("D:\\traderApi.ini", sections);
        Print("GetTBProfileStringFileSections:" + IIFString(ret, "True", "False") + "," + TextArray(sections));
    }
```
