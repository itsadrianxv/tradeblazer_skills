---
title: "CheckFormulaPermission-判断当前策略指定的版本是否有使用权限"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3126"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3126"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CheckFormulaPermission-判断当前策略指定的版本是否有使用权限

### 44.16 CheckFormulaPermission-判断当前策略指定的版本是否有使用权限

```cpp
Bool CheckFormulaPermission(String formulaNo)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBLeader|v1.3.63.10 | 添加 ||
| TBQuant3|v3.2.40 | 添加 ||

**说明：**

> 判断当前策略的指定版本是否已经失效，即是否有使用权限，参数为策略的版本信息，如："v1.0.0.0"

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| formulaNo  | String |策略版本号|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool |True:对指定版本策略拥有使用权限 False:对指定版本策略没有使用权限|

**示例：**

```cpp
Events
    OnInit()
    {
        if(CheckFormulaPermission("v1.0.0.0")) //参数可以替换为其他字符串 如 "MATEST@user"
        {
           print("CheckFormulaPermission True")
        }
        Else
        {
             print("CheckFormulaPermission False")
        }
    }
```
