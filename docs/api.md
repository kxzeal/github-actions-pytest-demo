\# API



\## 个人信息



| 项目 | 内容 |

| --- | --- |

| 班级 | 计算机科学与技术24计科3班 |

| 姓名 | 谭靖柯 |

| 学号 | 202403050318 |



\## 工作流配置字段说明



| 字段 | 作用 |

| --- | --- |

| `branches` | 限定工作流只在 `main` 分支收到推送时触发 |

| `paths` | 限定只有 `docs/\*\*`、`mkdocs.yml` 等文件变化时才运行 |

| `permissions` | 授予 `contents: write`，允许工作流向 `gh-pages` 推送 |

| `mkdocs build` | 将 Markdown 源文件构建为 `site/` 目录下的静态 HTML |

| `gh-pages` | 部署目标分支，GitHub Pages 从该分支提供网站访问 |



\## 常用命令速查



| 命令 | 说明 |

| --- | --- |

| `mkdocs new .` | 初始化 MkDocs 项目 |

| `mkdocs serve` | 启动本地预览服务 |

| `mkdocs build` | 构建静态站点到 `site/` |

| `git push -u origin main` | 首次推送并建立跟踪关系 |

| `ssh -T git@github.com` | 验证 SSH 认证 |



\## 部署信息



\- 仓库地址：`git@github.com:kxzreal/github-actions-pytest-demo.git`

\- 源码分支：`main`

\- 部署分支：`gh-pages`

\- 网站地址：`https://kxzreal.github.io/github-actions-pytest-demo/`

