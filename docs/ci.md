# CI 使用说明

## 目录结构

```text
team-lab/
├── .github/
│   └── workflows/
│       └── ci.yml
├── docs/
│   └── ci.md
└── README.md
```

## 工作流说明

`.github/workflows/ci.yml` 是 GitHub Actions 的入口文件，GitHub 会自动识别并执行。

当前触发条件：

- 向 `main` 或 `master` 分支推送代码时
- 提交 Pull Request 时

当前流程：

1. 检出仓库代码
2. 输出基础检查提示

## 后续扩展

当前 `ci.yml` 是通用骨架。确定项目技术栈后，可以在其中加入：

- 依赖安装
- 代码格式检查
- Lint
- 单元测试
- 构建
- 发布或部署

扩展时建议把复杂命令放到 `scripts/ci/` 中，workflow 只负责编排。
