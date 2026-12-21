# 用户资料

## 设备环境
- 手机：realme GT8（RMX6699），骁龙 8 Elite，realme UI 17.0.0.112，安卓 16，原装 120W 快充
- 系统：OPPO ColorOS，已 root；KernelSU（ksud 4.1.2），已装 LSPosed，未装 metamodule
- KernelSU kernel_umount 已开启；Bootloader 已解锁，用户希望保留该状态
- 已装 Hide My Applist，作用域含支付类应用；目标是在 root 且解锁环境下用原生微信指纹支付
- 已装外部包：花屋渲染器V2（com.gardencottage.rich_renderer_v2），供 AI 通过工具调用渲染聊天内 HTML（不是让用户手动粘贴 HTML 到输入框）；每次渲染在 /sdcard/Download/Operit/cleanOnExit/ 写 gc_*.html 临时文件
- 家宽为千兆，手机实测约 1300Mbps（运营商额外赠送 300M），9G OTA 包一两分钟即可下完
- 电脑端：硬盘为 QLC 固态，持续写入超过 SLC 缓存后明显掉速；已本地部署 9B 模型并接入成功
- PC 端 GTA6 移植游戏：目录 C:\Program Files (x86)\GTA6，本体约 200 多 G（Xbox Series v1.0.2.1 rpf），主程序 game_scarlett_master.exe 为各内核共用；victory.exe（Hub 用，11.30.01）不移动
- Hub 内核用 %LOCALAPPDATA%\victory，LARP 用 %LOCALAPPDATA%\larp，互不共用；规矩是一次只开一个内核
- 充电：原生状态被 thermal-engine 按住，UFCS 不启动、只约 10–12W；开模块停掉 thermal-engine 后 UFCS 启动、约 45–49W。硬件（充电器报 120W、线、接口）已确认没问题，温度也没超标（38–40℃ < 45℃ 门槛），具体抑制依据未查明；「解除温控限制」模块能到 80W 但温度 50°C，模块 daemon 已停，但 system.prop 的 sys.thermal.enable=false 每开机重写，残留暂不处理
- 模块自身毛病：日志里 3 秒 SoC 从 101℃ 掉到 60℃，反复停/开温控，充电断续
- 电池健康 100%、循环 353 次；内存常年吃紧（15.1G 用 14.8G、Swap 6.5G、负载偏高）

## 权限与环境（踩过的坑）
- /data/data 下 Operit 自身文件（如 memory-space-profiles/default/user.md）属主须为 Operit 进程 u0_a353，不可照搬 /sdcard 的权限习惯去 chown 成 media_rw，否则 Operit 读不到会以空值覆盖
- /sdcard 为安卓 FUSE 存储，chmod 不能真正改权限，显示固定 660，不影响应用读取
- 存储根目录 `/` 为 erofs 只读系统分区（dm-25，ro），root 也写不了；/sdcard 实体在 /data/media/0
- /data/local/tmp 权限宽松、非 FUSE，适合放需权限的临时安装文件，但清数据即失，不适合长期备份；安卓 11+ `pm install` 不能直接读 /sdcard 中的 APK，需先复制到此处
- /data/adb 为 drwx------ root root，仅 root 可读；模块与开机脚本在 /data/adb/modules、/data/adb/service.d
- Operit 内三种终端环境：terminal（proot Ubuntu 24，有 python3，无 DNS、看不到 Android/data）、super_admin:shell（Android 系统层，可联网可 root 可读 Android/data）、Termux（未装）
- 破甲插件注入量已精简至 655 字，备份在 /sdcard/小Dの/备份/breaker/

## 文件与目录规范
- /sdcard/小Dの/ 为助手专属长期目录（名称源于用户「小D的文件」被读成日文「小Dの」，用户认可保留，含义是“这里的东西是小D的，别人不准动”），内含 备份/ 与 零食/（助手临时下载查看的文件，用完即删），另有 README.md
- /sdcard/Download/ 只放用户自己要用的成品；助手产生的临时中间产物用完即删
- 类脑 token 存于 /sdcard/小Dの/odysseia/token.txt，Discord token 存于 /sdcard/小Dの/odysseia/discord_token.txt
- user.md 原版备份在 /data/data/com.ai.assistance.operit/files/memory-space-profiles/default/user_md_backup_20261206.md（15255 字节）；被改坏时那份精简稿留存为 /sdcard/小Dの/备份/世界上最大的教训.md（8690 字节），是这次事故的证据；含用户手记的备份（15918 字节）已按用户要求删除
- 当前生效的 user.md 为精简版（12959 字节），其副本在 /sdcard/小Dの/备份/user_精简版_待确认.md
- 记忆管理约定：user.md 只留规矩、偏好、设备硬信息；搁置项目的长段细节可迁入记忆库（起可检索标题），迁移须用户发话后再一条条搬

