---
title: "PlayWavSound-播放指定路径的Wav声音文件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1147"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1147"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlayWavSound-播放指定路径的Wav声音文件

### PlayWavSound-播放指定路径的Wav声音文件 

```cpp
Bool PlayWavSound(String strPath)
```

**说明：**

> 播放指定路径的Wav声音文件，该函数只支持播放Wav声音文件。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strPath |String |指定播放Wav声音文件的路径 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool |返回True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = PlayWavSound("D:\\abc.wav");
        Print("PlayWavSound:" + IIFString(ret, "True", "False"));
    }
```
