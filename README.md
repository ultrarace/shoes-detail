# KL24-767 商品详情页（内部使用说明）

> 这份说明只给维护者看，**不会出现在对外页面上**。对外页面只有 `index.html` 和 6 个详情页。

## 站点结构

```
index.html            目录页（对外）：3 套商品 × 中英文的入口
set-a-black-cn.html   第 1 套 黑色战术跑鞋 · 中文
set-a-black-en.html   第 1 套 黑色战术跑鞋 · 英文
set-b-camo-cn.html    第 2 套 迷彩战术靴 · 中文
set-b-camo-en.html    第 2 套 迷彩战术靴 · 英文
set-c-fishing-cn.html 第 3 套 岛礁钓鱼鞋（毛毡底）· 中文
set-c-fishing-en.html 第 3 套 岛礁钓鱼鞋（毛毡底）· 英文
assets/style.css      全部页面共用的样式表
assets/img/           页面用到的图片（已压缩、英文文件名）
```

## 怎么打开

双击任意 `.html` 文件即可用系统默认浏览器打开，不需要联网，也不需要装软件。

## 怎么改

- **改文字**：用记事本或 VS Code 打开对应 HTML，直接改标签之间（`<h2>`、`<p>` 里）的内容，保存后刷新浏览器即可。
- **改颜色**：打开 `assets/style.css`，最上面的 `:root` 里，`--accent` 是主色（现在是青绿），`--bg` 是页面底色。
- **换图片**：新图放进 `assets/img/`，再把 HTML 里对应 `<img>` 的 `src` 改成新文件名。
- **新增一套商品**：复制一对 `set-*.html` 改名，再在 `index.html` 里复制一张卡片，改标题和链接即可。

## 图片约定

- 图片都来自 `鞋` 素材目录，统一压缩到宽 1200px 以内，文件名改成英文，避免链接里的空格和中文导致打不开。
- **底片判断规则**（页面文案也按这个写）：橡胶底和钢钉底外形完全一样，只看小圆点——**发亮＝装了钢钉，纯黑＝橡胶空位（没装钉）**。参照图见 `鞋/新建文件夹/橡胶底.jpg` 与 `钢钉底.jpg`。
- 页面只用实拍照片，不使用 AI 生成图（AI 图鞋型、鞋底纹路会变形）。

## 上线

站点由 GitHub Pages 发布：仓库 `ultrarace/shoes-detail` 的 `main` 分支根目录即为站点根目录，
推送到 `main` 后访问 <https://ultrarace.github.io/shoes-detail/> 即会更新（通常有几十秒构建时间）。

更新流程：

```bash
git add .
git commit -m "更新详情页"
git push origin main
```