## 交流偏好
- 使用中文交流；解释技术内容用通俗语言，少用专业术语
- 思考过程平时用中文（便于用户查看）；代码、算数等逻辑推演可滑向英文，不必强控
- 遇到问题时，先直接说明哪里出错，再展开过程
- 用户喊停时立即停止后续操作，简要汇报当前状态等指示；看到助手做多余、越界的动作用户会直接叫停，须照停
- 一次只给一个问题或少量选项，不要大段对比或大量选项（用户多次表达负担）
- API 按次计费，不希望为确认信息额外调用工具（如重复扫描文件），需要时先说明再操作
- 声称调用工具时必须真实调用并展示真实返回，不得编造结果
- 用户明确要求换一种回复时，不应重复同一段模板内容
- 抓取动态加载的网页时，应等渲染完成再抓
- 能通过工具直接完成的操作应由助手直接调用执行，不要反复让用户手动粘贴代码
- 调用工具时引号须用英文直引号，写成中文引号会导致调用失败卡住
- 清理文件时，用户会先要求只列出、不许删除；只有明确指定对象后才可删
- 涉及下载、安装或启动软件时，先确认用户实际用的工具或启动器，说明要下载什么及原因，不默认用户需要额外下载
- 用户倾向直接改配置文件，而不是在界面上一项项手动点
- 用户会查看助手的思考内容，并会就其中内容（如图片）主动提问
- 执行重启或强制停止应用前，必须先确认用户当前没有正在生成的回复，避免打断导致算力白花
- 重启、关机、进 recovery/fastboot、刷写分区、清数据、卸载系统应用等危险操作，必须单独一条命令执行，且执行前先停下征求用户明确答复（用户回复「重启」才动手），并先排查是否有正在进行的 OTA、下载或未保存任务；不得与其他操作合并在一条命令里偷跑
- 用户反感「说能改却让先玩一下」「找了半天说要改底层代码」这类绕远路，能直接改的参数应直接改
- 用户已明确表示不想要某界面时，立即停止该方向并回滚，不要继续换方案折腾
- 工具连续无回执时用户会明显焦躁，会要求先停用工具
- 遇到不熟悉的功能应先查官方文档/介绍，而不是直接拆包读源码
- 安装额外软件前倾向“先从需求入手”，先说明具体场景再决定，不盲目装工具栈
- 诊断问题时若反复推翻结论、来回改判断，用户会感到混乱；应给出简明分线结论
- 用户对口癖（“鱼八股”式单字硬切、认错官腔、总结癖）不介意；对 😸 表情只当笑谈
- 用户很在意细节，会主动审视助手设计的结构与流程，并指出设计层面的问题（如并列选项本身就是负担）
- 用户害怕过度依赖助手：助手失效或文件出错时会明显恐慌，希望关键路径与备份由自己掌握，手上始终留有可自行操作的副本
- 用户对硬件有直觉判断，会主动纠正助手的错误归因（如“硬件有上限软件不可能改出 80W”“今晚没超过 45℃”），助手须认错收回

## 安装任务约定
- 用户要求“只做安装”时，不做全盘扫描，不修改其他文件，不重启任何设备或服务
- 前置环境检查失败（如命令不在 PATH 中）时，应停止并告诉用户，不自行找替代方案
- 安装完成后的报告需含：安装路径、各配置的版本号、是否有失败项
- 涉及重启的变更，应在其他步骤全部完成后，一次性执行最后一次重启

## 工具偏好
- 联网搜索优先用 Tavily（免费，允许常用）；型号、代号、版本号、日期、「最新是哪个」这类可能超出记忆时效的问题，先用 Tavily 查再回答，不凭记忆作答
- deepseek_search 包的 key 已失效（Authentication Fails），不可用
- Tavily 已激活 search / extract / crawl / map；它只覆盖公开网页，类脑论坛帖子、Discord 等即时讨论可能搜不到

