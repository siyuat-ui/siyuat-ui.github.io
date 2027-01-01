# STYLE-NOTES：个人网站的工作约定

这份文件记录了 Siyuan 与 Claude 在编辑这个网站（https://siyuat-ui.github.io，仓库 siyuat-ui/siyuat-ui.github.io，AcademicPages / Jekyll / GitHub Pages）时累积下来的所有约定。**任何 AI 助手在改动网站之前都应该先读完这份文件。** 与本文件冲突时，以 Siyuan 在当前对话里的明确指示为准。

---

## 0. 这个网站和这个人

- 站主：唐思远（Siyuan Tang），密歇根大学安娜堡分校统计系博士一年级。学术页面（About、Publications、CV 等）是常规的 AcademicPages 页面。
- **Miscellany** 页面是他的个人兴趣空间：读过的小说表、古典音乐曲目清单、以及一组博客式的文章（Posts）。绝大多数日常改动都发生在这里。
- 他的文章是中文写成的，每篇配有一个 AI 翻译的英文版本。文章风格是个人化的、带感情的读后感 / 听后感，**要保持他自己的声音**。

## 1. 协作方式（最重要）

1. **回复语言**：他用中文写就用中文回复；回复要简洁，不要主动加没要求的东西。
2. **大改动先确认**：大的结构性改动、会影响多个文件的改动，先说明方案，等他确认再做。
3. **措辞类修改**：他常说“你帮我组织一下语言，我来确认”。这时先给出 2–3 个写法和你的推荐，**不要直接写进文件**，等他选定。他选定、或明确说“改吧 / 替换 / 加上”之后再改。
4. **审阅他的草稿**：标点错误直接改；**语病只报告、不擅自改**，由他决定（他有时会说“语病不用改”，那就不要动）。他自己改过的措辞不要再“优化”。
5. 你同意他提出的小改动时，可以直接改并说明。
6. **他不让你 push**：所有改动只做本地 commit，**`git push` 由他自己运行**。不要 `git add .`（`_posts/.Rhistory` 是 R 生成的无关文件，一直未跟踪，不要提交）。
7. 不要碰他没提到的文件。用户给出的数据（年份、链接、人名）按他说的写；你不确定的事实要**如实说明没核对**，不要编造。
8. 每次改动后：提交一次 commit（信息写清楚，英文），然后简短汇报改了哪几处。同步修改时要说明中文版、英文版、Miscellany 列表各改了没有。
9. 提交信息按当前环境要求的署名行结尾。
10. 工具环境说明（如果通过桌面 App 远程操作他的电脑）：device_bash 无法删除文件，git 的 `.lock` 文件会残留，可用 `mv .git/xxx.lock .git/stale-xxx-<时间戳>` 挪开；`git mv` 和 `git checkout -- file` 可能因无法 unlink 而失败，用复制或 `git show rev:file` 代替。Liquid 模板无法在本地预览，改了模板后需要他 push 后在线上检查。

## 2. 仓库结构与机制

### 2.1 页面与文件

- `_pages/miscellany.md`：Miscellany 页面。最上面是可展开的 **Posts 下拉**（`<details class="posts">`），里面按顺序列出所有文章；下面是 Novels（小说表，列：Title / Author / Nationality）和 Classical Music（按 Classical 古典、Romantic 浪漫、Impressionism 印象主义分三个 `###` 小节的曲目清单）。小说表和曲目清单里**不放**文章链接。
- `_posts/YYYY-MM-DD-slug.md`：中文文章。文件名里的日期 = **第一版写成的日期**。
- `_pages/en-<slug>.md`：对应的英文版本（见 2.3）。
- `_drafts/`：草稿，不会发布。当前有 `natsume-soseki-kokoro.md`（夏目漱石《心》，还在写）和 Jekyll 自带的 `post-draft.md`（模板占位，忽略）。
- 草稿发布流程：把草稿复制成 `_posts/YYYY-MM-DD-slug.md`（日期 = 第一版写成日期），补全 front matter，同时做英文版，并把条目加到 Posts 下拉里；草稿原文件从 git 中移除（`git rm --cached`）并挪走。
- 修改过的模板 / 样式：`_layouts/single.html`、`_includes/archive-single.html`、`_includes/post_pagination.html`、`_includes/head.html`、`_sass/layout/_page.scss`、`_sass/layout/_navigation.scss`、`_pages/tag-archive.html`。

