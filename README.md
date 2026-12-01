# Deleterr for TerraMaster TOS

Deleterr  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Deleterr 是面向 Plex 媒体库的自托管清理调度器，依据观看历史、媒体年龄、流媒体可用性等规则识别并删除媒体文件；默认支持 dry-run，适合在 NAS 上按计划执行。

- 上游项目：https://github.com/rfsbraz/deleterr
- Docker 镜像：rfsbraz/deleterr:69a4fc1
- 项目仓库：https://github.com/waskevin/tnas-app-deleterr

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 69a4fc1，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name deleterr --restart unless-stopped -e TZ=Asia/Shanghai -v deleterr_config:/config rfsbraz/deleterr:69a4fc1
```

Deleterr 没有 Web UI 或监听端口，使用 `/config/settings.yaml` 保存配置并由内置调度器执行任务，因此 TOS 应用不声明 HTTP 端口。数据卷 `deleterr_config:/config` 用于升级和备份时保留设置。

## 配置与数据

- 配置文件为 `/config/settings.yaml`，模板和规则以官方文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Deleterr 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/rfsbraz/deleterr
- 镜像：https://hub.docker.com/r/rfsbraz/deleterr

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
