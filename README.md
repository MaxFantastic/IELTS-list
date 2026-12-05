<div align="center">

<img src="./docs/assets/banner.svg" alt="词汇练习室 · IELTS Banner" width="100%" />

# 词汇练习室 · IELTS

**内置 7,978 条 A–Z 雅思词汇的移动端优先刷题与智能间隔复习 PWA**  
单文件零外部脚本依赖 · 四种练习模式 · 错题到期调度 · 离线主屏幕安装

<p>
  <a href="https://maxfantastic.github.io/IELTS-list/">
    <img src="https://img.shields.io/badge/立即在线背词-GitHub%20Pages-344f47?style=for-the-badge&logo=githubpages&logoColor=white" alt="在线背词" />
  </a>
  <img src="https://img.shields.io/badge/Vocabulary-7%2C978%20Entries%20(A--Z)-263c36?style=for-the-badge" alt="7,978 Entries" />
  <img src="https://img.shields.io/badge/Algorithm-1%2F3%2F7%2F14%2F30d%20SRS-52796f?style=for-the-badge" alt="Spaced Repetition" />
  <img src="https://img.shields.io/badge/PWA-Single%20HTML%20Offline-f7f6f1?style=for-the-badge" alt="PWA Ready" />
</p>

[在线打开](https://maxfantastic.github.io/IELTS-list/) · [四种刷题模式](#-四种刷题模式) · [智能复习机制](#-智能复习与筛选策略) · [手机主屏幕与备份](#-手机主屏幕安装与数据备份) · [词库来源说明](#-词库来源与原文处理说明)

</div>

---

## 📱 在线使用

> **推荐手机直接访问 GitHub Pages 固定网址**：**[https://maxfantastic.github.io/IELTS-list/](https://maxfantastic.github.io/IELTS-list/)**  
> 电脑端也可直接打开仓库中的单文件 `index.html` 开始练习，所有词库与程序已完整内置，无需登录或上传数据。

---

## 🎯 四种刷题模式

| 模式 | 交互说明 |
| :--- | :--- |
| **🇬🇧 英译中** | 给出英文单词，从四个中文释义选项中择一；干扰项均采自原词库，自动排除同拼写、同完整释义及明显重合片段。 |
| **🇨🇳 中译英** | 给出中文释义，四选一挑出对应英文单词，单轮内尽量避免重复相同拼写。 |
| **⌨️ 拼写练习** | 看原文中文释义键入英文拼写；自动忽略大小写与连续空格；对 `a, an` 等合列条目输入任意一项或完整条目均判对（严格核对原文，不擅自修改拼写）。 |
| **🗂️ 单词闪卡** | 先回忆再翻面，通过「我认识 / 再学一次」自评推动记忆巩固；词库列表完整保留全部原文条目。 |

---

## 🧠 智能复习与筛选策略

- **精准范围筛选**：支持按 **全部词 / 未练习词 / 错题 / 收藏** 与 **A–Z 首字母**筛选，单轮可选 `10`、`20` 或 `50` 题（不足题数按实际出题）。
- **记忆调度曲线**：智能复习优先安排待复习错题，其次抽取到期词、未练词与其他词；每次答对递增复习间隔（`1 → 3 → 7 → 14 → 30 天`），答错即重置连续正确次数。
- **错题消融与掌握**：连续正确 `2` 次移出待复习错题，连续正确 `3` 次记为已掌握；暂停后可从首页继续，答题刷新不会重复计分。

---

## 📲 手机主屏幕安装与数据备份

- **添加到主屏幕**：
  - **iPhone Safari**：打开线上网址 → 点击「分享」→「添加到主屏幕」。
  - **Android Chrome**：打开菜单 →「添加到主屏幕」或「安装应用」。
- **离线缓存**：使用线上地址联网打开一次，待「我的」页面显示 **“已完成离线缓存”** 后即可离线刷题（设备清理浏览器缓存后重新联网打开一次即可恢复）。朗读功能调用系统/浏览器自带英语语音，部分设备可能需要联网支持。
- **JSON 学习备份**：记录保存在本机浏览器存储（不自动跨设备同步，隐身模式或清理站点数据会导致丢失）。可在 **我的 → 导出学习备份** 保存 JSON，在新设备通过 **导入学习备份** 恢复累计记录、错题、收藏与设置。

---

## 📖 词库来源与原文处理说明

- **来源**：[新东方在线《雅思7600词汇表(顺序版) 汇总》](https://m.koolearn.com/ielts/20140411/785955.html)（获取日期：2026-11-14）。
- **条数核对**：覆盖 A–Z 全部 127 个正文分页，实际整理 **7,978 条**；忠实保留原文重复项、大小写变体、词性与释义，不按标题「7600」人为增删。每张词卡的「查看原文与来源」均可核对原文与来源页。
- **客观边界**：原页未附音标和例句，应用未自行编造；仅合并 5 处原释义续行、按 `n.` 标记拆开 `endn.` 与 `Europen.` 连写、剔除 4 处 `[NextPage]` 排版符，其余原文拼写/词性特征均如实保留。分发与自部署请保留此来源说明。

---

## 📂 文件清单与自部署

<details>
<summary>点击展开：文件结构、离线更新与 GitHub Pages 部署说明</summary>

| 文件 | 用途 |
| :--- | :--- |
| `index.html` | 全部界面、刷题逻辑与 7,978 条词库（支持单文件直接运行） |
| `manifest.webmanifest` | 手机主屏幕应用名称与主题色设置 |
| `sw.js` | 静态资源离线缓存 Service Worker |
| `icons/` | `192×192` 与 `512×512` 桌面/移动应用图标 |
| `docs/assets/banner.svg` | 仓库主页横幅视觉 |

1. 如需部署到你自己的 GitHub Pages，只需上传 `index.html`、`manifest.webmanifest`、`sw.js` 与 `icons/` 至仓库根目录，在 **Settings → Pages** 选择 **Deploy from a branch (`main` / `/ (root)`)**。
2. 更新页面时请同步更新 `index.html` 与 `sw.js`，新版离线缓存激活后重开即可无缝延续既有学习记录。

</details>