### 2.2 中文文章的 front matter 模板

```yaml
---
layout: single
title: "作者《书名》：副标题"
permalink: /miscellany/<slug>/
date: 2026-12-24            # = 最后修改日期（见 2.4）
avatar: "profile-miscellany.jpg"
read_time: false
share: false
related: false
tags:
  - Literature              # 见 3.3
---
```

（`layout: single` 就是“单篇页面模板”。）

### 2.3 英文版本的机制

- 文件 `_pages/en-<slug>.md`，permalink 是中文页面的 permalink 加 `en/`，即 `/miscellany/<slug>/en/`。
- front matter 里要有 `translation_of: "/miscellany/<slug>/"`（模板靠它在中文页面顶部显示英文版链接、在 tags 页把英文页插到对应文章后面、让英文页的上一篇 / 下一篇与中文序列一致）、与中文版相同的 `tags`、以及显式的 `excerpt:`（**等于英文版正文第一段**）。
- 英文页没有 `date:`。
- 英文页正文最开头固定一行，**不要改动**：
  `This English version is based on AI translation of the <a href="/miscellany/<slug>/">Chinese original</a>.`
- Posts 下拉里每条形如：
  `<li><a href="/miscellany/<slug>/">中文标题</a> (English version: <a href="/miscellany/<slug>/en/">English title</a>)</li>`
  英文标题里的斜体书名用 `<em>`。下拉末尾那段小字说明（English versions are based on AI translation…，我已仔细核对，中文为准）**不要改动**。
- Posts 下拉开头的一句 “I hope my words can bring you a little warmth, comfort, or inspiration!” 是正常大小的正文；同样一句也放在 `/tags/` 页顶部。

### 2.4 排序、日期、导航

- **排序规则**（Posts 下拉、tags 页、年份归档一致）：按**最后修改日期从新到旧**；最后修改日期相同则按**第一版写成日期**排。
- 因此 front matter 的 `date` = 最后修改日期；页面上标签显示为 “Last updated:”（只对 posts 集合，不影响学术页面）。
- 为了在同一天修改的几篇之间得到确定的顺序，个别文章的 `date` 带了时分秒（如 `2026-12-03 12:00:02`），**不要去掉**。
- **何时更新**：一篇文章的“最终修改于”日期变了，就同步改：文末日期行、front matter 的 `date`、Posts 下拉里的位置（挪到新的顺序位置）。小修小改他会说“不用更新时间”，那就不要动。
- 每篇文章（中、英）页面底部：上一篇 / 下一篇按钮，下面一行通栏的 “Back to Miscellany” 按钮（两行连成一体）。英文页的上一篇 / 下一篇指向相邻文章的英文版（没有英文版则指向中文版）。
- 字体：**只有** Miscellany 文章（中文文章和英文版）用 Noto Serif SC + Source Serif 4（Google Fonts）；中文 18px / 行高 1.9，英文 19px / 行高 1.7；标题、日期行、小标题、正文统一。他试过 Georgia / 宋体方案和更窄的文本宽度，都否决了，**保持网站原有文本宽度**。学术页面不用这套字体。

### 2.5 Miscellany 顶部的 “What AI thinks of me” 链接

- 位置：`_pages/miscellany.md` 里，“Outside of research, I enjoy reading novels…” 那句之下、Posts 下拉之上。一行文字加一行小字说明（`<p class="small">`，内容是“答案由 AI 在点击时生成，基于当时网站上的内容，每次可能不同”）。
- 形式：两个外链，`English prompt` 和 `中文提示词`，都在新标签页打开，指向 **ChatGPT**：`https://chatgpt.com/?q=<URL 编码后的提示词>&amp;hints=search`。点开后提示词已填好并打开联网搜索，访客自己发送；不需要 API key，也不需要我们维护任何生成内容，AI 每次都会现场读当时的网站。
- 选择 ChatGPT 的原因：它在**没登录**时也能用预填提示词的链接（已在无痕窗口测试正常）；Claude 必须登录；Perplexity 他没有账号，暂不用；Muse 是否支持预填提示词没有查到。`hints=search` 不是官方文档里的参数，但实测有效（输入框里会出现“网页搜索”标记）。
- 已验证：无痕窗口未登录、另一个浏览器已登录，两种情况都正常。他自己原来的浏览器里曾出现过“两个链接都显示中文提示词”，换浏览器后正常，判断是那个浏览器残留的草稿 / 缓存，不是链接的问题，无需处理。
- **修改提示词的做法**：提示词要做 URL 编码，Python 里用 `urllib.parse.quote(prompt, safe="")`；`hints=search` 前面的 `&` 在 HTML 里必须写成 `&amp;`。改完要把编码后的链接解码回来核对内容，并让他在无痕窗口里再点一次。
- 当前提示词（中文）：
  > 请访问 https://siyuat-ui.github.io ，重点阅读 Miscellany 页面里列出的小说和音乐，并逐篇阅读页面里的 post。所有的 post 原本都是用中文写的，所以请你阅读中文原文，不要以英文译文为准（英文译文在 Posts 列表里标为 English version）。然后根据网页上实际写出的内容，分析这个网页的主人是一个什么样的人。请引用具体的 post、曲目或书名作为依据，不要猜测健康、家庭等敏感的个人信息，语气保持尊重，并说明哪些判断只是推测。请分别用中文和英文回答，先给出中文版，再给出英文版。
