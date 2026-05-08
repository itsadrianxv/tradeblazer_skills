---
title: "MapFind-映射表指定元素查找"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=437"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "437"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapFind-映射表指定元素查找

### MapFind-映射表指定元素查找

```cpp
Bool MapFind(MapRef mapValue, Integer Key, IntegerRef value)
Bool MapFind(MapRef mapValue, String Key, IntegerRef value)
Bool MapFind(MapRef mapValue, Integer Key, StringRef value)
Bool MapFind(MapRef mapValue, String Key, StringRef value)
Bool MapFind(MapRef mapValue, Integer Key, NumericRef value)
Bool MapFind(MapRef mapValue, String Key, NumericRef value)
Bool MapFind(MapRef mapValue, Integer Key, BoolRef value)
Bool MapFind(MapRef mapValue, String Key, BoolRef value)
Bool MapFind(MapRef mapValue, Integer Key, TickRef value)
Bool MapFind(MapRef mapValue, String Key, TickRef value)
Bool MapFind(MapRef mapValue, Integer Key, BarRef value)
Bool MapFind(MapRef mapValue, String Key, BarRef value)
Bool MapFind(MapRef mapValue, Integer Key, PositionRef value)
Bool MapFind(MapRef mapValue, String Key, PositionRef value)
Bool MapFind(MapRef mapValue, Integer Key, OrderRef value)
Bool MapFind(MapRef mapValue, String Key, OrderRef value)
Bool MapFind(MapRef mapValue, Integer Key, FillRef value)
Bool MapFind(MapRef mapValue, String Key, FillRef value)
Bool MapFind(MapRef mapValue, Integer Key, ArrayRef value)
Bool MapFind(MapRef mapValue, String Key, ArrayRef value)
Bool MapFind(MapRef mapValue, Integer Key, ArrayRef<Array<...>> value)
Bool MapFind(MapRef mapValue, String Key, ArrayRef<Array<...>> value)
```

**说明：**

> 映射表的指定元素查找。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 映射表 |
| Key      | Integer、String | 索引位置信息 |
| value    | <div style="width:510pt">IntegerRef、StringRef、NumericRef、BoolRef、TickRef、BarRef、PositionRef、OrderRef、FillRef、ArrayRef、ArrayRef<Array<...>> </div> | 指定索引位置的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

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
        Bool ret = MapFind(mapValues, 3, val);//映射表的指定元素查找
        Print("MapFind:" + IIFString(ret, "True", "False") + ",value:" + val);
        ret = MapFind(mapValues, 4, val);//映射表的指定元素查找
        Print("MapFind:" + IIFString(ret, "True", "False") + ",value:" + val);
    }
```

**输出：**

> MapFind:False,value:<br>
> MapFind:True,value:c
