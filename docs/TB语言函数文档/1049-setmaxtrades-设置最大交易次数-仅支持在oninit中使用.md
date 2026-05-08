---
title: "SetMaxTrades-设置最大交易次数，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1049"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1049"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetMaxTrades-设置最大交易次数，仅支持在OnInit中使用

### SetMaxTrades-设置最大交易次数，仅支持在OnInit中使用

```cpp
void SetMaxTrades(Integer maxTrades)
```

**说明：**

> 设置最大交易次数，仅支持在OnInit中使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| maxTrades | Integer | 最大交易次数 |

**返回值：** 无

**示例：**

```cpp
Vars
    Global Bool flag(False);
  
Events
    OnInit()
    {
        //设置最大交易次数
        SetMaxTrades(15);
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        Buy(2, Open);
        if(CurrentContracts >= 30 && !flag)
        {
            Sell(30, Open);
            flag = True;
        }
    }
```