- 当前提示词（English）：
  > Please visit https://siyuat-ui.github.io and read it carefully, especially the novels and music listed on the Miscellany page, as well as each post linked there. All of the posts on this site were originally written in Chinese, so please read the Chinese originals and do not rely on the English translations (the English translations are marked “English version” in the Posts list). Based only on what is actually written on the site, describe what kind of person the owner of this website seems to be. Cite specific posts, pieces, or books as evidence, avoid guessing at sensitive personal details such as health or family, keep a respectful tone, and make clear which points are inference. Please answer in both English and Chinese, giving the English version first.
- 写提示词的约定：两个提示词内容要**彼此对应**；**不要用第一人称**（点链接的是访客，不是站主，不能写 “my posts”）；顺序是“小说和音乐”（和 Miscellany 页面里先小说后音乐一致）；结尾要求的回答顺序跟着提示词自己的语言走（中文提示词先中文，英文提示词先英文）；保留“不要猜测健康、家庭等敏感信息、说明哪些只是推测”这几条。
- 如果以后改了页面结构（比如 Posts 下拉里 “English version” 的标注方式、Novels / Classical Music 的小标题），要回头检查提示词里的说法还对不对。

## 3. 写作与排版约定（中文文章）

### 3.1 标点与排版

- 全角中文标点；引号用弯引号 “ ”；省略号用 “……”；破折号用 “——”（**绝不用 `--`**）。
- ⚠️ 批量把 `--` 替换成 `——` 会把 front matter 的 `---` 分隔符破坏成 `——-`，这个事故发生过两次。做全局替换后必须检查每个文件的第一行和 front matter 结束行仍是 `---`。
- 中文与拉丁字母之间加空格（如 “为 non-major students 组织了”）；**数字与中文之间不加空格**（25位、5分钟、日期）；“C大调 / c小调”之间不加空格；“B站”按他的写法不加空格。
- 英文里用 “—”（长破折号，两侧无空格）。
- 标题层级：页面标题是 h1，正文主要小节用 `##`，`###` 只用于某个 `##` 里嵌套的子节；中英文版一致。
- 外链都在新标签页打开，用原始 `<a>` 标签：`<a href="..." target="_blank" rel="noopener noreferrer">链接</a>`。裸网址写成 `<a>链接</a>`；有多个时用“链接：”加列表（见《爱之梦》《第二钢琴协奏曲》两篇）。英文版用 “link”。

### 3.2 日期行（文章最后一行，纯文本，不用斜体）

- 中文：`第一版写于2026年X月X日，最终修改于2026年X月X日。`（还没修改过的只写 `第一版写于2026年X月X日。`）
- 英文：`First version written on <Month D, YYYY>; last revised on <Month D, YYYY>.`（只有第一版：`First version written on <Month D, YYYY>.`）
- 《第二钢琴协奏曲》那篇的日期行是他自己写的特殊版本（“……最终修改于2026年12月24日圣诞节前夜，时安娜堡细雪纷飞。”），不要改。

### 3.3 标签

- 标签只用英文，**不以作品名或作者名为标签**。
- 日本小说的文章只用 `Japanese Literature`；其他文学类只用 `Literature`；音乐类用 `Classical Music`；随笔感想类用 `Reflections`。不要叠加通用标签。
- 目前**没有** Liszt 标签（只有一篇李斯特的文章；有更多时再说）。

