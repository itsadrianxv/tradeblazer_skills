---
title: "Global-策略全局变量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=356"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "356"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Global-策略全局变量

### Global-策略全局变量
**说明：**

> Global修饰符修饰变量，表示策略全局变量，多个数据源共享一个变量，在第一次使用的时候初始化。<br>
> 注：基础数据类型和序列变量类型不可以通过Global修饰，Global修饰只能在公式的Vars下定义，其他地方使用无效。

**示例：**

```cpp
Vars
    Global Integer num(0);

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
