# officelab

build [OfficeLab](https://github.com/dream-num/officelab)（Univer Workspace）image

## 自动构建

- 上游源码：<https://github.com/dream-num/officelab>
- 镜像：`ghcr.io/voidx0/officelab:latest`（同时推送 `:YYYY-MM-DD`）
- MCP 网关镜像：`ghcr.io/voidx0/officelab-mcp:latest`（由 `.github/workflows/build-mcp-image.yml` 从上游 `apps/mcp/Dockerfile` 构建）
- 工作流：`.github/workflows/build-image.yml`、`.github/workflows/build-mcp-image.yml`
- 每天 UTC 00:00（北京时间 08:00）检查上游 `main` 分支；有新的提交时构建并推送
- 推送到本仓库 `main` 也会触发构建（用于首次构建或调整工作流后重建）
- 也可以在 GitHub Actions 页面手动触发
- 使用上游自带的 `apps/workspace/Dockerfile`，不添加额外补丁
- 可选：在仓库 Secrets 中添加 `VITE_UNIVER_LICENSE`（Univer 浏览器端 License 内容）；不设置时由服务端运行时许可提供

## 使用

首次拉取前确认 GHCR 包可见性，或先在 NAS 上登录：

```bash
docker login ghcr.io
```

然后把 compose 里的 `build` 段换成镜像：

```yaml
services:
  univer-workspace:
    image: ghcr.io/voidx0/officelab:latest
    container_name: univer-workspace
    restart: unless-stopped
    ports:
      - "3020:3020"
    environment:
      HOST: 0.0.0.0
      PORT: 3020
      SECURE_COOKIES: "true"
      DATABASE_PROVIDER: sqlite
      DATABASE_FILE: .data/univer-workspace.sqlite
      COLLABORATION_DATABASE_FILE: .data/univer-collaboration.sqlite
      BLOB_STORE: local
      BLOB_DIRECTORY: .data/univer-workspace-blobs
    volumes:
      - univer-workspace-data:/app/univer-workspace/.data
    mem_limit: 2g

volumes:
  univer-workspace-data:
```

> 首次推送后，如果 GHCR 上的 `officelab` 包是私有的，请在仓库的 Packages 设置里将其改为 Public，否则 NAS 上需要先 `docker login ghcr.io`。

> 许可凭据保存在容器数据卷 `.data/univer-license-install.json` 中，升级镜像时不要删除数据卷。