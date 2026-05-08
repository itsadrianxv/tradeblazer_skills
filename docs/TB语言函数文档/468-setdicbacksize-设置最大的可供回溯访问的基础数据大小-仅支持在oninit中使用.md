---
title: "SetDicBackSize-设置最大的可供回溯访问的基础数据大小，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=468"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "468"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetDicBackSize-设置最大的可供回溯访问的基础数据大小，仅支持在OnInit中使用

### SetDicBackSize-设置最大的可供回溯访问的基础数据大小，仅支持在OnInit中使用

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

```cpp
void SetDicBackSize(Integer size,String name,String symbol = "")
```

**说明：**

> 设置最大的可供回溯访问的基础数据size,设置0或负数表示不限制。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| size | Integer | 基础数据可供回溯访问大小 |
| name    | String | 基础数据键名 |
| symbol    | String | 基础数据关联名 |

**返回值：** 无

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> arrDic("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", False, "000010.SZSE");
Events
    OnInit()
    {
        SetDicBackSize(2,"TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN","000010.SZSE");
    }
    
    OnReady()
    {
        Print("arrDic[1]:" + TextArray(arrDic[1]));
        Print("arrDic[10]:" + TextArray(arrDic[10]));
    }
```
