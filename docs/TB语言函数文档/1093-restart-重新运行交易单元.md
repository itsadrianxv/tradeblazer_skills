---
title: "ReStart-重新运行交易单元"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1093"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1093"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ReStart-重新运行交易单元

### ReStart-重新运行交易单元

```cpp
void ReStart(bool resetGlobal = true)
```

**说明：**

> 重新运行交易单元，执行全局变量初始化和OnInit。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| resetGlobal | bool | 是否重置全局变量，默认重置全局变量 |

**返回值：** 无

**示例：**

```cpp
Vars
    Global Integer count(0);
    Dic<Integer> dicValue("restart", True);

Events
    OnInit()
    {
        count = count + 1;
        FileAppend(FormulaName + ".txt", "OnInit,count:" + Text(count));
    }

    OnReady()
    {
        count = count + 1;
        FileAppend(FormulaName + ".txt", "OnReady,count:" + Text(count) + ",dic value:" + Text(dicValue[0]));
        if(InvalidInteger == dicValue[0])
        {
            ReStart();
            FileAppend(FormulaName + ".txt", "ReStart");
            dicValue[0] = 10;
        }
        Else
        {
            Bool ret = DeleteDicValue("restart");
            FileAppend(FormulaName + ".txt", "DeleteDicValue:" + IIFString(ret, "True", "False"));
        }
    }
```
