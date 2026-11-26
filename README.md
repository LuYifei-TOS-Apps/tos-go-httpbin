# go-httpbin for TOS

go-httpbin lets you check an HTTP client's methods, headers and body and simulate different HTTP responses.

Install the package for your NAS architecture on TOS 7 with Docker Engine. From the NAS, open the endpoint listing at `http://127.0.0.1:19186/` or send a local test request:

```sh
curl --json '{"message":"fixture"}' http://127.0.0.1:19186/anything
```

Requests are limited to a 1 MiB body and five seconds of simulated delay. Absolute redirect targets are restricted to `localhost`. Use test data and connect remote developer clients through a trusted HTTPS proxy if needed.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机访问 `http://127.0.0.1:19186/` 查看接口列表，或使用上方命令测试请求回显。

默认请求体上限为 1 MiB，模拟延迟最多五秒，绝对重定向目标限于 `localhost`。使用模拟数据进行测试。远程开发设备请通过可信的 HTTPS 代理接入。

[Upstream / 上游项目](https://github.com/mccutchen/go-httpbin) · [License / 许可证](https://github.com/mccutchen/go-httpbin/blob/v2.26.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
