---
title: "MapUpperBound-映射表第一个大于key的元素的索引获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=441"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "441"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapUpperBound-映射表第一个大于key的元素的索引获取

### MapUpperBound-映射表第一个大于key的元素的索引获取

```cpp
Integer MapUpperBound(MapRef mapValue, Integer key)
Integer MapUpperBound(MapRef mapValue, String key)
```

**说明：**

> 获取映射表中第一个大于key的元素的索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 映射表 |
| key      | Integer、String | 键值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 第一个大于Key的元素的索引，获取失败返回无效值 |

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
        String val;
        //获取映射表中第一个大于key的元素的索引
        Integer pos = MapUpperBound(mapValues, 9);
        Print("MapUpperBound,pos:" + Text(pos));
        Bool ret = GetMapValue(mapValues, pos, val);
        Print("GetMapValue:" + IIFString(ret, "True", "False") + "," + val);
        pos = MapUpperBound(mapValues, 8);
        Print("MapUpperBound,pos:" + Text(pos));
        ret = GetMapValue(mapValues, pos, val);
        Print("GetMapValue:" + IIFString(ret, "True", "False") + "," + val);
        pos = MapUpperBound(mapValues, -1);
        Print("MapUpperBound,pos:" + Text(pos));
        ret = GetMapValue(mapValues, pos, val);
        Print("GetMapValue:" + IIFString(ret, "True", "False") + "," + val);
        pos = MapUpperBound(mapValues, 0);
        Print("MapUpperBound,pos:" + Text(pos));
        ret = GetMapValue(mapValues, pos, val);
        Print("GetMapValue:" + IIFString(ret, "True", "False") + "," + val);
        pos = MapUpperBound(mapValues, 1);
        Print("MapUpperBound,pos:" + Text(pos));
        ret = GetMapValue(mapValues, pos, val);
        Print("GetMapValue:" + IIFString(ret, "True", "False") + "," + val);
    }
```

**输出：**

> MapUpperBound,pos:N/A<br>
> GetMapValue:False,<br>
> MapUpperBound,pos:N/A<br>
> GetMapValue:False,<br>
> MapUpperBound,pos:0<br>
> GetMapValue:True,a<br>
> MapUpperBound,pos:1<br>
> GetMapValue:True,b<br>
> MapUpperBound,pos:1<br>
> GetMapValue:True,b
