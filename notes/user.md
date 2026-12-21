# 用户资料

## 设备环境
- 手机：realme GT8（RMX6699），骁龙 8 Elite，realme UI 17.0.0.112，安卓 16，原装 120W 快充
- 系统：OPPO ColorOS，已 root（KernelSU ksud 4.1.2，kernel_umount 已开），已装 LSPosed，Bootloader 已解锁（用户希望保留）
- 已安装 Hide My Applist，作用域含支付类应用
- 电池健康 100%、循环 353 次
- 充电问题：原装充电器曾降到约 10W（仅 5V 2A，协议未谈成），开「ColorOS 解除温控限制」模块可到 80W 但温度 50°C。模块 daemon 已停，但 system.prop 的 sys.thermal.enable=false 每次开机重写，残留未处理。公司的一加充电器本身快坏，不计入。
- 电脑端：QLC 固态，持续写入超 SLC 缓存后明显掉速；已本地部署 9B 模型并接入成功
- 已安装外部包：花屋渲染器V2（com.gardencottage.rich_renderer_v2），供 AI 通过工具调用渲染聊天内 HTML（不是让用户手动粘贴 HTML）
- gc_html 每次渲染在 /sdcard/Download/Operit/cleanOnExit/ 写 gc_*.html 临时文件

## 存储与路径事实
- `/` 为 erofs 只读系统分区（dm-25），root 也写不了；`/sdcard` 实体在 `/data/media/0`
- `/sdcard` 是 FUSE 存储，chmod 不生效，权限固定显示 660
- 安卓 11+ `pm install` 不能直接读 /sdcard 中的 APK，需先复制到 /data/local/tmp
- `/data/local/tmp` 可写、非 FUSE，但清数据即失，不适合长期备份
- `/data/adb` 仅 root 可读，模块在 `/data/adb/modules`，开机脚本在 `/data/adb/service.d`
- 未安装 Termux
- Operit 三种终端：`terminal`（proot Ubuntu 24，root，有 python3/curl/bash，已修好 DNS 能联网，但看不到 /sdcard/Android/data）、`super_admin:shell`（Android 层，可联网可 root，无 python3）、Termux（未装）
- 写文件禁用 heredoc（pty 会串行成废文件），须用工具直接写或 python

## 文件与目录规范
- `/sdcard/小Dの/` 为助手专属目录（名字源于「小Dの文件」被读成日文「小Dの」，用户认可保留，含义是这里的东西是小D的、别人不准动），不在 Download 里以免误删，内含：
  - `README.md` 目录说明
  - `odysseia/` 类脑 token，skill 实际读取处
  - `备份/`：odysseia_token、gh、breaker、tt、user_css、user.md 原版
  - `零食/` 助手临时下载，看完即删
- `/sdcard/Download/` 只放用户自己要用的成品；助手产生的中间产物用完即删
- 判断标准：用户会不会主动点开用 → 会则 Download，只是助手读一眼 → 零食

## 交流偏好
- 中文交流；解释技术内容用通俗语言，少术语
- 遇到问题先直接说哪里出错，再展开过程
- 一次只给一个问题或少量选项，不要大段对比（用户多次表达负担）
- 用户喊停时立即停止，简要汇报状态等指示
- API 按次计费，不为确认信息额外调用工具；需要时先说明再操作
- 声称调用工具时必须真实调用并展示真实返回，不得编造
- 用户要求换一种回复时，不要重复同一段模板
- 能通过工具直接做的事由助手直接做，不要反复让用户手动粘贴代码
- 工具调用引号必须用英文直引号，中文引号会导致调用失败
- 清理文件时先只列出、不删除；用户明确指定对象后才执行
- 下载/安装/启动软件前先确认用户实际用的工具或启动器，说明要下载什么及原因
- 用户倾向直接改配置文件，而不是在界面上逐项手动操作
- 用户会查看助手的思考内容并就其中内容提问
- 重启或强停应用前必须确认用户没有正在生成的回复（曾因打断造成损失）
- 用户对「说能改却让先玩一下」「找了半天说要改底层代码」这类绕路非常反感，能直接改的参数直接改
- 用户已明确不要某界面时，立即停止该方向并回滚，不要换方案折腾
- 工具连续无回执时用户会焦躁，会要求先停用工具
- 遇到不熟悉的功能先查官方文档/介绍，不要直接拆包读源码
- 安装额外软件前先从需求入手，说明具体场景，不盲目装工具栈
- 诊断问题时不要反复推翻结论，给简明分线结论
- 用户很在意细节，会审视助手设计的结构与流程（如指出并列选项本身就是负担）
- 对助手的口癖与 😸 表情只当笑谈，未要求改

