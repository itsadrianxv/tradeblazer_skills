---
title: "getBarSignals-获取当前策略应用商品Bar上的信号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=936"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "936"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# getBarSignals-获取当前策略应用商品Bar上的信号

### getBarSignals-获取当前策略应用商品Bar上的信号  

```cpp
void getBarSignals(ArrayRef<Signal> sig, Integer lBack = 0)
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 获取Bar上的信号，支持回溯。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| sig | ArrayRef\<Signal> | 信号结构体的数组引用，用于存放查询结果 |
| lBack | Integer | 指定回溯值，默认为当前Bar |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Signal> sigs;
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            getBarSignals(sigs);
            Print(Symbol + ",sigs:" + TextArray(sigs));
        }
    }
```
