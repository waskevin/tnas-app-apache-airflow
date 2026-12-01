# Apache Airflow for TerraMaster TOS

## 应用信息

- 上游项目：https://airflow.apache.org/
- 官方 Docker 镜像文档：https://airflow.apache.org/docs/docker-stack/index.html
- Docker 镜像：`apache/airflow:slim-3.4.0`
- 架构：linux/amd64、linux/arm64（官方多平台镜像）

## 运行示例

```bash
docker compose up -d
```

Web 入口为宿主端口 `10010` → 容器端口 `8080`。本包将 `/opt/airflow`、DAG、日志、配置和插件目录持久化到 NAS；请按实际环境设置强随机密钥和管理员密码。

## 双架构支持

应用材料按 linux/amd64 和 linux/arm64（aarch64）维护；请使用与设备架构匹配的包。镜像标签已从 `slim-latest` 固定为 `slim-3.4.0`，重新预检后再发布。

## 合规与维护

镜像版本按固定标签维护；仓库不包含密码、令牌或私钥。本仓库只包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://airflow.apache.org/
- 官方镜像说明：https://airflow.apache.org/docs/docker-stack/index.html
- Docker Hub：https://hub.docker.com/r/apache/airflow/tags/
