# GovDoc Frontend

V3 法规审核系统的前端（React + Vite + Tailwind + shadcn/Radix）。

## 与后端的关系

本仓只消费后端 HTTP API（约 40 个 `/api/v1/...` 端点 + `/healthz`），无共享认证、无共享构建脚本。

- 契约类型：`src/types/ui.ts`（手写镜像后端 pydantic，跨仓同步靠人）
- base URL：通过环境变量 `VITE_GOVDOC_API_BASE_URL` 控制（默认空，依赖 vite dev proxy 指向 `localhost:8000`，或生产 nginx 同源反代）

## 本地开发

```bash
npm install
npm run dev          # http://localhost:5173（后端另起在 :8000）
```

### 环境变量

复制 `.env.example` 为 `.env`，默认配置（同源部署）下 `VITE_GOVDOC_API_BASE_URL=`。
跨域部署时填完整 URL，例如 `https://api.example.com`。

## 构建 & 测试

```bash
npm run build        # tsc -b && vite build → dist/
npm run preview      # 预览构建产物
npm test             # vitest run
```

## 仓结构

- `src/api/`：fetch 封装 + 各端点函数（`v3.ts` / `documents.ts` / `compare.ts`）
- `src/components/` `src/pages/` `src/adapters/` `src/context/` `src/lib/` `src/types/`
- `tests/`：vitest 单元测试
- `e2e/`：Playwright 脚本

## 历史说明

本仓通过 `git filter-repo --subdirectory-filter frontend` 从
[Bepr4/GovDoc-Editor](https://github.com/Bepr4/GovDoc-Editor) 抽出，保留全部前端 commit 历史。
部分 commit message 仍带原始后端范围描述（如同时改前后端的 commit），属已知 trade-off。
