# Apache Airflow for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。Apache Airflow 是用于编排、调度和监控批处理工作流的平台，提供 Web UI、任务调度、DAG 管理和 REST API。

## 应用信息

- 上游项目：https://airflow.apache.org/
- 官方 Docker Compose 文档：https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/
- Docker 镜像：`apache/airflow:slim-latest`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name apache-airflow --restart unless-stopped -e TZ=Asia/Shanghai apache/airflow:slim-latest
```

Airflow 官方 Compose 使用 Web 入口 8080，并将 DAG、日志、配置、插件和元数据数据库持久化；本仓库当前单容器预检仅用于验证镜像启动，正式发布前仍需按官方多服务 Compose 完成持久化复核。仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
