# TJT001 的安全笔记

个人安全研究与技术笔记站点，使用 [Quartz](https://quartz.jzhao.xyz/) 构建，托管于 GitHub Pages。

- 线上地址：https://tjt001.github.io/
- 默认分支：`quartz`

## 内容结构

```
content/
├── index.md      # 首页
├── about.md      # 关于
├── chrome/       # Chrome 漏洞利用相关文章
├── other/        # 其他文章
├── assets/       # 文章配图（按文章 slug 分目录）
└── images/       # 站点横幅、头像等
```

## 本地预览

需要 Node.js 24+。

```bash
npm ci
npx quartz build --serve   # http://localhost:8080
```

## 部署

推送到 `quartz` 分支即由 GitHub Actions 自动构建并发布到 GitHub Pages，
工作流见 `.github/workflows/deploy.yml`。
