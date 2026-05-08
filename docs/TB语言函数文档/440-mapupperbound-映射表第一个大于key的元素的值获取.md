---
title: "MapUpperBound-映射表第一个大于key的元素的值获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=440"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "440"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MapUpperBound-映射表第一个大于key的元素的值获取

### MapUpperBound-映射表第一个大于key的元素的值获取

```cpp
Bool MapUpperBound(MapRef mapValue, Integer Key, IntegerRef value)
Bool MapUpperBound(MapRef mapValue, String Key, IntegerRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, StringRef value)
Bool MapUpperBound(MapRef mapValue, String Key, StringRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, NumericRef value)
Bool MapUpperBound(MapRef mapValue, String Key, NumericRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, BoolRef value)
Bool MapUpperBound(MapRef mapValue, String Key, BoolRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, TickRef value)
Bool MapUpperBound(MapRef mapValue, String Key, TickRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, BarRef value)
Bool MapUpperBound(MapRef mapValue, String Key, BarRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, PositionRef value)
Bool MapUpperBound(MapRef mapValue, String Key, PositionRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, OrderRef value)
Bool MapUpperBound(MapRef mapValue, String Key, OrderRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, FillRef value)
Bool MapUpperBound(MapRef mapValue, String Key, FillRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, ArrayRef value)
Bool MapUpperBound(MapRef mapValue, String Key, ArrayRef value)
Bool MapUpperBound(MapRef mapValue, Integer Key, ArrayRef<Array<...>> value)
Bool MapUpperBound(MapRef mapValue, String Key, ArrayRef<Array<...>> value)
```

**说明：**

> 获取映射表中第一个大于key的元素的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 映射表 |
| Key      | Integer、String | 键值 |
| value    | IntegerRef、StringRef、NumericRef、BoolRef、TickRef、BarRef、PositionRef、OrderRef、FillRef、ArrayRef、ArrayRef<Array<...>> | 第一个大于或等于key的元素的值 |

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
        //获取映射表中第一个大于key的元素的值
        Bool ret = MapUpperBound(mapValues, 9, val);
        Print("MapUpperBound:" + IIFString(ret, "True", "False") + "," + val);
        ret = MapUpperBound(mapValues, 8, val);
        Print("MapUpperBound:" + IIFString(ret, "True", "False") + "," + val);
        ret = MapUpperBound(mapValues, -1, val);
        Print("MapUpperBound:" + IIFString(ret, "True", "False") + "," + val);
        ret = MapUpperBound(mapValues, 0, val);
        Print("MapUpperBound:" + IIFString(ret, "True", "False") + "," + val);
        ret = MapUpperBound(mapValues, 1, val);
        Print("MapUpperBound:" + IIFString(ret, "True", "False") + "," + val);
    }
```

**输出：**

> MapUpperBound:False,<br>
> MapUpperBound:False,<br>
> MapUpperBound:True,a<br>
> MapUpperBound:True,b<br>
> MapUpperBound:True,b
