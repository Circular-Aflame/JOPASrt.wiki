# /cut
前端把音频文件传过来，后端返回切分结果
## POST
### 请求体
```
{
  "username": "srt",
  "token": "jdkasjldkasjld",
  "wav": FormData, // 音频文件
}
```
### 成功响应
```
{
  "code": 0,
  "info": "Success in cut wav",
  "data": {
    "chars": ["ひ", "しょ"],
    "times": [10, 30], // 表示时间点，对应（0 - 10），（10 - 30） 
    "tones": [1, 0], // 1: high, 0: low or 连续的曲线？ 
  }
}
```


