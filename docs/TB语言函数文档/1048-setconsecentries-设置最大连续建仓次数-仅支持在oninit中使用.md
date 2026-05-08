---
title: "SetConsecEntries-设置最大连续建仓次数，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1048"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1048"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetConsecEntries-设置最大连续建仓次数，仅支持在OnInit中使用

### SetConsecEntries-设置最大连续建仓次数，仅支持在OnInit中使用

```cpp
void SetConsecEntries(Integer consecEntries)
```

**说明：**

> 设置最大连续建仓次数，仅支持在OnInit中使用。<br>
> SetConsecEntries(1) 表示当前同方向只能开1次，意味着开仓以后不会加仓。<br>
> SetConsecEntries(2)表示当前同方向能开2次，意味着开仓以后还能加仓1次。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| consecEntries | Integer | 最大连续建仓次数 |

**返回值：** 无

**示例：**

```cpp
Vars
    Global Bool flag(False);
  
Events
    OnInit()
    {
        //设置最大连续建仓次数
        SetConsecEntries(15);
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
