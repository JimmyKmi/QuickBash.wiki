首先，QuickBash 是基于 JMY 内部项目设计的，且目前是比较基础的版本，会有较为频繁的功能更新。
建议 Fork 到自己的仓库后再进行调用，避免在后续更新版本添加新功能后功能序号发生变动导致安装了错误的套件。当然，如果你只是在短时间内部署少量服务器，可以忽略这一步。

关于系统，建议使用 AlibabaCloudLinux 3 或 Anolis OS RHEL 8 安装，Ubuntu 系统并没有测试过。

执行以下指令启动 QuickBash：
`curl -sSO https://raw.githubusercontent.com/JimmyKmi/QuickBash/master/run.sh && bash run.sh && rm run.sh -f`

安装 Portainer (ce/agent) 时会安装 Docker，安装 Docker 时会自动更新环境与安装必备程序，所以此时只需要选择 **安装程序** 选项即可。

Portainer 是一个在 Docker 运行的 Docker 图形管理器（Portainer Web），如果你需要在你的 Docker 上安装 Portainer Web，在所属服务器中选择 Portainer-ce 安装即可。
如果你需要在一个 Portainer Web 管理多个服务器，则需要在其它服务器安装 Portainer-agent，并在 Portainer Web 中添加 安装了 Portainer-agent 的服务器的信息。

Portainer Web 可以对所在的服务器进行管理，如果你希望这个服务器既作为 Portainer Web，也受其它 Portainer Web 的管理，可以同时安装 portainer-ce 和 portainer-agent。并且在其它 Portainer Web 页面中添加这台服务器的信息。

如果你需要卸载 Portainer Web 或 Portainer Agent，只需要在 Docker 删除它们即可。

安装时会要求提供 AGENT_SECRET，这是由于 Portainer Web 与 Portainer Agent 需要相互识别，避免恶意连接。所以 Portainer Web 与 Portainer Agent 需要设置相同的密码才能够连接。为了避免恶意连接，Portainer Agent 的密码是必须的。