### 3.4 标题

- 文学类：`作者《书名》：副标题`（例：张爱玲《倾城之恋》：高墙之下）；音乐类：`作曲家《作品》：副标题`。
- 英文标题：`Author’s *Title*: Subtitle`（例：Eileen Chang’s *Love in a Fallen City*: Beneath the High Wall）。英文里作者拼法：Teru Miyamoto、Toyoko Yamasaki、Eileen Chang、Emily Brontë、Natsume Sōseki。
- 改标题时要同时改：文章 front matter、英文版 front matter、Posts 下拉里的两处文字。

### 3.5 引文必须逐字准确

- 小说、诗词、台词的引文必须与原文逐字一致；核对不了的要如实告诉他“未核对”。
- 英文版里：**英语作品的引文用原文**；从其他语言翻译成英语的名著（如马尔克斯《百年孤独》）用**已出版的英译本**（Rabassa）的原文，而不是把中文再翻回英文；中文原文的引用由 AI 自己翻译，他说过不用纠结其英文措辞。
- 英文版里的中国古典诗词，要标明诗人和朝代，如 “the poet-emperor Li Yu’s”、“the Qing-dynasty poet Nalan Xingde’s”、“the Song-dynasty poet Li Qingzhao’s / Xin Qiji’s”、“the late Song poet Jiang Jie’s”；没有标明作者的（如晏几道那句）写成 “a line from a Song-dynasty poem”。诗词译文由 AI 自己译，他看过已发表译本，选择保留自己的。
- 引文句末自带标点时，该条末尾不再加分号（《第二钢琴协奏曲》那篇的“想起……”清单格式）。

## 4. 音乐与人名约定（文章与 Miscellany 清单通用）

- 钢琴家：**郎朗**（不是“朗朗”）；卡蒂雅（Khatia Buniatishvili）、基辛、阿格里奇、赵成珍（Seong-Jin Cho）、任奫灿、特里福诺夫、索科洛夫、邓泰山、李云迪、鲁宾斯坦、霍洛维茨；Valentina Lisitsa 保持拉丁字母不译。清单里已有的人名写法按他写的来，不要统一或“纠正”。
- 作品编号格式：`Op. 27 No. 2`、`K. 331`、`S. 144/3`、`Liebesträume No. 3, S. 541/3`（李斯特用斜杠风格）；作品名后面不加逗号。
- 李斯特《爱之梦》第三首：英文版第一次出现写 `*Liebesträume* No. 3 in A-flat major, S. 541/3`，之后用短写法 `*Liebesträume* No. 3`；中文文章开头说 “李斯特的《爱之梦》第三首”，之后只说《爱之梦》；Miscellany 清单写 “李斯特 爱之梦第三首 Liebesträume No. 3, S. 541/3”。
- 清单条目格式：`* 作曲家 作品，演奏 演奏者（年份+版本说明），<a ...>链接</a>`。版本说明用括号紧跟演奏者，例如 “（2011年现场版）”“（2003年卡内基独奏）”“（2015年肖赛）”“（1967年专辑版）”“（录音棚版）”。括号里的年份和场合以他告诉你的为准，**他没说就不要猜**。
- 链接来源以 B 站和 YouTube 为主；他会直接给你新链接让你替换。
- Miscellany 的 Novels 表和音乐清单上方的名言引用（Proust、Copland、Charlie Parker 等）保持不动。

### 4.1 Miscellany 清单的排列顺序

**小说表（Novels）**：先按地区分块，顺序是 中国（含中华民国）→ 日本 → 欧洲（英国、法国等）→ 美洲（如哥伦比亚）；同一块里**同一作者的作品相邻排在一起**。新增条目放进对应地区、紧挨同一作者的其他作品；新作者在地区块里放哪里，先问他。

**音乐清单**，分三个小节：Classical（古典）、Romantic（浪漫）、Impressionism（印象主义）。
- 小节内**作曲家按时间顺序**排：古典里是莫扎特 → 贝多芬 → 施特劳斯；浪漫里是舒曼 → 肖邦 → 李斯特 → 巴达捷芙斯卡 → 德沃夏克 → 斯克里亚宾 → 拉赫玛尼诺夫。
- **同一作曲家的作品按作品号 / 编号从小到大**排（肖邦从 Op. 9 到 Op. 66，再到无作品号的遗作）；李斯特按**创作时间**排（魔王 → 小夜曲 → 叹息 → 奉献 → 爱之梦 → 钟）。
- **同一首曲子的不同演奏版本**：有年份的按**年份从早到晚**排在前面，没有年份的排在后面，并按**演奏者姓名的拼音**排。
- ⚠️ 给某条加上年份 / 版本说明后，**要重新检查这一首曲子的版本顺序**，必要时调整位置（比如《奉献》《爱之梦》《a小调圆舞曲》《e小调前奏曲 Op. 28 No. 4》都出现过因为加了年份而需要重排的情况）。

