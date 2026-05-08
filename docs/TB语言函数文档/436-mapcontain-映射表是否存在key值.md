---
title: "MapContain-映射表是否存在key值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=436"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "436"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapContain-映射表是否存在key值

### MapContain-映射表是否存在key值

```cpp
Bool MapContain(MapRef mapValue, Integer key)
Bool MapContain(MapRef mapValue, String key)
```

**说明：**

> 判断映射表中是否存在key值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 判断是否存在key值的映射表 |
| key    | Integer、String | 判断映射表中是否存在的键值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示映射表中存在key值，False表示映射表中不存在key值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Map<Integer, String> mapValues;
        mapValues[0] = "a";
        mapValues[2] = "b";
        mapValues[4] = "c";
        mapValues[8] = "d";
        Bool ret = MapContain(mapValues, 3);//判断映射表中是否存在key值
        Print("MapContain:" + IIFString(ret, "True", "False"));
        ret = MapContain(mapValues, 4);//判断映射表中是否存在key值
        Print("MapContain:" + IIFString(ret, "True", "False"));
    }
```

**输出：**

> MapContain:False<br>
> MapContain:True
