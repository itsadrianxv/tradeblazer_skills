---
title: "GetMapValue-映射表中指定索引位置的值获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=435"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "435"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMapValue-映射表中指定索引位置的值获取

### GetMapValue-映射表中指定索引位置的值获取

```cpp
Bool GetMapValue(MapRef mapValue, Integer pos, IntegerRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, StringRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, NumericRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, BoolRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, TickRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, BarRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, PositionRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, OrderRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, FillRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, CodePropertyRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, AccountRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, AccountStatusRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, OrderRequestRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, SignalRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, ArrayRef value)
Bool GetMapValue(MapRef mapValue, Integer pos, ArrayRef<Array<...>> value)
```

**说明：**

> 获取映射表中指定索引位置的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 映射表 |
| pos      | Integer | 索引位置信息 |
| value    | <div style="width:510pt">IntegerRef、StringRef、NumericRef、BoolRef、TickRef、BarRef、PositionRef、OrderRef、FillRef、CodePropertyRef、AccountRef、AccountStatusRef、OrderRequestRef、SignalRef、ArrayRef、ArrayRef<Array<...>> </div> | 指定索引位置的值 |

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
        Integer i;
        For i = 0 To GetMapSize(mapValues) - 1
        {
            String val;
            //获取映射表中指定索引位置的值
            Bool ret = GetMapValue(mapValues, i, val);
            Print("GetMapValue:" + IIFString(ret, "True", "False") + ",value:" + val);
        }
    }
```

**输出：**

> GetMapValue:True,value:a<br>
> GetMapValue:True,value:b<br>
> GetMapValue:True,value:c<br>
> GetMapValue:True,value:d