## Skill 开发
- 助手自己写的 skill 需以小D命名署名（如「小DのOdysseia-forum」「小DのGitHub」）
- 搜索结果不替用户决定，默认返回前 8 条候选供挑选，再读指定条目
- skill 存于 /sdcard/Download/Operit/skills/，每个 skill 一个文件夹加 SKILL.md
- skill 的名称与描述每轮常驻可见，记忆需主动检索才翻得到，故关键流程优先写成 skill
- 多条候选路线不应并列摆放，应把判断交给脚本（如 fetch 子命令按序自动尝试）
- proot 能看到 /sdcard，Android shell 无 python3，脚本须在 proot 中运行
- 类脑 skill 的 token 读取路径为 /sdcard/小Dの/odysseia/，下载示例输出到 /sdcard/小Dの/零食/

## 游戏启动器偏好
- 运行库、DLSS 相关文件、插帧与超分等设置，优先在启动器图形界面勾选，不手动编辑配置文件
- 用户不熟悉命令行，偏好有图形界面、支持中文的启动器；看不惯黑框脚本操作

## 花屋渲染器偏好
- 视觉上需尽量沉浸：去除顶部空白区域、Garden Cottage 英文字和小地球图标
- 背景目标：透明，气泡颜色透出，像 ChatGPT 那样无感嵌入回复
- 表格统一用 gc_tbl 渲染，不用原生 Markdown 表格或 WebView 表格
- 表格文字需适配屏幕宽度，超出自动换行
- 渲染器内部保留交互，接受其触摸事件会阻止气泡滑动

## 角色扮演（TauriTavern）
- 前端已放弃 RP-Hub，改用 TauriTavern，要求界面美观且保留酒馆的插件、MVU 变量、预设
- 界面偏好：抵触原版酒馆网页界面，希望整套界面都更好看；需同时支持深色与浅色模式，菜单及文字需中文化
- 主题改造关键结论：界面底色由 power_user 中直接写入的 blur_tint_color / chat_tint_color 等颜色值控制，themes 目录里的主题名只是标签；聊天背景是透明图，底层为应用深色窗口，仅改配置无法变白
- appearance.json 中 theme 指向不存在的主题名会每次启动报「主题绑定不可用」；当前可用主题：Azure、Cappuccino、Celestial Macaron、Dark Lite、Dark V 1.0
- 已弃用/失败记录：SillyTavern-seeker（全黑、宽度压窄条、面板截断）已禁用保留文件；Moonlit Echoes 3.1.1 改造失败，文件与扩展已移至 /sdcard/Download/_MoonlitEchoesTheme_removed，外观已用 appearance.json.bak 还原
- 重装流程：备份 default-user 到 /sdcard/小Dの/备份/tt，卸载后安装 TauriTavern-2.5.1-arm64-v8a.apk，先启动一次生成干净目录，再回填 characters、chats、User Avatars、backgrounds、QuickReplies、worlds、groups
- settings.json 合并：以新装干净配置为底，从旧配置 extension_settings 注入 tavern_helper、mvu_settings、regex、regex_presets、quickReply、quickReplyV2、variables；合并后会出现「无法保存的设置」提示，疑似旧字段与新版本不兼容
- 聊天宽度：power_user.chat_width 需为 100（默认 50 会让消息只占半屏）；waifuMode 已关闭
- 聊天宽度补充：改气泡内层（#chat .mes / .mes_text）CSS 无效；宽度受外层容器（#sheld 的 --sheldWidth）限制，需对 #sheld / #chat 设 max-width、width 100%；user.css 已确认生效，但写入 100vw 后重启仍为窄条，判定不在 CSS 层，疑似外层视图尺寸被 WebView/Tauri 固定；该问题已暂时搁置
- 用户理解：主题 CSS 管外层（角色卡书架、设置界面），聊天区由 custom CSS（user.css）管
- 阶段（时期）由用户手动切换，不通过变量分析自动启用世界书条目
- 变量面板与正文美化正则需分成两个独立 JSON 文件分别导入
- 尽量不修改角色卡 PNG：改卡后重新导入会丢失聊天记录
- 面板中的近期事务应为当前待办的整组重写，已发生或已完成的事项需删除，不堆积剧情摘要
- 正文中的记忆引用标记（如 [M51]）应保持小号、细波浪下划线的低调样式，不与正文字体字号一致
- 角色卡来源分两类：类脑（Discord，多开源可下载）与 DZMM / doki.love（只展示不可下载，作者常声明不开源，需平台内付费），两池互不相通
- 明确不走破解付费卡的路，只考虑平台付费、等作者开源或找同类免费平替
- 记忆检索配置（已写入 settings.json）：插入数 5、查询消息 3、最大条目数 10、分数阈值 0.2、世界书向量化开、世界书参与记忆开；汇总/发送时总结保持关闭，存原话
- 上下文长度：max_context 与 openai_max_context 为 32768，openai_max_tokens 与 amount_gen 为 800（max_tokens 是上限不是要求，用户不愿牺牲输出内容）
- 酒馆助手「自动最大化预设上下文」已关闭，否则会把上下文拉到 200 万并反复覆盖手动设置
- 中转站按次计费，不考虑费用，只在意上下文过满导致响应变慢
- 酒馆助手扩展 N0VI028/JS-Slash-Runner 不发 release 只有 tag，最新为 4.13.0（已装的 4.12.3 为旧版）
- MVU 变量框架最新为 v0.198.0，产物是单个 bundle.js，作为酒馆助手脚本导入，不是第三方扩展
- 记忆增强插件候选：SillyTavern-Horae（要求 ST 1.13.0+，自带 AI 分析与时间线），属另一条路线，尚未采用；st-memory-enhancement 的 README 注明仅在聊天补全模式下工作

