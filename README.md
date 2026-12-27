# AI Hub 采集器 v1.0.0

**[下载统一安装向导 AI-Hub-Setup.zip](https://github.com/xuan139/ai-hub-agent/releases/download/v1.0.0/AI-Hub-Setup.zip)** · [校验值](https://github.com/xuan139/ai-hub-agent/releases/download/v1.0.0/SHA256SUMS) · [全部安装包](https://github.com/xuan139/ai-hub-agent/releases/tag/v1.0.0)

在要监控的服务器解压。向导会先显示本机系统、处理器架构、匹配的包名与 SHA-256。确认后只下载对应版本，校验通过后再询问是否安装。未知平台会停止。无须安装 Python、Go 或数据库驱动。

| 系统 | 开始安装 | 只看选包结果 | 只下载 |
| --- | --- | --- | --- |
| Windows x64 / ARM64 | 右键 `Install.cmd`，以管理员身份运行 | `Install.cmd -DetectOnly` | `Install.cmd -DownloadOnly` |
| Linux x86_64 / ARM64 | `sudo sh install.sh` | `sh install.sh --detect-only` | `sh install.sh --download-only` |

- Windows 需要 Windows PowerShell 5.1 和允许本地运行脚本的策略。脚本及程序未签名。若组织策略要求签名，请联系管理员。
- Linux 需要 systemd 247 以上、curl、sha256sum 和 tar。Debian、Ubuntu 有 dpkg-deb 时选用 DEB，其他受支持的 Linux 选用 tar.gz。
- 未联网的安装机可把对应的原名安装包放在向导旁边。向导会校验本地文件。运行时仍需通过 HTTPS 连接 `goldsys.io`。

## 首次配对

1. 管理员登录 [AI Hub](https://goldsys.io/ai-hub)，新增服务器，选好服务类型、端口、回报间隔，保存后下载该节点专用的 `node.json`。
2. 用安全方式把文件传到服务器的私有目录。放在向导旁边，或按提示输入文件路径。每台服务器独立配对。请勿在 GitHub、工单、聊天中上传该文件。
3. 启动向导并确认安装。服务启动后到 AI Hub 核对最新回报时间。妥善保管或移除传输用的原始配对文件。若遗失，在 AI Hub 轮换密钥。
4. Linux 可用 `systemctl status ai-hub-agent` 检查服务。Windows 可用 `Get-Service AIHubAgent`。显示运行只代表本地服务已启动，实际连接请以 AI Hub 的心跳为准。

## 范围

采集器使用低权限服务运行，主动向 goldsys.io 上报主机名、CPU、内存、磁盘容量、可读取的 NVIDIA GPU 指标和指定模型服务的状态。默认每 15 秒回报，管理员可在主站调整。只访问本机回环地址的固定状态接口，默认允许端口 8080、8081、8082、11434、1234、8000。仅采集主站和本机同时允许的服务。支持 llama.cpp、Ollama、LM Studio、vLLM 与兼容的向量服务。

可以读取已列出和已加载的模型名称。服务没有提供请求计数或槽位状态时，空闲状态显示未知。默认不扫描磁盘上的模型文件。管理员可在服务命令行使用 `-ports` 指定受信任的逗号分隔端口，或添加 `-inventory` 指向仅包含模型的目录以报告顶层权重文件名。不会上报文件内容。无入站监听、模型下载、任务执行或数据库查询。

## 停用

Linux 使用 `sudo systemctl disable --now ai-hub-agent`。Windows 以管理员身份执行 `Stop-Service AIHubAgent`，再执行 `Set-Service AIHubAgent -StartupType Disabled`。在 AI Hub 移除节点可撤销配对。向导不会覆盖已有服务。
