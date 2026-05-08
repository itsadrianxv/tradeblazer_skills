---
title: "GetMapKeys-映射表所有key值获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=434"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "434"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMapKeys-映射表所有key值获取

### GetMapKeys-映射表所有key值获取

```cpp
Integer GetMapKeys(MapRef mapValue, ArrayRef<Integer> keys)
Integer GetMapKeys(MapRef mapValue, ArrayRef<String> keys)
```

**说明：**

> 获取容器映射表的所有key值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef | 获取所有key值的映射表 |
| keys     | ArrayRef&lt;Integer&gt;、ArrayRef&lt;String &gt; | 获取映射表的所有key值数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 获取的key值数组的大小 |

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
        Array<Integer> keys;
        //获取容器映射表的所有key值
        Integer size = GetMapKeys(mapValues, keys);
        Print("GetMapKeys size:" + Text(size) + ",value:" + TextArray(keys));
        Integer i;
        For i = 0 To size - 1
        {
            Print("key:" + Text(keys[i]) + ",value:" + mapValues[keys[i]]);
        }
    }
```

**输出：**

> GetMapKeys size:4,value:[0,2,4,8]<br>
> key:0,value:a<br>
> key:2,value:b<br>
> key:4,value:c<br>
> key:8,value:d
