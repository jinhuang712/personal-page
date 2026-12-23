# huangjin.online

黄锦的双语个人主页。纯静态 HTML / CSS / JavaScript，无构建步骤，部署在 GitHub Pages。

## 本地预览

```bash
cd ~/dev/personal/personal-page
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 页面结构

```text
姓名、一句话介绍、GitHub / LinkedIn / 邮箱、GitHub 累计星数
  → gotato、pmo、grafical 各一张卡片
  → 桌面应用
  → 插件
  → 命令行工具
  → 流放之路 2
```

主页是一个文件：`index.html`，样式和脚本都写在里面。`assets/logos/` 放项目 logo，`assets/fonts/` 放字体。字体不从 Google 加载，因为在中国大陆可能打不开。

页面有中文和英文两版：首次按浏览器语言选择，点「中文 / EN」后记住选择。同一句话的两种语言写在一起，前一个 `span` 是 `zh`，后一个是 `en`。改一种语言时，另一种一起改。

## 更新内容

- **项目描述**：用 GitHub 仓库描述的原文，另一种语言是它的翻译。改仓库描述时，这里一起改。
- **星数**：打开网页时从 GitHub 读取。`index.html` 里写着的数字只在读不到时显示，0 星不显示。累计星数不算 fork。
- **新增项目**：在对应分组里复制一条 `li`，换掉 logo、名称、链接和两种语言的描述，再把 `data-repo` 改成仓库名。
- **网站链接**：没有网站的项目只放 GitHub 链接。

项目清单是精选展示，共 13 个。Fork 与明确不对外展示的仓库不列出。

未确认的经历、教育、推荐语和简历不要以占位内容发布；有真实内容后再加区块。

## 项目站点（project.huangjin.online）

各项目的网页统一聚合到 [jinhuang712/projects](https://github.com/jinhuang712/projects)，
按 `https://project.huangjin.online/<项目名>/` 提供访问。给项目加网站链接时，先在该仓库的 `sites.json` 登记，再在主页加「网站」链接。

## 大帅过滤器介绍页

`poe2/dashuai-filter/` 是独立页面，地址 https://huangjin.online/poe2/dashuai-filter/ ，主页的「流放之路 2」里有入口，样式不跟主页走。

- `index.html` 是手写的；`installer.exe`、`filters.zip`、`latest-1.zip` 和 `data.json` 由工具生成，不要手改。
- `latest-1.zip` 是最新的过滤器，玩家手里的安装程序打开时来取它：先找火山引擎，取不到再找本页这一份。这两个地址写死在安装程序里，不能改，也不能删。
- 更新市价或过滤器后，在 `~/dev/games/poe2-dashuai-filter` 运行下面的命令。它更新本页的文件和 `share.png`，提交并推送，再更新其他下载处：

```bash
bash publish/release.sh
```

- 主下载按钮和压缩包指向火山引擎对象存储：北京的桶 `poe2-cn-dashuai`，文件夹 `dashuai-filter/`，因为文件在国内才下载得快。每次下载约 0.6 分钱。更新时用同名文件 `安装大帅过滤器.exe` 和 `大帅过滤器.zip` 覆盖，不用改链接。桶里的文件人人都能下载，不要放别的东西。
- Gitee 在 2026-12-23 屏蔽了账号，发布当天就不能下载，所以不要再把按钮指向那里。
- 备用有两处：同一文件夹里的 `installer.exe`，以及夸克网盘文件夹 `/大帅过滤器` 的永久分享。更新时三处都要换，再不登录各下载一次。
- “累计下载”数的是有人在本页点主按钮、备用地址或压缩包，每次打开网页最多算一次。夸克、GitHub 和直接转发的文件链接不算。数字存在免费的 [Abacus](https://abacus.jasoncameron.dev/docs)，半年没人访问会清零。改数字要用钥匙串 `abacus-dashuai` 里的管理密钥。用脚本点下载按钮测试时，要拦住这个网址，否则会把数字刷高。
- 每次更新会让仓库增加约 12 MB。
- 首屏画成游戏里的掉落：暗色石板地上码着一摞名牌，光柱从名牌后面升起。用户要求码得规整：高价值在上，低价值在下，同等价值同一层，不同价值不同层，通货和装备不同层。标题是最值钱的那种名牌，放在左边，这样不挡光柱，下载按钮也在第一屏；手机上从上到下排。光柱按层从外到里均匀排开，越贵越靠外，所以不会叠在一起。样例取自 `data.json` 的 `cover`，和安装程序第一页是同一份，要换就改过滤器项目 `filter.toml` 的 `cover`。名字照游戏地面上的写法，写法的依据也记在那里。
- `floor.webp` 是首屏的石板地，由过滤器项目的 `publish/floor.cjs` 画出来，不是游戏截图。光柱的样子（细而亮，脚下有光圈，越靠边越向外斜）对照过游戏截图，截图没有放进仓库。
- “价位”画成一个金字塔，每层是物品的一个价值档位（不是过滤器的档位），每层左边放通货，右边放装备，中间留空隙，因为用户说两类不放在一起；右边写这一档有多少种物品，两类合计。用户要的是一个简单的金字塔形状，不用样例拼形状，也不必是尖顶三角形，所以塔顶是平的，最贵的一层才放得下样例。层的宽窄高低只为好看，数量看数字。样例来自过滤器项目 `filter.toml` 的 `pyramid`，数字由 `poe2-filter page` 按当天市价数出，都在 `data.json` 的 `pyramid`。
- 文案用书面的说明文：标题用名词，说明用完整的陈述句，不用口号、押韵短句和口语，因为用户说原来的写法幼稚。各过滤器的说明取自过滤器项目 `filter.toml` 的 `note`，网页在前面加“适用于”，安装程序把它放在“适用于”一栏。
- 光柱画在“颜色与光柱”的最前面，因为用户说网页没有体现出光柱。每一档画最前面的那件样例，光柱的颜色取自 `data.json` 里样例的 `beam`，和过滤器里的一致，网页只把颜色名换成金属名。画出来的颜色是照颜色名估的，没有和游戏里对过。银色只在掉落时亮，所以画得短，并且一闪一闪；系统设了减少动态时不闪。
- `share.png` 是分享时的封面图，由过滤器项目的 `publish/share.cjs` 按首屏画出来。
- `title.woff2` 是思源宋体（SIL OFL 许可）的子集，只含标题用到的字。改标题后，把所有标题的字填进 `https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@900&text=<字>`，下载它给出的字体文件来替换。缺的字会显示成系统字体。

## 天赋模拟器

`poe2/skill-tree/` 是独立页面，地址 https://huangjin.online/poe2/skill-tree/ ，主页的「流放之路 2」里有入口。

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
