---
title: "SetSwapPosVolType-设置自动换仓量类型，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1057"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1057"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetSwapPosVolType-设置自动换仓量类型，仅支持在OnInit中使用

### SetSwapPosVolType-设置自动换仓量类型，仅支持在OnInit中使用

```cpp
Bool SetSwapPosVolType(Integer flag)
```

**说明：**

> 设置自动换仓量类型，1 等市值，2 等持仓量，仅支持在OnInit中使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | 换仓量类型 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 设置成功返回True，失败返回False |

**示例：**

```cpp
Events
    OnInit()
    {
        AddDataFlag(Enum_Data_RolloverBackWard()); //设置后复权
        AddDataFlag(Enum_Data_AutoSwapPosition()); //设置自动换仓
        Bool ret = SetSwapPosVolType(1); //设置自动换仓量类型
        Print("SetSwapPosVolType:" + IIFString(ret, "True", "False"));
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        if(CurrentBar == 0)
        {
            Buy(1000,Open);
        }
    }
```
