# 青柠小站（产物仓库说明）


**[访问 qingning.co](https://qingning.co)**

记录经过实机验证的 Linux 运维、Docker 容器部署、网络基建与开源项目实测手记。

## 关于这个仓库

本仓库只保存 **Astro 静态站点的发布产物**，不包含博客的文章源文件、组件或构建依赖。页面由私有源码仓库 `qingning-blog` 的 Astro 7 管线构建；Markdown / YAML 内容沿用 Hexo 兼容的元数据契约，生产托管不运行 Hexo、Node.js 或数据库。

自动更新链路：`qingning-blog/main` 推送 → `npm ci` → `npm run check` → 同步 `public/` → 自动提交至本仓库 `main` → GitHub Pages 发布。构建或检查失败时保留上一版站点；生成文件无变化时跳过提交。维护入口是源码仓库，发布流程保留本仓库的域名文件和 Pages 工作流。

| 路径 | 用途 |
|---|---|
| `index.html`、`posts/<slug>/` | 首页与无日期永久链接文章阅读页 |
| `articles/`、`projects/`、`graph/`、`learning/` | 全部文章目录、开源项目库、交互式知识图谱与 14 讲构建路线 |
| `categories/`、`tags/`、`archives/` | 6 大专栏分类、16 个受控技术标签与编年归档 |
| `_astro/`、`css/`、`js/`、`images/`、`fonts/` | 编译后样式表、交互脚本、WebP 封面/内联 SVG 架构图与字体 |
| `subscribe/`、`atom.xml`、`credits/` | RSS 订阅页、Atom 订阅源与图文素材许可证台账 |
| `search.json`、`sitemap.xml`、`robots.txt` | 全站搜索索引与搜索引擎站点地图 |
| `404.html` | 未找到页面与旧链接自动恢复入口 |
| `.github/workflows/static.yml` | GitHub Pages 静态发布工作流 |

文章采用不带日期的固定永久链接（`/posts/<slug>/`）；页面上的发布与修订日期保持独立展示。请勿手工搬动生成页面，或覆盖发布工作流。

引用、截图和其他素材遵守各自的许可证或授权。内容是否适用需结合具体版本与环境判断。
