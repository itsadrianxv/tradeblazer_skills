---
title: "DicData-基础数据结构体"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1210"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1210"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DicData-基础数据结构体

### DicData-基础数据结构体

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.6.0 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

- 成员属性
  
| 属性               | 类型    | 说明                                        |
| ------------------ | ------- | ------------------------------------------ |
| **dataDateTime**      | TimeStamp | 数据 <a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>  |
| **pubDateTime**      | TimeStamp | 发布 <a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>  |   

  
- 成员函数
  
```cpp
    Bool getValue(IntegerRef value);
    Bool getValue(IBoolRef value);
    Bool getValue(StringRef value);
    Bool getValue(NumericRef value);
    Bool getValue(ArrayRef<Integer> value);
    Bool getValue(ArrayRef<Bool> value);
    Bool getValue(ArrayRef<String> value);
    Bool getValue(ArrayRef<Numeric> value);
    Bool getValue(ArrayRef<Array<Integer>> value);
    Bool getValue(ArrayRef<Array<Bool>> value);
    Bool getValue(ArrayRef<Array<String>> value);
    Bool getValue(ArrayRef<Array<Numeric>> value)
```
**说明：**

> 获取基础数据值

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value     | 基础数据存储类型引用 | 出参，存放基础数据值，类型与基础数据不同时为默认值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 为True表示获取成功，为False表示获取失败 |

```cpp
    Bool setValue(Integer value);
    Bool setValue(Bool value);
    Bool setValue(String value);
    Bool setValue(Numeric value);
    Bool setValue(Array<Integer> value);
    Bool setValue(Array<Bool> value);
    Bool setValue(Array<String> value);
    Bool setValue(Array<Numeric> value);
    Bool setValue(Array<Array<Integer>> value);
    Bool setValue(Array<Array<Bool>> value);
    Bool setValue(Array<Array<String>> value);
    Bool setValue(Array<Array<Numeric>> value);
```

 **说明：**

> 设置基础数据值

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value     | 基础数据存储类型 | 存放基础数据值，设置数据类型要与基础数据存储类型相同 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 为True表示设置成功，为False表示设置失败 |
