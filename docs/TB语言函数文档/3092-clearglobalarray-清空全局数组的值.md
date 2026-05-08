---
title: "ClearGlobalArray-清空全局数组的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3092"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3092"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ClearGlobalArray-清空全局数组的值

```
Bool ClearGlobalArray(String key)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.4.4 | 添加 ||
| TBLeader|v1.3.60 | 添加 ||
| TBQuant3|v3.2.37 | 添加 ||

**说明：**

> 清空key关键字全局数组数据

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| key | String | 全局数组索引关键字 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 获取成功返回True，否则返回False |

**示例：**

```
Events
    OnInit()
    {
        Bool ret = AddGlobalArray("b", 10);
        Print("AddGlobalArray:" + IIFString(ret, "True", "False"));
        ret = AddGlobalArray("b", 20);;
        Print("AddGlobalArray:" + IIFString(ret, "True", "False"));
        Array<Numeric> values;
        ret = GetGlobalArray("b",values);
        Print("GetGlobalArray:" + IIFString(ret, "True", "False") + "," + TextArray(values));
        ret = ClearGlobalArray("b");
        Print("ClearGlobalArray:" + IIFString(ret, "True", "False"));
        ArrayClear(values);
        ret = GetGlobalArray("b",values);
        Print("GetGlobalArray:" + IIFString(ret, "True", "False") + "," + TextArray(values));
    }
```

**输出：**

> AddGlobalArray:True
> AddGlobalArray:True
> GetGlobalArray:True,[10,20]
> ClearGlobalArray:True
> GetGlobalArray:False,[]
