---
title: "GetMapSize-映射表大小获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=430"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "430"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMapSize-映射表大小获取

### GetMapSize-映射表大小获取

```cpp
Integer GetMapSize(MapRef mapValue)
```

**说明：**

> 获取容器映射表的大小。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 要获取大小的映射表 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 映射表的大小 |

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
        Integer size = GetMapSize(mapValues);//获取容器映射表的大小
        Print("map size:" + Text(size) + ",value:" + TextMap(mapValues));
    }
```

**输出：**

> map size:4,value:{{0:a},{2:b},{4:c},{8:d}}
