# CLAUDE.md

本文件用于指导 Claude Code（claude.ai/code）在此代码仓库中工作。

## 常用命令

使用 Node.js 20，与部署工作流保持一致。

```bash
npm ci           # 根据 package-lock.json 安装依赖
npm run dev      # 启动 Astro 开发服务器
npm run check    # 检查 Astro 组件、TypeScript 类型和内容模式
npm run build    # 构建静态网站，输出到 dist/
npm run preview  # 在本地预览生产构建
```

当前未配置测试或 lint 脚本；`npm run check` 是现有的静态检查命令。

## 整体架构

这是一个使用 Astro 5 构建的中英双语静态学术个人网站。项目使用 Astro 组件和内联浏览器脚本，不依赖客户端 UI 框架。

### 路由与共享界面

- `src/pages/` 中定义了显式静态路由。根目录下的路由为中文页面，`src/pages/en/` 下的对应路由为英文页面。新增双语页面时，通常需要同时创建这两个路由文件。
- `src/layouts/MainLayout.astro` 提供共享的文档结构、侧边栏、语言切换、主题初始化、页脚以及滚动显现效果。首页还通过其 `banner` 插槽提供首屏横幅。
- `src/lib/site.ts` 集中管理个人资料、导航、横幅文字、界面标签和页脚显示的更新年月。这些内容属于代码配置，而非 Markdown 内容。
- `src/styles/global.css` 包含全站样式以及明暗主题规则。`public/` 中的静态文件会被复制到网站根目录。
- `src/lib/path.ts` 提供 `withBase` 和 `stripBase`，用于处理内部 URL，使网站部署到非根路径的 `BASE_PATH` 下时也能正常工作。

### 内容模型

`src/content.config.ts` 重新导出 `src/content/config.ts` 中的内容集合定义，后者使用 Zod 模式规定必需的 frontmatter 字段。`src/content/` 下包含五个内容集合：

- `pages/`：由 Markdown 驱动的页面内容，主要包括主页和简历，以及工作论文页面的本地化元数据。
- `publications/`：结构化的论文发表信息、链接和可选摘要。
- `workingPapers/`：结构化的工作论文信息、状态、链接和可选摘要。
- `writing/`：研究笔记和随笔，包含日期、概要、类型和链接。
- `research/`：主页的研究亮点卡片，包含概要、引用信息和图片。

语言同时通过 `zh/` 或 `en/` 目录以及必需的 `lang` frontmatter 字段表示。集合页面调用 `getCollection` 后依据 `item.data.lang` 筛选内容；仅靠目录位置不能决定实际显示的语言。论文发表和工作论文条目以列表形式呈现，不生成独立的详情页路由。

中文“学术发表”和“工作论文”页面均先显示中文条目，再显示英文条目；对应的英文页面只显示英文条目。其他集合列表和主页研究卡片只显示当前语言的条目。排序逻辑位于各列表组件中：论文发表按年份降序及解析出的期号排序，其他列表优先使用可选的 `order` 字段，再采用各组件自身的后备排序规则。

论文发表和工作论文的摘要展开功能由对应列表组件中的内联脚本实现。当解析后的集合数据缺少摘要时，`PublicationList.astro` 还会读取原始 Markdown frontmatter 作为后备来源。

## 构建与部署

`astro.config.mjs` 生成静态网站，并从环境变量读取 `SITE_URL` 和 `BASE_PATH`，默认值适用于部署在根路径的 GitHub Pages 网站。页脚日期来自 `SITE_LAST_UPDATED`；未设置时，默认使用 Asia/Shanghai 时区的当前年月。

`.github/workflows/deploy.yml` 在推送到 `main` 分支或手动触发工作流时部署。工作流使用 Node.js 20，执行 `npm ci` 和 `npm run build`，将 `SITE_LAST_UPDATED` 设置为上海时区的年月，并通过 GitHub Pages 发布 `dist/`。`dist/`、`.astro/` 和 `node_modules/` 均为生成或安装的产物，已被 Git 忽略；应修改 `src/` 或 `public/`，不要直接修改构建输出。
