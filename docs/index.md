# 首页

> 开源软件开发实验文档 · GitHub Actions 自动部署静态文档

## 个人信息  

| 项目 | 内容 |
| --- | --- |
| 班级 | 计算机科学与技术24计科3班 |
| 姓名 | 谭靖柯 |
| 学号 | 202403050318 |

## 项目简介

本项目使用 **MkDocs** 与 **Material** 主题构建静态文档站点，并通过 **GitHub Actions** 工作流实现自动构建与部署：每次向 `main` 分支推送文档变更后，工作流自动执行 `mkdocs build`，再将生成的静态页面发布到 `gh-pages` 分支，供 GitHub Pages 对外访问。

## 文档导航

- **关于**：介绍实验目的、实验环境与项目背景。
- **指南**：记录 Git 环境配置、SSH 认证、MkDocs 项目创建与部署步骤。
- **API**：汇总工作流配置字段、常用命令与部署地址。

## 站点信息

- 源码分支：`main`
- 部署分支：`gh-pages`
- 部署地址：`https://kxzreal.github.io/github-actions-pytest-demo/`