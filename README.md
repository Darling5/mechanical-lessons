# 结构工程经验库

[**我的公开经验**](https://github.com/Darling5/mechanical-lessons/issues?q=is%3Aissue%20author%3A%40me%20%22什么情况下遇到了什么问题%22%20in%3Abody)　·　[下载个人经验册](https://github.com/Darling5/mechanical-lessons/raw/refs/heads/main/notebook.html)　·　[写一条公开经验](https://github.com/Darling5/mechanical-lessons/issues/new?template=lesson.yml)

## 遇到类似问题，先查哪一步？

从工程复盘和评审清单中整理的 7 条公开笔记。点问题看对照步骤、判断依据和复测记录。

| 遇到的问题 | 先做什么 | 依据 |
| --- | --- | --- |
| [柱底悬空 0.2 mm，为什么检查没报警？](cases/01.md) | 指定柱和底板，单独查间隙与底面覆盖 | 几何实测 |
| [同为 M2，长一毫米为什么可能锁不紧？](cases/02.md) | 从螺钉头下的承压面算起 | 尺寸复算 |
| [深槽加了圆角，模具刀具还是进不去？](cases/03.md) | 先在模仁上画最窄和最深两个截面 | 评审复盘 |
| [侧孔穿过加强筋，锁盖力往哪里走？](cases/04.md) | 从螺钉头沿承压面一直追到壳底 | 评审复盘 |
| [周圈有密封圈，附件孔还会漏吗？](cases/05.md) | 从孔口单独画一条通向内腔的路径 | 评审复盘 |
| [船形开关开孔对了，卡扣却弹不出来](cases/06.md) | 先量安装边的实际夹板厚度 | 装配复盘 |
| [天线座放得下，螺母却没法拧](cases/07.md) | 把扳手和线缆也放进装配图 | 装配复盘 |

[下载离线经验册](https://github.com/Darling5/mechanical-lessons/raw/refs/heads/main/notebook.html) 后可搜这 7 条。点「用这条做复测」生成个人记录，填上自己的工况和结果。内置内容单独显示，备份只保存你的记录。

## 给自己留一份能复用的记录

- **自己记。** 将个人经验册保存为 HTML，用浏览器打开。从「写一条本地笔记」开始，记录材料、工艺、尺寸与公差、装配顺序、工具空间及受力状态。这些笔记只在当前页面，关闭前点「备份全部 JSON」，下次打开备份即可接着写。请把备份保存在自己的目录。
- **下次查。** 按主题或关键词找相似问题，先核对适用条件。改完后点「编辑 / 记录复测」，补上结果。可以把筛选出的内容导出为 Markdown，形成自己的排查清单。
- **换电脑。** 私人笔记带走 JSON。公开经验在另一台电脑登录 GitHub 点「我的公开经验」即可查看，也可在经验册输入用户名读取本库公开投稿，无需访问令牌。公开稿的更新请在原帖正文补充。
- **每周回顾。** 找一条未解决的问题，记下一个能区分原因的实验。把已经验证的做法改写成一句「当……时，先检查……，用……判断是否有效」。

## 现场工具

**[排查「尺寸都合格，装配还是卡住」](guide.md)**　·　[下载装配间隙极限估算工具](https://github.com/Darling5/mechanical-lessons/raw/refs/heads/main/calculator.html)

计算器保存到本机后，用浏览器打开即可。参数留在当前页面。示例值仅供演算。

[向同行求助](https://github.com/Darling5/mechanical-lessons/issues/new?template=help.yml)　·　[分享一次经验](https://github.com/Darling5/mechanical-lessons/issues/new?template=lesson.yml)　·　[看看谁需要帮助](https://github.com/Darling5/mechanical-lessons/issues?q=is%3Aissue+is%3Aopen+label%3A互助中)　·　[查看已解决问题](https://github.com/Darling5/mechanical-lessons/issues?q=is%3Aissue+label%3A已解决)

## 参与和回馈

可以直接用工具、参与答疑，或把遇到的问题发出来。回答时试着给出一个能区分两种原因的实验。提问者回测后，欢迎在原帖写明结果，维护者可标为「已解决」。重复出现的问题适合整理成公开清单或算例，并链接原帖、署名贡献者。

**公开经验会参与每周整理。** 维护者每周汇总通过「分享一次经验」发布的帖子，复核后可将脱敏方法和来源链接保留在个人非公开 Agent 经验库。只分享有权公开且愿意被这样整理的内容。求助帖和评论不纳入这条流程。

[全部讨论](https://github.com/Darling5/mechanical-lessons/issues?q=is%3Aissue)　·　[已复核经验](https://github.com/Darling5/mechanical-lessons/issues?q=is%3Aissue+label%3A已复核)

**投稿会立即公开。** 只分享有权公开的内容。请去掉客户和项目名称、个人信息、内部图纸、代码、密钥和设备编号。截图和附件也要检查。

## 怎么写

登录 GitHub，点击上方「分享一次经验」，填一个便于检索的标题，写清遇到了什么、下次会怎么做。无需下载仓库。已有相似案例时，可以直接在原帖补充不同的条件或反例。

适合收录的主题包括材料与工艺、尺寸链与公差、模具与注塑、紧固与支撑、密封与防护、装配与维修、试产与失效。

### 写法示例 · 虚构场景

**单件尺寸合格，装上支架后螺钉仍然拧不紧**

- **现象**　支架贴合时螺钉能穿孔，套筒却被旁边的折边挡住。
- **已试过的办法**　改用薄壁套筒后样件能装上，产线工具能否通用还需核实。
- **下次先查什么**　下次把量产工具外径和进退路径带入装配检查，同时模拟拆卸。

## 怎么复用

新投稿标记为「待复核」。维护者核对证据和适用范围后可改标「已复核」。遇到相反结果，请在评论中说明条件差异，维护者可加上「有反例」。引用时保留原帖链接和适用条件。

其他方向　[嵌入式工程](https://github.com/Darling5/embedded-lessons) · [硬件工程](https://github.com/Darling5/hardware-lessons)
