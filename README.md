# hanayome

白纱底色、樱粉主色、一点香槟金的个人博客。随笔、笔记和杂记都放在这里。

## 来源与许可

本站基于 [astro-koharu](https://github.com/cosZone/astro-koharu)（作者：cosZone）改造，该主题的设计又受 Hexo 主题 [Shoka](https://github.com/amehime/hexo-theme-shoka) 启发。

遵循 **AGPL-3.0**，详见 [LICENSE](./LICENSE)。原作者的版权声明予以保留。

## 与上游的主要差异

- 站点身份：名称、作者、社交链接、友链、关于页全部重写
- 配色：樱粉 + 香槟金，深色模式为深紫夜色
- 内容：清除示例文章，仅保留自己的文章
- 多语言：暂时只保留中文
- 分类：随笔 / 笔记 / 杂记，周刊系列默认关闭

## 本地运行

```bash
pnpm install
pnpm dev      # 开发
pnpm build    # 构建，输出到 dist/
```

需要 Node.js >= 22.20.0。配置集中在 `config/site.yaml`，配色在 `src/styles/theme/`。更多使用方式可参考上游 [GETTING-STARTED.md](./GETTING-STARTED.md)。
