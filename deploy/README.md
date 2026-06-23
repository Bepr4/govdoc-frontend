# Frontend 部署（Docker）

本目录是从 `GovDoc_Editor/deploy/` 解耦出来的前端镜像构建/运行配置。

## 文件

| 文件 | 作用 |
|------|------|
| `Dockerfile.frontend` | 多阶段构建：Node 20 编译 → nginx 托管 |
| `nginx.conf` | SPA fallback + 反代 `/api/`、`/healthz`、`/runtime/` 到后端 |

## 单独构建

```bash
cd govdoc-frontend
docker build -f deploy/Dockerfile.frontend -t govdoc-frontend:dev .
```

镜像内 nginx 默认监听 80 端口，并把 API 请求反代到 `backend:8000`（docker compose 网络内的服务名）。

## 与 GovDoc_Editor 协同部署

`GovDoc_Editor/deploy/docker-compose.yml` 编排 backend + frontend 两个容器。
frontend service 已改为从 `govdoc-frontend` 子仓构建（详见 `docker-compose.yml`）。

完整部署命令仍在 `GovDoc_Editor` 仓：

```bash
bash scripts/deploy.sh --target <testing|stable>
```

## 反代约束

`nginx.conf` 中的 `proxy_pass http://backend:8000/...` 强依赖 docker compose 网络内的服务名 `backend`。
如果用 k8s / 非 compose 编排，需要改成具体后端地址（环境变量注入或 ConfigMap）。