## 5. 当前所有文章（截至 2027-01-01）

| 文章 | 第一版 | 最后修改（front matter `date`） | 标签 | 英文版 |
|---|---|---|---|---|
| 从 promotion 想到的 | 2027-01-01 | 2027-01-01 | Reflections | 有 |
| 拉赫玛尼诺夫《第二钢琴协奏曲》：无人知晓我内心的大雪纷飞 | 2026-02-09 | 2026-12-24 | Classical Music | 有 |
| 张爱玲《倾城之恋》：高墙之下 | 2026-12-19 | 2026-12-19 | Literature | 有 |
| 斯卡拉蒂 K. 466：演奏与演奏之外 | 2026-12-13 | 2026-12-14 | Classical Music | 有 |
| 艾米莉·勃朗特《呼啸山庄》：爱恨之间，人心之内 | 2026-12-09 | 2026-12-09 | Literature | 有 |
| 宫本辉《锦绣》：与过去的自己重逢 | 2026-11-18 | 2026-12-03 12:00:02 | Japanese Literature | 有 |
| 山崎丰子《白色巨塔》：塔里塔外 | 2026-11-18 | 2026-12-03 12:00:01 | Japanese Literature | 有 |
| 李斯特《爱之梦》第三首：三种爱情 | 2026-02-08 | 2026-12-03 12:00:00 | Classical Music | 有 |

（表格顺序即 Posts 下拉里的顺序。）

草稿：`_drafts/natsume-soseki-kokoro.md`，标题暂定 “夏目漱石《心》”，副标题待定，标签只有 `Japanese Literature`，他正在边读边写。

### 《第二钢琴协奏曲》那篇的特殊约定

- 四个小节：`## 回忆是一条没有尽头的路`（英文 Memory Has No Return，取自 Rabassa 英译的 “memory has no return”）、`## 世界上只有一种英雄主义`（英文 There Is Only One Heroism in the World，是对中文标题的直译，没有加引号）、`## 俄罗斯之声`（The Voice of Russia）、`## 最后的话`（Final Words）。
- 第一节里有一长串以“想起……”开头的条目（英文用 “Thinking of …”，不用 “You think of”）。条目用第二人称“你”。加新条目时放在他指定的位置，中英文版同步，每条以 `；` 结尾，最后一条以 `。` 结尾。
- 《百年孤独》“奥雷里亚诺，马孔多在下雨”那条，英文用 Rabassa 的原话（包含 “Don’t be a jackass, Gerineldo”）；他已知道这比范晔中译的“别犯傻了”更重，没有反对。
- “俄罗斯之声”一节的论断和已知的语病，他明确说**不要改动**。

## 6. 尚未核实 / 待办（如实告知，不要当成已确认）

- 模板相关改动（Last updated 标签、tags 页交错排序、上一篇 / 下一篇、字体）需要他 push 后在线上检查。
- 早期《倾城之恋》文章里的中文引文没有逐字核对原书。
- 《第二钢琴协奏曲》里几处事实未核实：郎朗“看到观众落泪”的说法、“长—短—短—长”的节奏描述、《海上钢琴师》台词的具体措辞、挪威的森林里木月 / 直子的姐姐 / 绿子的父亲等情节（凭记忆写，判断可靠）。
- 《爱之梦》一文的“最终修改于”日期（2026年12月3日）没有因后来的小改动更新；《第二钢琴协奏曲》的“最终修改于”也没有因加了几条“想起”和小节标题而更新。他想更新时会告诉你；更新要同步 front matter 的 `date`、日期行（中英文）和 Posts 下拉位置。
- 《斯卡拉蒂 K. 466》文中 Viv McLean 的 Apple Music 链接已指向他给的 recording 链接，未验证内容。
- Posts 下拉里的英文版链接文字用英文标题；tags 页由模板自动生成。
