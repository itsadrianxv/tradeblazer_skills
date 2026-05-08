---
title: "ReRun-重新运行公式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1092"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1092"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ReRun-重新运行公式

### ReRun-重新运行公式

```cpp
void ReRun()
```

**说明：**

> 重新运行公式，不执行OnInit，不进行全局变量初始化，即不执行数据重新加载和初始化操作。

**参数：** 无

**返回值：** 无

**示例：**

```cpp
Vars
    Global Integer count(0);
    GloBal Bool flag(False);

Events
    OnInit()
    {
        count = count + 1;
        Print("OnInit,count:" + Text(count));
    }

    OnReady()
    {
        count = count + 1;
        Print("OnReady,count:" + Text(count));
        if(!flag)
        {
            ReRun();
            Print("ReRun");
            flag = True;
        }
    }
```
