> ❗ 本示例调用的是 iiiLab 老版本接口（继续可用、长期保留）。推荐升级到 SnapAny 新版接口 👉 [单个帖子提取](https://platform.snapany.com/zh/docs/extract-post)。

### 使用requests调用[iiiLab视频图片解析接口](iiiLab视频图片解析接口)示例

```python
import requests

EXTRACT_API = "https://service.iiilab.com/openapi/extract"

headers = {
    "x-client-id": "YOUR_CLIENT_ID",           # 替换为你的iiiLab客户端ID
    "x-client-secret": "YOUR_CLIENT_SECRET",   # 替换为你的iiiLab客户密钥
}

data = {"url": "https://weibo.com/detail/4830591038789274"}
try:
    response = requests.post(EXTRACT_API, headers=headers, json=data)
    result = response.json()
    if response.status_code == 200:  # 请求成功
        print(result)
    else:  # 请求失败
        print(f"{response.status_code}: {result['message']}")
except Exception as e:
    print(e)
```

