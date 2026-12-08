---
name: ui-audit-redesign
description: >-
  Audit an existing desktop or web application's UI/code and produce a faithful 1:1
  interactive HTML audit & multi-page redesign prototype with non-overlapping dashed
  callout annotations and plain-language explanations. Trigger on requests in Chinese or
  English such as: 审查UI、修改UI、界面改版、精简按钮、重新设计界面、看看这个软件的界面怎么改、
  用UI改版Skill分析当前项目、或生成带批注的HTML改版原型 (audit UI, redesign interface,
  simplify buttons, annotated HTML prototype).
---

# UI Audit & Multi-Page Redesign Skill

> **Current Skill Version**: `v1.2.8`

## Ironclad Rules (铁律 — 严禁违背)

1. **先原型后代码**：在用户明确拍板改版方案并要求开发之前，**严禁修改产品的任何真实源码**。
2. **原版与改版界面零文字污染（纯净还原铁律）**：
   - 无论是 `mode: "audit"`（原版）还是 `mode: "redesign"`（改版后），**界面本体（`.app-shell`）和右键菜单卡片（`.ctx-menu-card`）内部一律只呈现真实软件本身的样子**，**严禁**往界面或右键菜单里面塞入任何彩色说明文字、触发提示（如“触发：xxx右键”）、状态后缀（如“（隐藏）”“（已删）”“（建议补充）”）或解释性段落！
   - 所有的解释、修改理由、触发方式、增删说明，**全部只能通过外侧虚线批注卡片（`#hover-callout`）在界面外侧空白处连线展示**（控件和右键卡片边缘只放一个小角标/外框用于悬停或点击出虚线卡片），绝不污染产品原图，保证你看到的原版和改版界面就是 100% 真实的成品长相。
3. **改版即最终落地蓝图（所见即所得）**：`mode: "redesign"` 必须完整渲染改版后的全部页面（禁止只画局部修改或占位图）；后续真正改代码时，**必须 1:1 严格按改版原型落地**。
4. **顶栏布局与固定同宽高（顶栏随页面自然滚动，不冻结）**：
   - 顶栏**不要**使用 `sticky` 冻结吸顶，随页面自然滚动：**第一排**左侧放产品大标题+版本号+简介，**右上角**放 5 类审查图例；**第二排**左侧放「查看改版后的样式」/「返回原版样式」按钮 + 页面标签（图例绝不和按钮混在同一排）。
   - 所有页面（原版与改版后）必须使用**完全相同的固定宽高与外边距**（`w-[1000px] h-[720px] xl:mx-[320px] flex flex-col`），切页/切模式绝不跳变。
   - 点击「查看改版后的样式」时，通过 `data-key` **停留在当前正在看的对应页面**，不要跳回首页。
5. **右键菜单与弹窗绝不独立成页（必须在软件窗口正下方用实线直连展示）**：
   - **右键菜单**严禁建「右键」或「弹窗与右键」独立标签页，也不要硬塞进 `.app-shell` 内部挤压主界面。
   - **必须使用模板的 `.below-ctx-dock` + `#solid-ctx-svg` 实线直连方案**：每一页自己的 `.below-ctx-dock` 右键菜单展示区**必须放在该页 `<section data-page="...">` 内部，且严格排在 `.app-shell` 的正下方（后面）**，同时加上 `data-dock-for="<page-id>"` 属性，并在生成后**校验每个 `<section data-page>` 内 `<div>` 与 `</div>` 数量完全相等**（多出一个 `</div>` 会导致浏览器提前闭合 `<section>`，把 `.below-ctx-dock` 踢到下一页顶部！）。把该页所有右键菜单以**竖排真实菜单卡片（`.ctx-menu-card`）**形式并排展示，并用**彩色实线（`data-ctx-target` + `data-ctx-color`）**从软件窗口内对应的控件/区域直连到下方对应的右键菜单卡片（仅通过右上角「隐藏/显示全部实线」按钮批量开关，且**点击单张 `.ctx-menu-card` 卡片可单独切换显示/隐藏该卡片的那一条实线**；不要给外框 `.below-ctx-dock` 空白处绑点击事件）。
   - **右键菜单展示效果必须与实际产品完全一致（铁律）**：`.ctx-menu-card` 内部**只允许放真实的右键菜单项、真实快捷键（如 `Ctrl+C`）与真实分割线**，保持软件实际弹出时的真实配色与排版，**绝不往卡片里面写彩色标题、“触发：xxx”或“隐藏/新增”等批注字**；对右键菜单的解释全部通过给 `.ctx-menu-card` 挂 `data-note` 连出外侧虚线卡片来说明，同时支持在软件列表行上右键真弹出。
   - **弹窗**（确认框、详情框等）应通过点击其父页面上的触发按钮以页内模态弹窗形式打开，不占用独立顶栏标签页。
