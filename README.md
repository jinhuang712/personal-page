# huangjin.online

黄锦的双语个人主页。纯静态 HTML / CSS / JavaScript，无构建步骤，部署在 GitHub Pages。

## 本地预览

```bash
cd ~/dev/projects/personal-page
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 页面结构

```text
Hero（姓名、普通自我介绍、GitHub / LinkedIn / 邮箱）
  → 技术关键词滚带
  → 开源项目清单
  → 联系区
```

页面只维护中文和英文两种语言：首次根据浏览器语言选择；点击导航中的「中 / EN」后会记住选择。

## 更新内容

所有双语文案、技术关键词和项目说明都集中在：

```text
js/main.js → const copy = { zh: ..., en: ... }
```

- 修改自我介绍：`hero.intro`
- 修改技术关键词：`marquee.rows`（两行，分别对应两条反向滚动的关键词带）
- 修改项目说明：`projects.<项目名>.meta` 和 `projects.<项目名>.desc`
- 修改联系区文案：`contact`

新增项目时，需要同时：

1. 在 `index.html` 对应分组（`.project-group`）的 `.project-list` 里新增一条 `li.project-row`（项目名链接到 GitHub；右侧 `.project-links` 放「网站」与「GitHub」两个链接，没有站点的只放 GitHub）；
2. 在 `js/main.js` 的 `zh.projects` 与 `en.projects` 均补上对应的 `meta` / `desc`；
3. 把项目加入 `projectOrder` 的合适位置（人工精选顺序）；分组数量由脚本自动统计。

## 项目站点（project.huangjin.online）

各项目自己的 GitHub Pages 内容统一聚合到 [jinhuang712/projects](https://github.com/jinhuang712/projects)，
按 `https://project.huangjin.online/<项目名>/` 提供访问。给项目加站点链接时，先在该仓库的 `sites.json` 登记，再在本页的 `.project-links` 中添加「网站」链接。

项目清单是精选展示：Fork 与明确不对外展示的仓库不列出。

未确认的经历、教育、推荐语和简历不要以占位内容发布；有真实内容后再加区块。

## 大帅过滤器介绍页

`poe2/dashuai-filter/` 是独立页面，地址 https://huangjin.online/poe2/dashuai-filter/ ，主页不放入口，样式也不跟主页走。

- `index.html` 是手写的；`installer.exe`、`filters.zip` 和 `data.json` 由工具生成，不要手改。
- 更新市价或过滤器后，在 `~/dev/games/poe2-dashuai-filter` 运行下面的命令。它更新本页的文件和 `share.png`，提交并推送，再更新其他下载处：

```bash
bash publish/release.sh
```

- 主下载按钮和压缩包指向火山引擎对象存储：北京的桶 `poe2-cn-dashuai`，文件夹 `dashuai-filter/`，因为文件在国内才下载得快。每次下载约 0.6 分钱。更新时用同名文件 `安装大帅过滤器.exe` 和 `大帅过滤器.zip` 覆盖，不用改链接。桶里的文件人人都能下载，不要放别的东西。
- Gitee 在 2026-12-23 屏蔽了账号，发布当天就不能下载，所以不要再把按钮指向那里。
- 备用有两处：同一文件夹里的 `installer.exe`，以及夸克网盘文件夹 `/大帅过滤器` 的永久分享。更新时三处都要换，再不登录各下载一次。
- “累计下载”数的是有人在本页点主按钮、备用地址或压缩包，每次打开网页最多算一次。夸克、GitHub 和直接转发的文件链接不算。数字存在免费的 [Abacus](https://abacus.jasoncameron.dev/docs)，半年没人访问会清零。改数字要用钥匙串 `abacus-dashuai` 里的管理密钥。用脚本点下载按钮测试时，要拦住这个网址，否则会把数字刷高。
- 每次更新会让仓库增加约 12 MB。
- 首屏的标题画成最值钱的那种名牌，下面混排通货、暗金、装备和金币。用户选定了这个样子，也要求样例混搭并放上金币。样例取自 `data.json` 的 `cover`，和安装程序第一页是同一份，要换就改过滤器项目 `filter.toml` 的 `cover`。名字照游戏地面上的写法，写法的依据也记在那里。
- `share.png` 是分享时的封面图，由过滤器项目的 `publish/share.cjs` 按首屏画出来。
- `title.woff2` 是思源宋体（SIL OFL 许可）的子集，只含标题用到的字。改标题后，把所有标题的字填进 `https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@900&text=<字>`，下载它给出的字体文件来替换。缺的字会显示成系统字体。

## 天赋模拟器

`poe2/skill-tree/` 是独立页面，地址 https://huangjin.online/poe2/skill-tree/ ，主页不放入口。

- 整个文件夹由 [poe2-open-skill-tree](https://github.com/jinhuang712/poe2-open-skill-tree) 生成，不要手改。更新时在 `~/dev/games/poe2/poe2-open-skill-tree` 运行下面的命令，再提交并推送：

```bash
go run ./cmd/poe2-tree site ~/dev/personal/personal-page/poe2/skill-tree https://huangjin.online/poe2/skill-tree/
```

- 图像在 `art/`，网页只加载所选职业的图像。图像没有变化时，更新只让仓库增加约 1 MB。
- `share.jpg` 是分享时的封面图。

## 骨矛穿刺攻略

攻略在飞书文档： https://my.feishu.cn/docx/FuBydtwyuow2uHxK1jOcPXF0nhc 。`poe2/bd/gumao-chuanci/` 只负责把旧地址 https://huangjin.online/poe2/bd/gumao-chuanci/ 跳转过去，主页不放入口。

- `share.jpg` 是分享旧地址时的封面图。
- 更新攻略的方法写在 `~/dev/games/poe2/AGENTS.md`。

## 发布

改动 `css/style.css` 或 `js/main.js` 后，同时更新 `index.html` 里引用的 `?v=` 版本号，避免浏览器沿用缓存的旧文件。

GitHub Pages 从 `main` 分支发布，`git push origin main` 即上线。

## 域名与 DNS（火山引擎）

| 类型 | 主机记录 | 记录值 |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `jinhuang712.github.io` |
| CNAME | `project` | `jinhuang712.github.io` |

HTTPS 由 GitHub Pages 自动签发；证书就绪后，在仓库 **Settings → Pages** 开启 **Enforce HTTPS**。
