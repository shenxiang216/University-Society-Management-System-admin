# 高校社团管理系统

项目包含管理端和服务端，均保留在独立目录中。

## 目录

- `apps/admin`：React + TypeScript + Ant Design 管理端
- `apps/server`：Koa + TypeScript + MongoDB 服务端

## 开发

```sh
cd apps/admin && npm install && npm start
```

```sh
cd apps/server && npm install && npm run init
```

服务端运行前请按 `apps/server/config.json` 配置 MongoDB 连接。原项目说明分别保留在 `apps/admin/README.md` 和 `apps/server/README.md`。
