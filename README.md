# HAU Campus Wi-Fi

河南农业大学校园网 macOS 命令行自动登录工具。连接指定 Wi-Fi（默认 `hgjsj`）后，使用 Apple 和 Microsoft 的 HTTPS 探测页判断能否直连外网。两个探测都失败时，通过学校的 HTTPS 认证接口登录。

## 使用

在已安装系统 Python 3（`/usr/bin/python3`）的 Mac 上打开终端，连接校园 Wi-Fi 后执行：

```sh
git clone https://github.com/edwinaze/hau-campus-wifi.git
cd hau-campus-wifi
./campus-wifi login
./campus-wifi start
```

首次登录按提示输入校园网账号和密码。网关确认认证成功后，程序会把凭据保存到当前用户的 macOS 登录钥匙串。若校园 Wi-Fi 使用其他名称，请在 login 和 start 命令末尾分别添加 `--ssid '你的 Wi-Fi 名称'`。

```sh
./campus-wifi status
./campus-wifi stop
```

start 会安装用户级 launchd 服务，关闭终端后仍可运行，下次登录 macOS 时自动启动。stop 会停止服务并取消自启动。更新源码后再次运行 start 即可加载新版。

## 检测与代理

每轮联网检查结束后等待 5 秒。实际恢复时间还包括探测超时、认证请求和网关放行时间。认证失败后从 15 秒起逐步延长重试间隔，最长 5 分钟。

网络请求绑定 Wi-Fi 接口，绕过常规代理。域名优先通过该接口的 DHCP DNS 解析，以减少代理虚拟地址的影响。认证请求保留学校域名和 TLS 证书校验。
