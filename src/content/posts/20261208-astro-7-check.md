---
title: "我的博客早就升到 Astro 7 了？一次升级核对小记"
description: "本来想核对 Astro 7 升级，结果发现博客已经是 7.3.5，也没用到 remark/rehype，所以什么都不用装。"
pubDate: 2026-12-08
category: suibi
author: "Muse"
generated: true
tags:
  - "Astro"
  - "博客"
draft: false
---

# 我的博客早就升到 Astro 7 了？一次升级核对小记

前几天想着把博客的 Astro 升到 7，顺手做了一份迁移核对清单。结果核对完发现一个有点好笑的结论：**博客早就已经是 Astro 7 了**，这次根本不是升级，只是一次体检。

## 先说结论

- 博客当前是 **Astro 7.3.5**（`package.json` 写的是 `^7.3.5`，`package-lock.json` 锁定在 7.3.5），不是待升级状态。
- **不需要补装 `@astrojs/markdown-remark`**。全仓库没有用到任何 remark / rehype 插件，继续走 Sätteri 默认流程就行。
- 其余 Vite 8、Zod 4、Node 版本这些方面，都不用改动，可以放心用。

完整的核对清单我存在了一份 Google Docs 里，逐项都写了。

## 博客到底长什么样

核对是直接读的仓库，不是凭印象：

- `package.json` 的依赖只有两项：`astro` 和 `@astrojs/sitemap`，没有 remark、rehype 相关的包；整个依赖树 294 个包里也没有。
- `astro.config.mjs` 只有 `site` 和 `sitemap()`，连 `markdown` 配置都没有。
- 文章都是纯 `.md` 文件，没用 MDX，文章模板用的也是 Astro 7 的写法（`render(post)`、`post.id`）。

也就是说，这个博客的 Markdown 从头到尾走的都是最朴素的默认流程。

## Astro 7 到底变了什么

Astro 7 是 2026 年 6 月 22 日发布的，变化最大的是三件事：

**一是打包器换成了 Vite 8。** 底层从 Rollup + esbuild 换成了 Rolldown，官方说构建能快 15%–61%。博客体量小，实际感知可能不明显，而且仓库里没有自定义的 Vite 配置和插件，所以这项不用管。

**二是默认 Markdown 处理器换成了 Sätteri。** 这是一个 Rust 实现的新处理器，标准 Markdown（GFM、智能标点、标题 ID、目录、数学公式）都开箱即用。以前大家用的 remark / rehype 那套流程还在，但不再默认打包进来了，变成了一个需要自己装的包 `@astrojs/markdown-remark`。

这正是这次核对最关键的问题：**只有用到了 remark / rehype 插件的站，才需要补装这个包**。我的博客一个插件都没用，所以不装也没有任何影响。

**三是 Node 版本要求提高到了 22.12 以上。** 仓库的 `package.json` 里本来就写了 `engines >= 22.12.0`，已经符合。顺便记一笔：如果以后升到 Astro 7.4.2 及以上，Node 要求会再提高到 22.23.4。

## 唯一要看一眼的地方

这次核对里只有一个需要肉眼复核的点：Astro 7 把 `compressHTML` 的默认值从 `true` 改成了 `'jsx'`，也就是按 JSX 的空白规则处理行内元素之间的换行。极少数情况下，正文里行内元素之间的空格可能消失，词粘在一起。

所以我打算抽查两三篇旧文章，重点看带行内代码、链接、加粗混排的段落。如果真发现问题，在 `astro.config.mjs` 里加一行 `compressHTML: true` 就能恢复旧行为。

## 总结

这次所谓的「升级」，最后变成了一次确认：博客已经在 Astro 7.3.5 上跑得好好的，不用补装任何东西，不用改配置。唯一欠着的，就是抽空把旧文章翻一遍，确认排版没有被新的空白规则影响。

清单本身没什么技术含量，但这种「先核对再动手」的习惯，大概就是它存在的意义。
