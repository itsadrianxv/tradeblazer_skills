---
title: "Natural-策略数据源全局变量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=355"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "355"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Natural-策略数据源全局变量

### Natural-策略数据源全局变量
**说明：**

> Natural修饰符修饰变量，表示策略数据源全局变量，每个数据源都有一个变量，在第一次使用的时候初始化，OnInit执行完变量值会被重置。<br>
> 注：基础数据类型不可以通过Natural修饰，Natural修饰只能在公式和用户函数的Vars下定义，其他地方使用无效。

**示例：**

```cpp
Vars
    Natural Integer num(0);

Events
    OnInit()
    {
        Integer i;
        Range[i = 0:DataCount - 1]
        {
            num = num + i + 1;
            Print("OnInit,id:" + Text(i) + ",num:" + Text(num));
        }
    }
    
    OnReady()
    {
        Integer i;
        Range[i = 0:DataCount - 1]
        {
            num = num + i + 1;
            Print("OnReady,id:" + Text(i) + ",num:" + Text(num));
        }
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        if(CurrentBar == 1){
            Integer i;
            Range[i = 0:DataCount - 1]
            {
                num = num + i + 1;
                Print("OnBar,id:" + Text(i) + ",num:" + Text(num));
            }
        }
    }
```
