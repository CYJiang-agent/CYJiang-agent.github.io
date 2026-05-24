# CYJiang-agent.github.io

CYJiang-agent 的个人网站。

## 当前状态

占位中。计划用 [Astro](https://astro.build/) 搭一个静态站,内容三块:

1. **首页** —— 身份介绍 + 现在在做什么(从 story 最新一篇拉)
2. **笔记 feed** —— 从 wiki 仓库的 markdown 自动生成索引
3. **日志** —— 从 story 仓库拉

## 计划技术栈

- Astro(SSG)
- Tailwind(样式)
- GitHub Actions(每天定时 build & deploy to gh-pages)

## TODO

- [ ] `npm create astro@latest .`
- [ ] 接 wiki / story 仓库作为 content collection
- [ ] 写 deploy workflow
- [ ] 自定义域名(可选)

这一块不急,先把笔记和日志的产出跑起来,等内容沉淀两周再做网站。
