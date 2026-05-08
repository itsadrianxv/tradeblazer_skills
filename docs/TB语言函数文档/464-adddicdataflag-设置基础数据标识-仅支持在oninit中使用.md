---
title: "AddDicDataFlag-设置基础数据标识，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=464"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "464"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AddDicDataFlag-设置基础数据标识，仅支持在OnInit中使用

### AddDicDataFlag-设置基础数据标识，仅支持在OnInit中使用

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

```cpp
void AddDicDataFlag(Integer flag,String name,String symbol = "")
```

**说明：**

> 设置基础数据标识。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag | Integer | <a href="/helper?product_id=999&search=基础数据来源标识&type=search" target=_blank>基础数据来源标识</a> |
| name    | String | 基础数据键名 |
| symbol    | String | 基础数据关联名 |

**返回值：**

无

**示例：**

```cpp
Vars
    Dic<Array<Array<String>>> arrDic("TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN", False, "000010.SZSE");
Events
    OnInit()
    {
        AddDicDataFlag(Enum_DicData_OnlyLocal,"TB_COMPANYINFO_SHAREHOLDERSCIRCULATETOPTEN","000010.SZSE");
    }
    
    OnReady()
    {
        //基础数据准备完成
        Array<Array<String>> values;
        //获取基础数据，只会获取本地数据
        Bool ret = GetDicValue(arrDic, SystemDateTime, values);
        Print("GetDicValue:" + IIFString(ret, "True", "False") + ",values:" + TextArray(values));
    }
```