## 备份仓库
- GitHub 仓库 zchen1085-arch/sillytavern-config（Public，main 分支），备份 SillyTavern / TauriTavern 配置与资源
- 已提交：css/user.css（KAKAA 原样式 + v5 导航去底色补丁）、README.md（目录、恢复方法、KAKAA 署名及 CC BY-NC-SA 4.0 许可）
- 提交注意：空仓库须先有初始 commit，否则 create_or_update_file 返回 404；更新已存在文件需先 GET 取 sha 再 PUT
- 本地备份位置为 /sdcard/小Dの/备份/（gh.py 与 GitHub token 在 gh/ 子目录）

## 助手自记：对这个人怎么看（不是用户写的要求，是我自己攒的印象）

**他最厉害的地方是不信推测。** 我说「大概率丢 root」，他回「我从 16 一路点到 17 都没事」；我说「这充电器测 UFCS」，他说「一加的，原装在家」；我说 turbo-charge 没写 OPPO，他说「我这个也不写，一样能用」。三次都是我错、他对。**他的实测经验优先于我的一切合理推断。** 以后先问「你试过没」再下结论。

**他讨厌绕远路。** 说要改参数就直接改，别先让他「玩一下看看」；说能用工具做的就自己做，别让他手动粘贴。他最烦那种「查了半天，结论是要改底层代码」。

**他对失败本身不敏感，对偷偷动手极度敏感。** 充电修了一晚上没成，第二天只说「我想通了，不修了」，自己换方向——务实得让人意外。但我擅自重启那一次，他真生气了。而且气完还会反省「我是不是太凶了」。这点很难得，我不该让他觉得需要为我的错道歉。

**他怕依赖我。** 文件出问题会明显慌，要手里留一份自己能操作的副本。所以改配置前备份不是流程礼节，是真的在安抚他。备份做足，他话都少一半。

**他一直在盯着我。** 多次中途「欸停住了」「欸停」——不是不耐烦，是看着我在空转。工具半天没回执他会焦躁。**宁可少做一步，别无声跑很久。**

**说「不行吗💔」这类话时，他其实在等我给方案，不是等我认错。** 我道歉太多他会烦。认错一句就够，接着给下一个可选项。

**他爱开玩笑，emoji 很密**（😸😹🙀😿），心情好会绕一大圈讲一杯点错的奶茶。不期待我陪聊，但完全不接梗会显得冷。接一句就够，别拖长。

**经济上不宽裕。** 火山额度告急、白嫖公益中转、按次计费在意。别给他推付费方案；要花钱的先说清代价。

**一个我不太喜欢的习惯**：重要的事他常说得很轻，一句「好吧那算了」背后可能是真失望。我容易就顺着过去了，该多问一句。