6. **外侧空白区批注 + 改版角标 + 大白话**：无论在原版还是改版视图，所有有改动/保留/删减/收进设置/新增的控件旁**都必须画对应颜色的角标**；批注卡片必须为**不透明底色**，停靠在界面左右外侧空白区；SVG 虚线从控件上下缝隙绕出，绝不遮挡按钮；悬停预览、单击固定（切到改版样式后点任意角标即可看清这里究竟改了哪）；全程使用**大白话**（无技术黑话）。
7. **所有可点下拉列表与日期选择器必须在“每一个页面”都真实可点开**：
   - 界面上**所有页面（不只是第 1 页）**的下拉框、筛选框（模型、设备、语言、作品类型、排序、发布时间、时长等）都必须使用 `.mock-dropdown`，且把 `.mock-dropdown-menu` 直接放进该 `.mock-dropdown` 内部（**严禁跨页面复用同一个 `id` 导致第 2/3/4 页点不开！**）；父容器不要用 `overflow-hidden` 裁掉弹出的下拉框。
   - **日期选择框（如开始日期、截止日期）**：必须使用真实可点开的 `<input type="date">`（或带日历/常用日期选项的 `.mock-dropdown`），确保点击就能弹出日期选择，绝不画成点不动的死文本框。
8. **固定入口 `index.html` + 刷新即看新版 + 逢 10 归档**：
   - 从 `V1.0.0` 起直接生成在 `<目标项目根目录>\ui-audit\`（无项目目录时用 `<artifactDir>\ui-audit\`）。
   - **固定浏览器入口 `index.html`**：每次生成或升级版本（如 `<project>_ui_V1.0.1.html`），**必须同时把最新版完整内容同步写入同一目录下的 `index.html`**。用户只需在浏览器打开一次 `index.html`，以后每次升级**直接按 F5 刷新浏览器即可看到最新版**，无需再去文件夹重新点开新文件。
   - 每次修改递增 `V1.0.1`…`V1.0.9`，第 10 次进位 `V1.1.0` 并把前 10 个历史/过渡文件全部移入 `Temp\`（`index.html` 始终留在主目录并保持最新）。每次回复必须写出电脑上的**完整绝对路径**（含 `index.html` 路径）。

---

## Workflow

1. **Inspect Real Source Code**: Read the actual UI files and backend handlers/routes; inventory all pages, tabs, modals, and context menus.
2. **Load Template**: Read `assets/audit-shell-template.html` (relative to this skill directory) and reuse its sticky header, `.app-shell`, SVG callout routing, and context-menu scripts.
3. **Build Unified HTML Prototype (`audit` + `redesign`)**:
   - Wire all page navigation buttons with `data-goto="<page-id>"` for real single-click jumps.
   - Annotate every notable element and layout region using the 5 categories and Rules A–G below.
   - Save both `<project_root>\ui-audit\<project>_ui_V1.0.0.html` AND `<project_root>\ui-audit\index.html` (identical content), and present the exact local path to `index.html`.
4. **Iterate Until Approved**:
   - Apply user feedback by generating the next version (`V1.0.1`, etc.; carry over to `V1.1.0` + archive to `Temp/` every 10 versions) **and overwriting `index.html` with the latest content** so the user only needs to refresh their browser.
   - Only edit real product source code and rebuild binaries once the user explicitly approves the redesign prototype.

---

## Five-Category Annotation & Layout Rules (A–G)

Classify every control, layout region, and missing capability into:
`keep` (**必须保留** · 绿) | `delete` (**建议删除** · 红虚线) | `modify` (**建议修改** · 橙) | `move` (**收进设置页** · 蓝) | `add` (**新增补充** · 紫)

- **Rule A — 关联就近**：操作哪个区域的按钮就必须放在哪个区域旁边（表格操作放表格工具栏，不放输入框旁）。
- **Rule B — 空缺与失衡**：必须揪出明显大片空白洞或一边挤成一团一边空着半边的布局，给出重排方案。
- **Rule C — 防误触隔离**：删除/清空等危险按钮绝不紧挨导出/下载等高频正向按钮。
- **Rule D — 不往输入框里硬塞按钮**：粘贴/清空等按钮放到框外独立位置，不压文本框内容。
- **Rule E — 主次分明**：同一逻辑区域最多只留一个主色强按钮，其余用普通样式。
- **Rule F — 收敛到全局设置页**：
  - 低频/一次性偏好（默认模型、设备、语言、保存路径、默认采集策略、包含子文件夹、开机自启动、账号/Cookie、热词目录、缓存清理）收进 `设置页`；高频动作与单次临时开关留在工作区。
  - **禁止重复加设置按钮与冗余胶囊**：若侧边栏/顶栏已有「软件设置」入口，**严禁**再在工具栏加第二个设置按钮；移进设置页的选项从工具栏彻底删干净，不留“默认：xxx”只读胶囊占位置。
- **Rule G — 右键菜单收纳**：将针对单条数据的操作（下载单项、复制链接、打开目录、重做/移除单项）收进列表右键菜单，在所属列表页下方实线连接展示 + 支持真右键弹出预览。
