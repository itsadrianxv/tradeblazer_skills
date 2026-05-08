---
title: "MapErase-映射表指定元素删除"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=431"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "431"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapErase-映射表指定元素删除

### MapErase-映射表指定元素删除

```cpp
void MapErase(MapRef mapValue, Integer key)
void MapErase(MapRef mapValue, String key)
```

**说明：**

> 映射表的指定元素删除。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef         | 要删除指定元素的映射表 |
| key      | Integer、String | 要删除元素的键值 |

**返回值：**无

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
        MapErase(mapValues, 4);//映射表的指定元素删除
        Integer size = GetMapSize(mapValues);
        Print("map size:" + Text(size) + ",value:" + TextMap(mapValues));
    }
```

**输出：**

> map size:3,value:{{0:a},{2:b},{8:d}}
