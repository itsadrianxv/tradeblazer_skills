---
title: "GetOptSymbolsByCode-根据标的合约获取对应的期权集合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3094"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3094"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetOptSymbolsByCode-根据标的合约获取对应的期权集合

```
Integer GetOptSymbolsByCode(String code, ArrayRef<String> symbols)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.4.4 | 添加 ||
| TBLeader|v1.3.62 | 添加 ||
| TBQuant3|v3.2.39 | 添加 ||

**说明：**

> 根据标的合约获取对应的期权集合

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| code | String | 期权关联标的|
| symbols | ArrayRef<String> | [出参]保存标的合约对应的期权集合|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 对应的期权集合大小 |

**示例：**

```
Events
    OnInit()
    {
        Array<String> symbols;
        Integer size = GetOptSymbolsByCode("m2609.DCE",symbols);
        print("size = "+Text(size) + ",symbols = " + TextArray(symbols));
    }
```
