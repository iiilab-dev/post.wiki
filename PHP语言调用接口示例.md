> ❗ 本示例调用的是 iiiLab 老版本接口（继续可用、长期保留）。推荐升级到 SnapAny 新版接口 👉 [单个帖子提取](https://platform.snapany.com/zh/docs/extract-post)。

### 使用CURL调用[iiiLab视频图片解析接口](iiiLab视频图片解析接口)示例

```PHP
<?php

$EXTRACT_API = 'https://service.iiilab.com/openapi/extract';

$headers = [
  'Content-Type: application/json',
  'x-client-id: YOUR_CLIENT_ID',          // 替换为你的iiiLab客户ID
  'x-client-secret: YOUR_CLIENT_SECRET'   // 替换为你的iiiLab客户密钥
];

$data = [
  'url' => 'https://weibo.com/detail/4830591038789274'
];

try {
  // 初始化CURL
  $ch = curl_init($EXTRACT_API);

  // 设置CURL选项
  curl_setopt($ch, CURLOPT_POST, true);
  curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));
  curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
  curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

  // 发送请求
  $response = curl_exec($ch);
  $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

  // 关闭CURL
  curl_close($ch);

  // 解析响应
  $result = json_decode($response, true);

  if ($httpCode === 200) {
    // 请求成功
    print_r($result);
  } else {
    // 请求失败
    echo $httpCode . ': ' . $result['message'];
  }
} catch (Exception $e) {
  echo 'Error: ' . $e->getMessage();
}
```