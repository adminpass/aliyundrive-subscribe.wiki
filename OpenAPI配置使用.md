[阿里云盘开放平台](https://www.yuque.com/aliyundrive/zpfszx)
### 参数配置：
1.web页面：
* open_oauth: OpenApi OAuth地址
* open_refresh_token: OpenApi refresh_token

2.app.ini
```ini
[aliyundrive]
aliyundrive-open-refresh-token
aliyundrive-open-oauth
```
_**open-refresh-token必须与refresh-token为同一用户**_

### 使用范围：
当前仅在下载时优先调用（如果open-refresh-token有效）<解决限速问题，每次请求间隙会有默认200ms延迟>

### token获取方法
_本人没有申请开发者，且后期也不会申请_

借助以下开源项目，希望本工具用户能多多支持它们：

| 项目 | OAuth地址 | 使用方法 | 来源 |
| ----- | ----- |----- |----- |
| **[messense/aliyundrive-webdav](https://github.com/messense/aliyundrive-webdav)** | https://aliyundrive-oauth.messense.me/oauth/access_token | [README.md](https://github.com/messense/aliyundrive-webdav#readme) | [refresh_token.py](https://github.com/messense/aliyundrive-webdav/blob/main/backend/refresh_token.py) |
| **[alist-org/alist](https://github.com/alist-org/alist)**| https://api-cf.nn.ci/alist/ali_open/token | [AList文档](https://alist.nn.ci/zh/guide/drivers/aliyundrive_open.html) [issues](https://github.com/alist-org/alist/issues/4569)| [刷新令牌](https://alist.nn.ci/tool/aliyundrive/request.html)|


_**温馨提示，OpenAPI获取refresh-token需要走第三方接口，如果对账户隐私介意，请勿使用**_

