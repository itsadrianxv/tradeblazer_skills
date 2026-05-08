---
title: "HistoryDataExist-当前数据源是否有效"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=790"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "790"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HistoryDataExist-当前数据源是否有效

### HistoryDataExist-当前数据源是否有效 

```cpp
Bool HistoryDataExist()
```

**说明：**

> 当前数据源是否有效。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 如果数据源有效，返回True，否则返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        Range[0:DataCount-1]
        {
            //有效的数据源
            Bool ret = HistoryDataExist();
            Print("HistoryDataExist:" + IIFString(ret, "True", "False"));
        }
        //无效的数据源
        Bool ret = Data[DataCount].HistoryDataExist();
        Print("HistoryDataExist:" + IIFString(ret, "True", "False"));
    }
```
