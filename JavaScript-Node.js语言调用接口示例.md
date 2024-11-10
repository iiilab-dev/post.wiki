### 使用fetch用iiiLab视频图片解析接口示例

```JavaScript
const EXTRACT_API = 'https://service.iiilab.com/openapi/extract';

const options = {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-client-id': 'YOUR_CLIENT_ID',
    'x-client-secret': 'YOUR_CLIENT_SECRET'
  },
  body: JSON.stringify({
    url: 'https://weibo.com/detail/4830591038789274'
  })
};

try {
  const res = await fetch(EXTRACT_API, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-client-id': 'YOUR_CLIENT_ID',          // 替换为你的iiiLab客户端ID
      'x-client-secret': 'YOUR_CLIENT_SECRET'   // 替换为你的iiiLab客户密钥
    },
    body: JSON.stringify({
      url: 'https://weibo.com/detail/4830591038789274'
    })
  });
  const data = await res.json();
  if (res.ok) {
    console.log(data);
  } else {
    console.error(`${res.status}: ${data.message}`);
  }
} catch (err) {
  console.error(err);
}
```