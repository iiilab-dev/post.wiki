> ❗ 本示例调用的是 iiiLab 老版本接口（继续可用、长期保留）。推荐升级到 SnapAny 新版接口 👉 [单个帖子提取](https://platform.snapany.com/zh/docs/extract-post)。

### 使用`java.net.http`调用[iiiLab视频图片解析接口](iiiLab视频图片解析接口)示例

> 💡 Java版本示例由AI生成，未做测试，仅供参考

```Java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;
import org.json.JSONObject;

public class ApiExample {
    private static final String EXTRACT_API = "https://service.iiilab.com/openapi/extract";
    
    public static void main(String[] args) {
        try {
            // 准备请求数据
            JSONObject requestBody = new JSONObject();
            requestBody.put("url", "https://weibo.com/detail/4830591038789274");
            
            // 创建HTTP请求
            HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(EXTRACT_API))
                .header("Content-Type", "application/json")
                .header("x-client-id", "YOUR_CLIENT_ID")       // 替换为你的iiiLab客户端ID
                .header("x-client-secret", "YOUR_CLIENT_SECRET")  // 替换为你的iiiLab客户密钥
                .POST(HttpRequest.BodyPublishers.ofString(requestBody.toString()))
                .build();
            
            // 发送请求
            HttpClient client = HttpClient.newHttpClient();
            HttpResponse<String> response = client.send(request, 
                HttpResponse.BodyHandlers.ofString());
            
            // 处理响应
            if (response.statusCode() == 200) {
                // 请求成功
                JSONObject result = new JSONObject(response.body());
                System.out.println(result.toString(2));
            } else {
                // 请求失败
                JSONObject error = new JSONObject(response.body());
                System.out.printf("%d: %s%n", response.statusCode(), 
                    error.getString("message"));
            }
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```