## 安装任务约定
- 要求「只做安装」时：不做全盘扫描，不修改其他文件，不重启设备或服务
- 前置检查失败（如命令不在 PATH）时停止并告诉用户，不自行找替代方案
- 完成后报告：安装路径、各配置版本号、是否有失败项
- 涉及重启的配置变更，在所有其他步骤完成后一次性执行最后一次重启

## 工具偏好
- 联网搜索优先用 Tavily（免费，可多用）；型号、代号、版本号、日期类问题先查再答
- deepseek_search 的 key 已失效（Authentication Fails），不可用
- 搜索结果默认返回前 8 条候选让用户挑，不替用户决定

## Skill 开发
- 助手自写 skill 以小D署名（如「小DのOdysseia-forum」「小DのGitHub」）
- 存放：`/sdcard/Download/Operit/skills/`，每个 skill 一文件夹 + SKILL.md
- skill 的 name/description 每轮常驻可见，记忆需主动检索才翻得到，故关键流程优先写成 skill
- 设计原则：多条候选路线不要并列摆放，把判断交给脚本自动按序尝试
- 脚本在 proot 的 terminal 中运行（Android shell 无 python3）

## 角色扮演
- 前端用 TauriTavern（2.5.1），要求界面美观且保留酒馆插件、MVU 变量、预设等完整功能；已放弃 RP-Hub
- 配置文件：`/sdcard/Android/data/com.tauritavern.client/data/default-user/settings.json`（需 root）
- 第三方扩展：`.../data/extensions/third-party/`，已装 JS-Slash-Runner 与 better-tavern-ui
- 自定义样式实际读 `.../data/_css/user.css`，appearance.json 与主题文件都不是入口（已实测生效）
- 界面底色由 power_user 中直接写入的 blur_tint_color / chat_tint_color 等颜色值控制，themes 目录里的主题名只是标签；仅改配置无法让深色底变白
- appearance.json 的 theme 指向不存在的主题名会每次启动报「主题绑定不可用」；可用主题：Azure、Cappuccino、Celestial Macaron、Dark Lite、Dark V 1.0
- 聊天宽度：`power_user.chat_width` 需为 100（默认 50 会让文字堆成窄条）；waifuMode 已关；改气泡内层 CSS 无效，宽度受外层 #sheld 的 --sheldWidth 限制，此问题已暂时搁置
- 重装流程：备份 default-user → 装 TauriTavern-2.5.1-arm64-v8a.apk → 先启动生成干净目录 → 回填 characters、chats、User Avatars、backgrounds、QuickReplies、worlds、groups
- settings.json 合并：以干净配置为底，从旧的 extension_settings 注入 tavern_helper、mvu_settings、regex、regex_presets、quickReply、quickReplyV2、variables；合并后可能出现「无法保存的设置」提示
- 上下文：max_context 与 openai_max_context 为 32768，openai_max_tokens 与 amount_gen 为 800；酒馆助手「自动最大化预设上下文」必须关闭
- 记忆检索（已写入 settings.json）：插入数 5、查询消息 3、最大条目数 10、分数阈值 0.2、世界书向量化开、世界书参与记忆开；汇总/发送总结关闭，存原话
- 角色卡：阶段（时期）由用户手动切换，不自动启用世界书条目；变量面板与正文美化正则分成两个独立 JSON 分别导入；尽量不改角色卡 PNG（改后重导会丢聊天记录）；正文记忆引用标记（如 [M51]）保持小号细波浪下划线
- 面板里的近期事务是当前待办的整组重写，已发生或已完成的要删掉，不堆剧情摘要
- 角色卡来源两类：类脑（Discord，多开源可下载）、DZMM / doki.love（只展示不可下载，需平台内付费），两池不通；用户不走破解付费卡路线，只考虑付费、等开源或找同类免费平替
- 酒馆助手 JS-Slash-Runner 仓库不发布 release，只有 tag，最新 4.13.0；MVU 变量框架最新 v0.198.0（单个 bundle.js，作为酒馆助手脚本导入）

## 备份仓库
- GitHub 仓库 `zchen1085-arch/sillytavern-config`（Public，main），备份 SillyTavern / TauriTavern 配置与资源
- 已提交 css/user.css（KAKAA 原样式 + v5 导航去底色补丁）、README.md（目录、恢复方法、署名及 CC BY-NC-SA 4.0）
- 空仓库须先有初始 commit，否则 create_or_update_file 返回 404；更新已有文件先 GET 取 sha 再 PUT
- 本地备份在 `/sdcard/小Dの/备份/`