# Adria

**简体中文** · [English](README.en.md)

> 轻若无物，自有风格。

Adria 是由 **Adrian** 开发、**Adrian Studio** 出品的原生 Android 浏览器。名字源自 Adrian 与亚得里亚海。

它以 Material You 设计和莫奈壁纸动态取色为核心，把日常浏览需要的功能收进简洁、克制的界面里：底部工具栏与网格标签总览、广告拦截、无痕浏览、阅读模式、内建下载器、离线词典、用户脚本，以及可自由定制的图标与名字。

## 下载

推荐下载最新版：

- [下载 Adria 最新版](https://github.com/boxuanyang6-ux/adria-config/releases/latest)
- [查看全部历史版本](https://github.com/boxuanyang6-ux/adria-config/releases)

| 版本 | 说明 |
| --- | --- |
| [1.82.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.82.0) | 设置搜索精修：搜索框下新增汇总行，未搜索报总项数与分组数、搜索报命中项数与分组数并由读屏播报，清除按钮只在搜索时出现且点按恢复全部设置并回焦点；修复输入时搜索框被误判为分组标题而隐藏；多个关键词逐个命中、分组名与行文案组合匹配，下载速度、限速、保存位置、通知权限等常用词可找到对应设置；无结果空状态说明可清除搜索，清除恢复时新出现的行短淡入 |
| [1.81.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.81.0) | 定制菜单精修：点按显示或隐藏改为原地翻转，不再整格重建丢焦点，状态短动画过渡；每个磁贴读屏报第几个共几个与显示状态，全部隐藏时汇总明说主菜单将只显示工具箱与设置；重置按钮报当前已显示与已隐藏数、已是默认顺序与显示时真禁用变淡，确认说明报当前计数；首次打开前排磁贴错峰入场，拖放后不重播且焦点落回落点 |
| [1.80.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.80.0) | 主页自定义页精修：顶部当前主页汇总一次报清模式、背景、元素已显示数、快捷入口数与自定义网址状态，已设置自定义网址时元素组明说内置元素暂不显示，快捷入口行读屏报第几个共几个、删除可在提示条撤销、删光后有空状态说明，自定义文字为空显示未设置，添加与恢复默认行报当前条数，模式与背景行报点按切换 |
| [1.79.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.79.0) | 应用身份页精修：顶部当前身份汇总一次报清显示名字、预置图标与自定义图片状态，选中图标行恢复色块底色、图标行报第几款与点按切换、点当前款有提示，自定义图片预览行点按即可选图，未选图片时创建桌面快捷方式真禁用变淡，选图后可移除图片 |
| [1.78.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.78.0) | 广告规则页精修：自定义规则分区标题可聚焦读屏作标题，列表报总数与隐藏元素、拦截域名条数、搜索报命中数，内置规则条数千分位分组，搜索不重播入场、显示更多只新行入场且触控不小于 48dp，规则行点按复制、长按打开复制与删除菜单、删除可在提示条撤销，在线更新进行中如实显示且连点不重复触发 |
| [1.77.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.77.0) | 导入预览精修：汇总只报有数据的类别且数字千分位分组、设置单独成行、无可导入数据时明说，开关整行可聚焦一次报清名称说明与开关状态、子文字不重复读，标签页处理方式标题读屏作标题、三项单选报选中状态且触控不小于 56dp，导入按钮报当前勾选类别与条数、全部关掉或标签页选不导入时真禁用变淡，取消与导入小屏大字体纵排、选项区高度随屏高、初始焦点落可用主操作 |
| [1.76.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.76.0) | 脚本页精修：自定义脚本分区标题可聚焦读屏作标题，列表报总数与已开启数、搜索报命中数，每行副标题带代码字符与行数，搜索不重播入场、显示更多只新行入场，添加与导入小屏大字体纵排，编辑器字段有读屏标签、代码规模实时更新、保存报规模、空字段自动聚焦 |
| [1.75.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.75.0) | 资源与日志页精修：分区标题可聚焦读屏作标题，资源报条数与搜索命中、日志报总条数与已显示条数，空资源统一空状态，搜索不重播入场、显示更多只新行入场，资源类型中文显示且行长按打开菜单，空日志复制清空真禁用并报条数、小屏大字体按钮纵排 |
| [1.74.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.74.0) | 源码页精修：页面标题、域名、字符数与行数排在源码上方且数字千分位分组可聚焦一次报清，还没有源码时给出说明不再空白卡加可点的复制，页面较大截断时标明只显示并复制前 300,000 字符且提示可聚焦，复制按钮读屏报字符数，正文行距放宽并错峰入场 |
| [1.73.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.73.0) | 离线页面精修：列表顶部报条数与总占用、搜索报命中数，副标题改为域名与大小（大文件显示 MB、长网址不挤掉大小日期），删除可在提示条撤销且文件延迟删除，搜索不重播整列入场、显示更多只新行入场，长按打开/复制网址/删除菜单，缺失行变淡标明、删除描述报条目名 |
| [1.72.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.72.0) | 二维码面板精修：当前页二维码按屏宽放大、横屏按屏高收，码图域名完整网址与无痕警告可聚焦读屏，网址超长报实际字节数与上限，图片识别有进度提示、结果分网址与文本并报字数、打开动作随类型 |
| [1.71.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.71.0) | 文章工具精修：朗读面板新增句进度与当前句、暂停有状态、播完可重播、小屏按钮自动堆叠、语速显示去多余小数、单句出错自动跳句，AI 摘要页空内容有空状态、标题封顶两行作无障碍标题、关键句报位置逐条入场 |
| [1.70.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.70.0) | 云端推荐与关于页精修：推荐格子读屏报出来源、行数多时入场不再久等，关于页开发者卡整卡一次报清、功能格子与品牌图标子元素不重复读，版本药丸报当前版本、简介与工作室药丸可聚焦，小屏卡片内边距收紧、工作室名不挤开发者名 |
| [1.69.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.69.0) | 站点面板细节精修：本站开关连点状态与落盘不再脱节，面板分组标题读屏作标题、每行一次报清不重复读，安全连接报证书有效期、不安全连接说清未加密后果，无 Cookie 不再标红、有 Cookie 报数量与点按清除，定位与摄像头麦克风图标区分 |
| [1.68.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.68.0) | 工具箱内页精修：广告拦截与有图模式原地切换不关弹层、状态当场翻转可连点，横屏大屏列数按弹层实际宽磁贴不挤窄，当前网页卡片与分组标题读屏一次报清、子文字不重复读，自定义广告规则行补导航箭头 |
| [1.67.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.67.0) | 更新弹窗与云端社媒区精修：弹窗报清当前到新版本、安装包大小与下载域名、重要更新有提示，小屏长文案按钮整宽堆叠，下载加进度条（未知大小滑动指示不误显 0%、百分比读屏播报、校验满格），社媒标题可聚焦读屏作标题、图标加载失败保留字形占位、远程图标淡入 |
| [1.66.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.66.0) | 主页横幅与公告卡精修：横幅横屏大屏封顶居中与页眉资讯左缘对齐，长标题正文截断不顶出搜索框、小屏配图收小给文字留宽，横幅与公告整卡可聚焦读屏一次报清标题正文与链接，关闭按钮可聚焦，横幅入场与主页次序一致 |
| [1.65.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.65.0) | 设置子页行精修：开关与选择值整行合并读屏并报状态子文字不重复读，选择值小屏收窄不挤标签，背景色块换行不溢出、壁纸与定制菜单列数随宽度、选中带对勾，快捷图标脚本行可聚焦长文案截断，规则信息行不再假装可点 |
| [1.64.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.64.0) | 主页最近与推荐区精修：快捷推荐最近分区横屏大屏封顶居中与页眉资讯左缘对齐，分区标题可聚焦读屏作标题，推荐格子最小高统一且读屏报名称与域名，最近行整行可聚焦描述合并标题网址与时间、长按有触感 |
| [1.63.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.63.0) | 搜索建议面板精修：每条建议带来源图标、来源与网址同行标题不被胶囊挤压，网络建议只报搜索引擎不显示整条搜索网址，填充按文案量宽且读屏报出填充词，低高横屏只留 2–3 行不顶出键盘，逐字刷新保留焦点、无结果退出有动画 |
| [1.62.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.62.0) | 空状态精修：书签历史下载离线资源脚本规则等空页面统一标题加说明、整块可聚焦读屏一次报清、长文案截断有上限，小屏与低高横屏内边距收紧，搜索无结果与还没有内容分开说明 |
| [1.61.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.61.0) | 主页时钟与问候区精修：横屏大屏问候时钟与自定义文字封顶居中不拉满、云端长标题与长自定义文字两行省略不顶出搜索框，极简模式不再重复品牌名，时钟按分钟自动刷新，问候语可聚焦读屏作标题 |
| [1.60.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.60.0) | 覆盖页页眉精修：书签历史下载等页面横屏大屏内容封顶居中不拉满、页眉标题单行省略且读屏作页面标题，页内搜索框聚焦主色描边、键盘搜索键收键盘不丢查询，关于页返回与标题可聚焦 |
| [1.59.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.59.0) | 主页资讯卡片精修：横屏大屏栏目封顶居中不拉满、来源小胶囊与时间分层，条目可聚焦读屏报标题摘要来源与时间，刷新中按钮真禁用，无缓存空状态保留重试 |
| [1.58.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.58.0) | 对话框与提示精修：长文案卡内滚动低高横屏按钮不顶出、长按钮小屏纵排、危险按钮圆角前景统一，输入框焦点描边与键盘下一步/完成，提示条封顶居中动作色对比补齐且重开不误关，底部弹层读屏名称补齐 |
| [1.57.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.57.0) | 页内查找栏精修：与底栏同宽封顶居中横屏大屏不拉满，计数等宽不跳动、无结果标红且上下按钮真禁用，键盘搜索键跳下一个，读屏报第几个共几个，关闭动画中重开不误关 |
| [1.56.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.56.0) | 菜单与站点面板精修：底部弹层横屏大屏封顶居中、菜单行最小高统一长文案两行，站点信息等说明行点按不误关弹窗、开关切换保留拦截数等说明，清除 Cookie 与不安全连接标红，菜单行可聚焦读屏报名称说明与开关状态 |
| [1.55.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.55.0) | 地址胶囊与底栏精修：底栏横屏大屏封顶居中、小屏按钮均分前进不挤菜单，禁用态真禁用、标签数读屏含总数，胶囊聚焦描边随展开加深，取消按文案量宽不裁切，动画中途半透明不误触 |
| [1.54.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.54.0) | 关于页精修：横屏大屏内容封顶居中不拉满，小屏功能与社媒格子两列标签不挤压，版本药丸 48dp 触控且窄屏纵排，格子可聚焦读屏读名称，分区标题与入场次序统一，简介与当前形态一致 |
| [1.53.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.53.0) | 标签总览卡片精修：横屏大屏 3–4 列卡片与缩略图不拉宽、手机保持双列，当前标签带「当前」标识与描边不只靠颜色，站点图标进圆形容器、卡片可聚焦读屏含当前/无痕/域名，站点组头显示数量，搜索无结果有说明，搜索与分组切换不重播入场 |
| [1.52.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.52.0) | 设置页分组与行层级精修：分组标题与行文字左缘对齐、连体圆角与卡片内缘同心，长标签/说明/当前值两行不单行截断，清除/移除等破坏性操作标红，设置行可聚焦带无障碍描述，横屏大屏内容封顶居中 |
| [1.51.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.51.0) | 主页快捷入口层级精修：快捷入口与云端推荐列数随宽度 3/4/5/6、分区标题间距统一且磁贴与标题左缘对齐、长标签两行、域名弱一档、磁贴可聚焦带无障碍描述、删光入口后说明指向设置-自定义主页、入场次序与版面一致 |
| [1.50.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.50.0) | 下载卡片精修：进度条/图标/状态文字按状态着色（失败一眼可见），总量未知显示滑动进度不像卡死，卡片显示来源站点，完成态操作按钮小屏横滑不裁切、删除标红，进度动画可打断不跳变 |
| [1.49.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.49.0) | 工具箱底部弹窗精修：开关磁贴显示开启状态（对勾徽标+描边+无障碍态，不只靠颜色），当前域名卡片层级，分组标题/磁贴/规则行左缘对齐；列数随宽度 3/4/5/6、长标签两行；规则行补图标与条数；修正应用内日志双语错位 |
| [1.48.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.48.0) | 阅读模式排版与组件统一：标题层级更清晰、正文行宽封顶 680dp 横屏不拉满，提取区分标题/引用/列表/代码/图注分层呈现；字号/行距/主题选项并入筛选片令牌（视觉 36dp、触控 48dp、8dp 圆角、选中对勾）；切换短淡化过渡保留阅读位置；提取失败显示说明与返回按钮 |
| [1.47.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.47.0) | 列表行与筛选片精修：书签、历史与下载行新增 40dp leading 容器，双行行高统一 72dp；筛选片视觉 36dp、触控 48dp、8dp 圆角，未选中描边、选中带对勾，横向条边缘渐隐且选中项滚入可见区；文件夹、排序与历史视图原地切换保留搜索与滚动，列表短淡化过渡；空状态统一标题加说明 |
| [1.46.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.46.0) | 界面与动画精修并补网页地址框：网页页底栏上方常驻地址胶囊显示当前网址、点按编辑前往；底栏均布减灰、总览与工具箱减灰、设置行高统一；按钮全圆角、对话框与弹窗圆角对齐 Material 3、开关补描边；前进按钮形变、推荐面板退出动画、列表错峰更克制；主页背景图缓存 |
| [1.45.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.45.0) | 导入导出数据完整性：合并导入保留书签文件夹，截断、重复条目与未来版本备份拒绝导入，重复导入只报真正新增，网址含 ## 的历史不误判规则，损坏设置不写入，恢复标签与规则有上限，单文件夹导出不带空设置，导出失败不留半成品 |
| [1.44.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.44.0) | 下载与更新可靠性：分段下载合并验长、异常保留分段可重试，长中文文件名按字节截断，跨域重定向不带原站 Cookie，408/429 自动重试；应用内更新校验期间取消生效、失败清理半成品、安装器取消不反复拉起、更新包只走 https 并校验大小 |
| [1.43.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.43.0) | 动效一致性精修：同页拨开关不再整页闪烁淡化，设置子页返回方向与进入对称，标签切换淡化收敛到中等时长档，弹层关闭与建议面板时长统一令牌；设置搜索新增更新、总览、网格、标签、推荐搜索等词 |
| [1.42.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.42.0) | 主页新增资讯栏目：少数派与 Solidot 公开摘要源 3–5 条干净文章，标题加一两句总结与来源时间，点击直达原文；打开主页拉最新、30 分钟内复用、可手动刷新，离线显示标明缓存，无痕不拉取；标准模式默认开启，极简模式可在自定义主页添加；必应热搜无合规公开方式故改用公开摘要源；清理旧标签条停用代码 |
| [1.41.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.41.0) | 底部标签条移除学 Chrome：底栏只剩工具栏，标签数打开双列网格总览（卡片带缩略图、当前高亮、顶部新建与搜索）；设置改为独立标签；修复搜索框展开超宽与收回不及时，展开放慢并与键盘同时上升；工具箱改小按钮；检查更新可直连 GitHub Releases |
| [1.40.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.40.0) | 搜索框只在新标签页并加大为大胶囊，展开与键盘绑定重做；推荐搜索默认开启（无痕不请求）；底部工具栏工具箱居中；主页默认极简；动效按 Material 3 Motion 重做 |
| [1.39.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.39.0) | 按钮触控区统一到 48dp，弹窗与批量入口按钮更好点；网站设定恢复默认、恢复默认名字、移除背景图片、清除主页网址与恢复官方配置源改为先确认、取消不执行；设置搜索新增问候语、自定义文字、并发、词典、版本等入口词 |
| [1.38.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.38.0) | 资源与日志页媒体资源可搜索并分批显示（首批 50 条），网络日志先显示最新 50 行、复制仍复制全部、清空先确认；定制菜单显示已显示/已隐藏数量且重置先确认；快捷入口不再重复添加相同网址，已有重复可一键清理 |
| [1.37.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.37.0) | 离线页面与自定义脚本可搜索并分批显示（条目较多时出现搜索框，首批 50 条，删除后保留搜索词）；自定义主页元素开关顺序与主页实际显示一致；设置搜索能按时钟、快捷入口、备份、改名等子页入口词找到对应设置 |
| [1.36.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.36.0) | 标签总览分批显示（首批 50 行，点显示更多继续，新建与清空等操作始终可见）；广告规则页可搜索自定义规则并分批显示，长规则表后段也能查找与删除；标准主页可添加日期时钟与自定义文字；关于页更新日志只保留版本药丸入口，格子改为检查更新 |
| [1.35.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.35.0) | 下载列表分批显示（首批 50 条，点显示更多继续）；标准主页云端推荐有了元素开关；导出数据补齐此前漏掉的设置项，导入壁纸模式不再被误改；设置搜索能按夜间、字体、壁纸等常用词找到对应设置；返回按钮触控区扩大到 48dp |
| [1.34.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.34.0) | 主页云端横幅与关于页公告长按打开菜单（新标签打开、复制、分享、加入主页快捷入口、关闭此条或关闭云端公告），横幅点开后不再重复显示；极简主页可添加云端推荐元素（默认关）；工具箱页面工具补齐页内查找、添加书签、分享与复制链接 |
| [1.33.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.33.0) | 主页云端推荐与关于页官方社媒格子长按打开菜单（新标签打开、复制、分享、加入主页快捷入口），推荐格子长按还可隐藏全部推荐（设置可恢复）；下载页以前的系统下载记录长按可复制、分享或删除此条记录（不删文件）；历史日期组头显示该组条数 |
| [1.32.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.32.0) | 主页快捷入口与最近浏览长按改为菜单（新标签打开、复制、分享、编辑/删除），与书签和历史长按一致；工具箱显示与阅读组补上阅读模式；设置里工具箱与定制菜单从数据组移到浏览组 |
| [1.31.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.31.0) | 标签总览按站点分组时长按组头可关闭该组或只保留该组（可撤销）；工具箱按页面工具/站点与隐私/显示与阅读分组，离线查词进入工具箱；书签与历史批量入口收成横向一行；下载页汇总与清理已结束记录合并为一行 |
| [1.30.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.30.0) | 最近关闭可整组重新打开：长按站点组头或日期组头可重开或删除该组，同站条目较多时按日期分组，也可一次重新打开全部最近关闭（清空前先确认）；历史页无搜索时可打开最近 20 条历史记录（同网址只开一个） |
| [1.29.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.29.0) | 下载清理已结束记录按当前状态筛选与搜索词一并计算，只清列表显示范围；历史按日期视图长按组头可整组打开或删除该组历史；书签页无筛选也可打开全部书签（同网址只开一个） |
| [1.28.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.28.0) | 历史按站点视图长按组头可整组打开该站点历史或删除该站点全部历史；长按未分组筛选片可整组打开或单独导出未分组书签；下载清理已结束记录合并为一个入口，按当前来源与类型筛选范围清理（不删文件） |
| [1.27.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.27.0) | 下载选中类型筛选后可整批清理该类型已结束记录（不删文件）；历史搜索结果可一次打开成标签页（同网址只开一个）；长按文件夹筛选片可打开该文件夹全部书签 |
| [1.26.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.26.0) | 书签/历史/最近关闭长按可复制标题，最近关闭分享带标题；下载选中来源筛选后可整批清理该来源已结束记录（不删文件）；总览搜索最近关闭可批量重新打开搜索结果 |
| [1.25.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.25.0) | 书签页可清理重复网址（保留最新一条），编辑网址撞重复会提示；下载页可按来源站点筛选；书签与历史分享带标题 |
| [1.24.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.24.0) | 下载长按菜单可打开来源页面；书签长按可编辑网址（可省略 https://）；长按文件夹筛选片可只导出该文件夹书签 |
| [1.23.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.23.0) | 下载卡片长按菜单（复制/分享链接、重新下载、复制文件名）；书签长按可编辑标题；最近关闭站点组头长按整组删除 |
| [1.22.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.22.0) | 标签总览长按标签或最近关闭记录打开菜单，最近关闭可单条删除；书签与历史长按菜单新增删除此条；下载页显示已完成数量与总占用 |
| [1.21.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.21.0) | 下载页可按最近下载、文件最大或名称排序并记忆；标签总览最近关闭较多时按站点分组；书签筛选或搜索结果可全部打开成标签页（最多 20 个） |
| [1.20.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.20.0) | 下载页新增类型筛选（图片/视频/音频/文档/安装包/压缩包，可与状态筛选叠加）与清理已结束记录（只删记录不删文件）；标签总览可按站点分组显示并记忆 |
| [1.19.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.19.0) | 历史记录新增按站点聚合视图（条数/最近时间、点按展开、长按删除该站点全部历史）；筛选或搜索时书签与历史可整批删除；长按标签关闭同站点其他标签页（可撤销） |
| [1.18.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.18.0) | 书签可按最近添加/名称/最早添加排序并记忆；筛选或搜索时整批移动到文件夹；历史长按删除该站点全部历史（子域名不受影响） |
| [1.17.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.17.0) | 书签文件夹可重命名与解散（长按筛选片，书签不删）；历史记录按今天/昨天/近 7 天/更早分组；清除数据移出工具箱，设置保留 |
| [1.16.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.16.0) | 书签新增文件夹：长按移动、按文件夹筛选、随导入导出保留；下载完成通知点按直接打开文件；通知未开启时说明影响并可前往开启 |
| [1.15.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.15.0) | 二维码图片识别抗渐变光照、阴影与噪点；标签总览一键关闭重复标签页；搜索建议接口失败自动暂停降级 |
| [1.14.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.14.0) | 二维码可从图片本地识别（不联网、不申请相机权限）；标签总览新增最近关闭列表，无痕不记录；资源嗅探与网络日志合并为一页 |
| [1.13.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.13.0) | 清除浏览数据按类别与时间范围选择；站点信息显示定位与摄像头/麦克风权限状态（默认拒绝）；自选下载目录授权失效提示；游戏模式并入全屏 |
| [1.12.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.12.0) | 底部输入框编辑状态机立即展开；下载可保存到自选目录；网络搜索建议开关默认关、无痕不发送；删除举报入口 |
| [1.11.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.11.0) | 重做删除标签动画；修复底部输入框随输入法展开并上移；阅读模式行距/主题记忆、进度与字数时长 |
| [1.10.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.10.0) | 当前页二维码本地生成并可保存图片；无痕隐私提示与超长网址降级；移除无法真正识别的扫码入口 |
| [1.9.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.9.0) | 设置页可搜索设置项；书签与历史较多时可页内搜索；删除重复的下载入口 |
| [1.8.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.8.0) | 下载页搜索与状态筛选；标签总览搜索；点锁图标查看站点信息与本站开关 |
| [1.7.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.7.0) | 地址栏本地建议已开标签、书签与历史；页面渲染进程被回收时自动恢复；触控区扩大到 48dp |
| [1.6.3](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.3) | 刷新图标采用选定的 Preview 3：圆弧连接下翼，箭尖朝左上 |
| [1.6.2](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.2) | 刷新图标改为逆时针圆形箭头；修复圆弧与箭头衔接变形 |
| [1.6.1](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.1) | 修复刷新与方向锁定图标的箭头衔接 |
| [1.6.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.6.0) | 名称统一为 Adria；自定义图标与名字；关于页重做；云端配置与应用内更新 |
| [1.5.0](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.5.0) | 内容版；广告规则库、壁纸、脚本库、离线词典与快捷入口图标 |
| [1.4.4](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.4.4) | 自定义主页、极简模式与地址栏位置 |
| [1.0.1](https://github.com/boxuanyang6-ux/adria-config/releases/tag/v1.0.1) | 早期版本；修复启动闪退 |

每个 Release 都附有 APK 对应的 SHA-256 校验文件，可用于确认下载文件完整无误。

## 功能

### 设计与个性化

- Material You 设计，支持莫奈壁纸动态取色与深色模式
- 中英双语界面，可跟随系统语言
- 标准主页与极简主页，可调整背景、快捷入口和显示元素
- 自定义应用内显示名称
- 4 款预置桌面图标，支持主题图标单色层
- 可使用任意图片和自定义名称创建桌面快捷方式
- 关于页波浪容器持续旋转，点击可变形

### 浏览

- 多标签页，支持拖动排序、总览与撤销关闭
- 底部标签栏，地址栏可放在底部或顶部
- 无痕模式、桌面模式、阅读模式与全屏模式
- 必应、百度、Google、DuckDuckGo 搜索引擎
- 书签、历史记录与最近浏览
- 页面内查找、网页字号、强制深色与无图模式
- 长按链接或图片进行复制、分享、下载等操作

### 工具

- 广告拦截，内置 EasyList 与 EasyList China 规则库
- 内建下载器，支持断点续传与多线程分段下载
- Via 历史、书签、标签和广告规则导入
- Adria 数据导出与恢复
- 用户脚本管理与内置脚本
- 离线词典
- 保存页面、查看源码、资源嗅探与网络日志
- 网页翻译、本地摘要与朗读
- 缓存大小显示、缓存上限与一键清理

### 云端内容与更新

Adria 1.6.0 起可读取本仓库发布的云端配置，用于显示：

- 官方社媒入口
- 公告与更新日志
- 主页标题、副标题与横幅
- 推荐入口与可选云端壁纸
- 新版本下载信息

应用内更新会校验 APK 的 SHA-256（配置提供时）、包名、版本号和签名证书。校验不通过的安装包会被拒绝。

云端配置只包含公开的展示内容与更新信息，不包含用户的浏览历史、书签、Cookie 或密码。

## 安装

- 系统要求：Android 8.0 或更高版本
- 包名：`com.bxdigital.browser`
- 从 GitHub Release 下载 APK 后直接安装
- 如果系统提示禁止安装未知应用，请在系统设置中允许当前文件管理器或浏览器安装应用
- 旧版本可直接覆盖安装，应用数据会保留

## 关于本仓库

本仓库用于发布 Adria 的安装包、版本记录和云端配置。

- `Releases`：Adria 各版本 APK 与 SHA-256 校验文件
- `adria-config.json`：Adria 读取的云端配置

云端配置公开可读，但只有仓库所有者可以修改。

## 已知限制

- Adria 基于系统 WebView，网页兼容性与渲染表现会受设备 WebView 版本影响
- 二维码功能目前支持手动输入内容，尚未内置摄像头扫码
- 受 WebView 限制，无痕标签与普通标签的 Cookie 无法完全隔离
- 部分桌面在切换预置图标后，需要从应用列表重新添加桌面图标

## 开发者

**Adrian**  
Adrian Studio

Adrian Studio · AI Friend Owen
