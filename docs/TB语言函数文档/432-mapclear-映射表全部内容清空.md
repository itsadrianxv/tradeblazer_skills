---
title: "MapClear-映射表全部内容清空"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=432"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "432"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapClear-映射表全部内容清空

### MapClear-映射表全部内容清空

```cpp
void MapClear(MapRef mapValue)
```

**说明：**

> 删除映射表的全部内容。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 要删除全部内容的映射表 |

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
        MapClear(mapValues);//删除映射表的全部内容
        Integer size = GetMapSize(mapValues);
        Print("map size:" + Text(size) + ",value:" + TextMap(mapValues));
    }
```

**输出：**

> map size:0,value:{}
