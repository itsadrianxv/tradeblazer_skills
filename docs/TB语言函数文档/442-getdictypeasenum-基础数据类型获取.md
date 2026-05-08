---
title: "GetDicTypeAsEnum-基础数据类型获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=442"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "442"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTypeAsEnum-基础数据类型获取

### GetDicTypeAsEnum-基础数据类型获取

```cpp
Integer GetDicTypeAsEnum(String name)
```

**说明：**

> 获取基础数据类型。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据键名 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search= 基础数据类型&type=search" target=_blank> 基础数据类型</a>，如：Enum_DicType_Unknown、Enum_DicType_Bool、Enum_DicType_Integer、Enum_DicType_String、Enum_DicType_Numeric、Enum_DicType_BoolArray、Enum_DicType_IntegerArray、Enum_DicType_StringArray、Enum_DicType_NumericArray、Enum_DicType_Bool2DArray、Enum_DicType_Integer2DArray、Enum_DicType_String2DArray、Enum_DicType_Numeric2DArray |

**示例：**

```cpp
Events
    OnInit()
    {
        String key = "TB_INDUSTRY";
        String symbol = "F101";
        Integer keyType = GetDicTypeAsEnum(key);//获取基础数据类型 
        String keyTypeName = GetDicTypeAsString(key);//获取基础数据类型名称 
        Print("type:" + Text(keyType) + ",typename:" + keyTypeName);
        if(keyType == Enum_DicType_NumericArray)//数值型数组基础数据类型
        {
            Array<Numeric> values;
            //获取基础数据
            Bool ret = GetDicValue(key, symbol, SystemDateTime, values);
            Print("GetDicValue Numeric:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
        }
        else if(keyType == Enum_DicType_StringArray)//字符串数组基础数据类型
        {
            Array<String> values;
            //获取基础数据
            Bool ret = GetDicValue(key, symbol, SystemDateTime, values);
            Print("GetDicValue String:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
        }
    }
```

**输出：**

> GetDicTypeAsEnum:8

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
