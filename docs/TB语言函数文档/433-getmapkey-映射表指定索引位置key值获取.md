---
title: "GetMapKey-映射表指定索引位置key值获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=433"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "433"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMapKey-映射表指定索引位置key值获取

### GetMapKey-映射表指定索引位置key值获取

```cpp
Bool GetMapKey(MapRef mapValue, Integer pos, StringRef key)
Bool GetMapKey(MapRef mapValue, Integer pos, IntegerRef key)
```

**说明：**

> 获取映射表中指定索引位置的关键字的值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| mapValue | MapRef  | 映射表 |
| pos      | Integer | 索引位置信息 |
| key      | StringRef、IntegerRef | 指定索引位置的关键字 |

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
            Integer key;
            //获取映射表中指定索引位置的关键字的值
            Bool ret = GetMapKey(mapValues, i, key);
            Print("GetMapKey:" + IIFString(ret, "True", "False") + ",key:" + Text(key) + ",value:" + mapValues[key]);
        }
    }
```

**输出：**

> GetMapKey:True,key:0,value:a<br>
> GetMapKey:True,key:2,value:b<br>
> GetMapKey:True,key:4,value:c<br>
> GetMapKey:True,key:8,value:d
