# Guangping Liu 个人主页：上传和修改说明
My personal page: https://guangpingliu2024.github.io/ <br>
网站只用了 HTML 和 CSS，不需要编译。改完文件 push 到 GitHub，1 到 2 分钟后网站就会更新。

## 文件对应关系

| 文件 | 内容 |
|---|---|
| `index.html` | Home：简介、研究方向、最新 3 条 news、最新论文 |
| `research.html` | Research：WheelArm-Sim、Treadmill、Earlier projects |
| `publications.html` | Publications：按年份分组 |
| `news.html` | News：时间线 |
| `life.html` | Life：Yoyo、Art、Climbing |
| `css/style.css` | 所有颜色和样式（最上面 `:root` 里是绿色配色） |
| `images/` | 照片，按页面分子文件夹 |
| `media/` | 本地视频 |
| `.nojekyll` | 告诉 GitHub 不用 Jekyll，不要删 |

## 加一条 News
在 `news.html` 里复制一整段 `<article class="news-item"> ... </article>`，粘贴到最上面，然后改日期、标题、文字和图片路径。
再到 `index.html` 的 "Latest news" 里改那 3 行。

## 加一篇论文
在 `publications.html` 里找到对应年份，复制一段 `<article class="card pub"> ... </article>`，改标题、作者、会议和 PDF 链接。
没有 PDF 就把 `<a class="btn small" ...>PDF</a>` 删掉。新的一年就复制整个 `<section class="year"> ... </section>`。

## 加一个研究项目
在 `research.html` 里复制一段 `<article class="card project"> ... </article>`。
YouTube 视频只要换掉 `embed/` 后面的视频 ID（YouTube 链接里 `v=` 后面那串）。

## 加照片
1. 把照片放进对应的 `images/` 子文件夹，文件名用英文、不带空格，例如 `images/life/yoyo-4.jpg`。
2. 照片最好先压缩到长边 1600 像素以内。
3. 在页面里复制一个 `<figure>...</figure>` 或 `<img ...>`，改 `src` 和 `alt`（alt 是照片的文字描述）。

## 改颜色
打开 `css/style.css`，改最上面 `:root` 里的颜色值，全站一起变。
