# AGENTS.md — OnePage 主题开发规范

本文件记录本仓库的发布规范与高频踩坑点，供 Agent 在开发/修改/发布时遵守。**修改前先读一遍，尤其发布流程。**

## 项目背景

- **项目**：Obsidian 社区主题 OnePage（macOS 原生 × 极客感）
- **仓库**：`/Users/wangyifan/Documents/ob-dev/.obsidian/themes/OnePage`（开发库，即测试库，无第二副本）
- **远端**：`origin = git@github.com:ivaneye/OnePage.git`（SSH），分支 `master`
- **发布人账号**：`ivaneye`（`gh` 已登录）
- **主题文件**：`theme.css`（**构建产物，禁止直接编辑**）
- **源文件**：`src/00-settings.css`（`@settings` 元数据）、`src/10-header.css`、`src/90-onepage.css`（OnePage 定制层）
- **文档**：`README.md` / `README_CN.md`（介绍 + 安装 + 运行要求，**只引用更新日志**）、`RELEASE.md` / `RELEASE_CN.md`（完整更新日志，新版本往下追加）
- **基座**：`vendor/cupertino/<版本>/theme.css`（上游 Cupertino **原样**，钉版本，当前值见 `vendor/cupertino/VERSION`）
- **构建**：`npm run build` 生成 `theme.css`；`npm run verify` 做括号 / `@settings` / 版本 / 变量体检
- **升级计划**：`docs/UPGRADE-CUPERTINO-4.md`（2.0.0 换 Cupertino 4.x 的方案，动工前先读）
- **配色基调**：
  - 浅色「暖白纸张」：背景 `#faf7f1`，强调 `#0e6e63`（深青）
  - 暗色「暖棕·冷锚」：背景 `#262322`，强调 `#6db3a3`（浅青）
  - 自适应颜色优先用 `color-mix(in srgb, var(--text-muted) XX%, var(--background-primary))`，不要写死两套

---

## 发布流程（重点规范 ⚠️）

Obsidian 社区主题靠 **GitHub Release** 分发更新：**只推代码/tag 而没有 Release，用户在 Obsidian 里收不到更新。**

版本号必须 **`x.y.z` 纯数字，禁止 `v` 前缀**（tag、release 名称、manifest 三处统一）。

> ⚠️ **安装文件必须作为 Release 的 binary assets 上传**（`manifest.json` + `theme.css`），只提交到仓库不算数。
> 官方原文："When a user installs your theme, Obsidian downloads `manifest.json` and `theme.css` from the GitHub release whose tag matches the `version` in your manifest"。
> 漏传 assets → 社区目录报 `Error: Release is missing a required install file`，且**用户端完全无法安装/更新**（1.0.3–1.1.2 曾因此全部失效，2026-09-11 补齐）。

### 标准发布步骤

1. 改完 `src/` 后先 `npm run build && npm run verify`（`theme.css` 是产物，忘了构建就会发出与源不一致的主题）
2. **在 `RELEASE.md` / `RELEASE_CN.md` 顶部追加该版本的条目**（README 只保留引用，不要再往 README 里堆日志）
3. 改版本号：`manifest.json` 的 `version`（如 `1.0.3`）；若最低 Obsidian 版本也变了，同步改 `minAppVersion`（它必须与基座的要求一致 —— 例如 2.0.0 换 Cupertino 4.1.0 时提到 `1.14.0`）
4. `versions.json` 追加映射：`"1.0.3": "1.13.4"`（右侧为本版本的 `minAppVersion`）
5. 提交：`git add manifest.json versions.json RELEASE.md RELEASE_CN.md theme.css && git commit -m "release: v1.0.3"`
6. 打 tag：`git tag 1.0.3`（**无 v 前缀**，必须与 manifest 版本一致）
7. 推送：`git push origin master --tags`
8. 建 Release（**必须带上 `manifest.json theme.css` 两个文件**，`gh` 会把它们作为 assets 上传）：
   ```bash
   gh release create 1.0.3 --title "1.0.3" --notes "..." manifest.json theme.css
   ```
   - **`--title`（Release 名称）= `1.0.3`，严禁写 `v1.0.3`**
   - tag 名也是 `1.0.3`
   - 若已配 `.github/workflows/release.yml`，push tag 后 CI 会自动建 Release（含 assets），**跳过本步**，直接做第 9 步校验
9. 校验（三个条件都要过）：
   ```bash
   gh api repos/ivaneye/OnePage/releases/tags/1.0.3 \
     --jq '[.name, .tag_name, (.assets|map(.name)|sort|join(","))] | tostring'
   # 期望: ["1.0.3","1.0.3","manifest.json,theme.css"]
   curl -sIL -o /dev/null -w '%{http_code}\n' \
     https://github.com/ivaneye/OnePage/releases/download/1.0.3/theme.css   # 期望 200
   ```

### 易错点

- ❌ `--title "v1.0.3"`（带 v）→ ✅ `--title "1.0.3"`
- ❌ `gh release create 1.0.3 --title "1.0.3" --notes "..."`（**漏了 assets**，社区目录会报 `Release is missing a required install file`）
  → ✅ 末尾补 `manifest.json theme.css`；Release 已建也可以补传：
  ```bash
  gh release upload 1.0.3 manifest.json theme.css --clobber
  ```
  ⚠️ 补传时必须用**该 tag 当时的文件**（`git show 1.0.3:manifest.json > /tmp/m.json`），别用工作区当前版本，否则 manifest 里的 version 与 tag 不一致。
- 批量体检所有 Release 是否有 assets：
  ```bash
  for t in $(git tag); do echo -n "$t: "; gh api repos/ivaneye/OnePage/releases/tags/$t --jq '.assets|length'; done   # 全部应为 2
  ```
- Release 已建后改名称用：`gh release edit 1.0.3 --title "1.0.3"`
- 若 Release 还没建、tag 已推：可移动 tag（`git tag -d 1.0.3 && git tag 1.0.3 && git push origin --tags --force`）把新修复并入同一版本，避免空发一版
- `gh release edit` 没有 `--name` 参数，改标题用 `--title`

---

## 设计令牌与 Style Settings（⚠️ 2.1.0 起的分层）

`src/` 现在四层。**改样式前先确认改哪一层**：

| 文件 | 职责 |
| --- | --- |
| `src/00-settings.css` | Style Settings 的 `@settings` 元数据（id / default / 中英描述） |
| `src/10-header.css` | 版权头（与规则无关） |
| `vendor/cupertino/<版本>/theme.css` | 上游基座，**永不手改** |
| `src/20-tokens.css` | **设计令牌**：所有「用户可调项」的默认值 + 基座变量接线 |
| `src/90-onepage.css` | 规则层：只引用令牌，不写字面值 |

构建顺序（`scripts/build.mjs` 里固定）：settings → header → 基座 → **tokens** → onepage。
令牌必须在基座之后（才能覆盖 `--line-width` / `--p-spacing` 这类基座变量），又必须在规则之前。

### 令牌约定

1. 命名 `--onepage-<组>-<项>`，组 = color | type | layout | component | demo。
2. 令牌**只在 `20-tokens.css` 定义一次**；`90-onepage.css` 引用时不写 fallback —— 避免双份默认值漂移，也让 `verify` 的变量体检能抓到拼写错误。
3. 亮/暗两套：浅色值写 `body`，暗色覆盖写 `body.theme-dark`。
4. 加令牌前先判断：这是**用户偏好**还是**主题身份**？
   - 身份也可以进令牌（2.1.0 起标题色 / Callout 14 墨色 / 背景层级都已开放），但**默认值必须逐字等于 OnePage 的原生设计** —— 开放不等于改默认。
   - 仍不进令牌的：毛玻璃架构（透明模式不用 blur 的技术决策）、字体默认值（`--font-monospace-theme` 走外观设置，见下节）。

### Style Settings 注入机制（决定了 CSS 怎么写）

插件把变量写进 `<style>` 里的 **`body.css-settings-manager`**（通用变量）、
**`body.theme-light.css-settings-manager`** / **`body.theme-dark.css-settings-manager`**
（`variable-themed-color` 的浅/暗值，变量名相同）。

- 特异性 `(0,1,1)` / `(0,2,1)`，**高于**主题里的 `body` / `body.theme-light` → 只要不写 `!important`，注入就能覆盖令牌默认值。
- 但配色层有大量 `body.theme-light { --x: … !important }`，**`!important` 会赢过注入** → 这类变量必须走间接层：
  ```css
  body.theme-light { --typo-bold: var(--onepage-bold-color); }   /* ✅ 可被注入 */
  body.theme-light { --typo-bold: #c2410c !important; }           /* ❌ 永远改不动 */
  ```
- 插件**总是注入 `default`**（不是只在用户改过之后）。所以 `@settings` 的 default 必须与 `20-tokens.css` 逐字一致 —— 否则用户一装插件、什么都没改，主题就变样了。
- 新增注入变量要登记 `scripts/verify.mjs` 的 `EXTERNAL_VARS`。
- **id 一经发布不能改名**（Style Settings 用它当存储键；`media-width-fit` 改名丢过配置，见 RELEASE 记录）。
- `description` 里出现 ` #xxxxxx` 要用引号或块标量包裹 —— YAML 会把 ` #` 之后当注释（强调色那条曾经因此显示不全，2.1.0 已修）。

### 已开放 / 不开放

2.1.0 新增：加粗提醒色、高亮浓度、Callout 淡染、标题色 6 档、**Callout 配色 14 个**、
背景层级 3 个 + 侧栏卡片 + 窗口留白、内容宽度、强制限宽、侧栏卡片留白/圆角、标签页圆角、演示行宽。

不开放或有依据地暂缓：

- `--font-text-size`：就是「外观 → 正文字号」，再开一个入口必然打架；代码字体同理（走 `--font-monospace-theme`）。
- `--p-spacing`（段落间距）：基座是「零 margin + 源码空行」的垂直节奏，它只影响「标题后首个块」和「标题下边框 padding」→ 开放会得到「调了没反应」。令牌保留，暂不进 @settings。

### ⚠️ 暴露给 Style Settings 的变量，不要依赖另一个暴露变量

插件**总是注入 default**（哪怕用户没改），所以一旦把派生关系写在一个暴露变量上：

```css
--onepage-bg-secondary: color-mix(in srgb, var(--onepage-bg-primary), white 5%);  /* ❌ 用户改 primary 不跟随 */
```

用户改主背景后，次级背景会被注入的固定 hex 顶住，不再跟随。

- 想让 A 跟随 B：**A 不要暴露**，留在 tokens 里用 `var()` / `mix()` 派生 —— 例如暗色的 `--onepage-bg-primary-alt`。
- 必须两个都暴露时，在 description 里明确写「建议成套改」（现在的背景色子组就是这么写的）。
- 反过来，规则层里的派发没问题：`--file-line-width: max(演示行宽, 内容宽度)` 在 CSS 里算，两个输入都可被注入。

### 验证（重构 / 新增配置项都必须做）

```bash
npm run build && npm run verify
npm run diff:style -- /tmp/ob1144/app.css <旧 theme.css> theme.css   # 期望「零视觉差异」
npm run perf -- /tmp/ob1144/app.css --tree 2000
```

`verify` 现在会额外校验 **@settings 的 default 与 `20-tokens.css` 的令牌逐字一致**（插件总是注入 default，两边不一致 = 用户什么都没改主题就变样）——新增配置项忘了同步默认值会直接失败。

`diff:style` 在 4 个场景（浅色 / 暗色 / 演示模式 / 窗口透明）下逐元素比对 `getComputedStyle`（含 `::before/::after`）+ 坐标；自带「同一份 CSS 连拍两次」的噪声对照，并按「元素 + 属性」整键扣掉抖动。
新增配置项后，还要模拟插件注入确认真的生效（`body.css-settings-manager{--onepage-x:…}`，注意 body 要同时有 `css-settings-manager` 类）。

---

## 字体规范（易错 ⚠️）

**代码字体必须用 `--font-monospace-theme`，禁止用 `--font-monospace`。**

Obsidian 的解析链：`--font-monospace = var(--font-monospace-override(用户设置), var(--font-monospace-theme(主题默认)))`

- 用 `-theme` 后缀：用户在「设置 → 外观 → 代码字体」的选择优先，主题只做兜底 ✅
- 直接写 `--font-monospace`：会遮蔽整条链，用户的代码字体设置被主题强制覆盖 ❌（历史教训，见 commit `ae95967`）

主题当前字体默认（`src/90-onepage.css` 开头的 `body{}`）：
```css
--font-monospace-theme: "JetBrainsMono NFM", "JetBrains Mono", "SF Mono", Menlo, Consolas, monospace;
```

---

## 测试须知

- **Obsidian 不热加载外部修改的 theme.css**。改完必须手动刷新：设置 → 外观 → 主题切走再切回 OnePage（或重启）。
- 用户反馈"没生效"时，先问/提醒刷新，不要急着改代码。
- **在真实库里试用未发布构建（推荐做法）**：`npm run install:theme -- <库路径>`
  会在目标库装一个**独立主题**（默认名 `OnePage (dev)`，独立目录，与正式版共存）：
  - `manifest.json` 的 `name` 与正式版不同 → 社区主题更新器不会碰它，也不可能反向覆盖本仓库的产物；
  - `theme.css` **默认拷贝**（**不要用 `--link` 软链**）：Obsidian **只监视库内文件**，软链指向库外时
    ① `npm run build` 不会触发重载；② 切换主题时它可能直接复用内存里缓存的 CSS 文本 → “切了没生效”（实际踩过）。
    拷贝模式下文件在库内，Obsidian 会自己热重载；也可以加 `--watch` 让脚本在 `theme.css` 变化时自动同步。
  ```bash
  node scripts/install-theme.mjs ~/my/obsidian/notes            # 装/同步（拷贝）
  node scripts/install-theme.mjs ~/my/obsidian/notes --watch    # 同步 + 监听，改完自动拷
  node scripts/install-theme.mjs ~/my/obsidian/notes --uninstall  # 卸掉 dev 主题
  ```
  注意：库里启用的 CSS snippet（如 callout 相关）会叠在主题之上，排查“主题是不是没生效”前先看 snippets 列表。
- 本机官方样式与渲染层 JS 在 `/Applications/Obsidian.app/Contents/Resources/obsidian.asar`（`app.asar` 只是 Electron 壳，里面没有 app.css/app.js）。解压后 `app.css` 查官方默认值，`app.js` grep 元素生成逻辑。旧版本（如 1.13.7）可以从 GitHub Release 单独下载 `obsidian-<ver>.asar.gz`（8.7MB，比整个 dmg 小得多）。
- **规则分四层，改之前先确认该改哪层**（详见「设计令牌与 Style Settings」）：
  - `vendor/cupertino/<版本>/theme.css`：上游原样，**永远不要手改**（升级时整份替换）；需要修正的地方写成 `scripts/build.mjs` 里的声明式补丁。
  - `src/20-tokens.css`：设计令牌（可调项默认值 + 基座变量接线）。
  - `src/90-onepage.css`：OnePage 自己的规则，**日常改这里**；只引用令牌，不写字面值。
  - `theme.css`：构建产物，直接改会在下次构建被覆盖。
- ⚠️ 基座 3.2.12 的 `vendor/…/theme.css` **压缩成两行**（每条 200KB+），grep 命中时终端输出会被截断，必须用 python 打印上下文。
  **4.1.0 起上游改为格式化输出（7,314 行），这个坑已消失**（`grep -n` 直接可用）；若回退到 3.2.12 需重新注意。

---

## 复选框规范（属性面板/正文共用 `input[type=checkbox]`）

属性面板复选框 DOM：`input[type=checkbox].metadata-input-checkbox`（与正文任务复选框同一元素、同一套渲染）。

当前修复块在 `src/90-onepage.css` 的「属性面板: 复选框直接复用正文样式」章节，规则要点（**改动前先理解，别随手改回**）：

- **形状：统一圆形**（2.0.0 定稿）。基座 `--checkbox-radius: 100px`；
  ⚠️ 历史坑：原来阅读视图有一条 `.markdown-rendered .task-list-item-checkbox{border-radius:4px}` 例外，
  但 `.markdown-rendered` 只加在阅读视图 / 嵌入 / CM6 widget 上，**实时预览与属性面板仍是圆** → 同一篇笔记两处不一致。
  现三处均走 `var(--checkbox-radius)` + 尺寸走 `var(--checkbox-size)`，别再硬编码 15px / 4px。
- **未选中描边**：`--checkbox-border-color: color-mix(in srgb, var(--text-muted) 62%, var(--background-primary))`（默认 `--text-faint` 太浅几乎不可见）
- **对勾颜色**：`--checkbox-marker-color: var(--background-primary)`（**禁止用白色**——暗色强调色是浅青 `#6db3a3`，白勾看不见；用背景色画对勾才能亮/暗都高对比）
- **对勾尺寸**：`:after` 的 `-webkit-mask-size: 100%`（与正文一致；`65%` 会细一圈）
- **对勾居中**：`:after` 是绝对定位，相对**内边距盒**（边框以内）；复选框有 1px 边框，必须 `top: -1px; inset-inline-start: -1px` 才能盖满可见盒子居中（`top:0` 会偏右下方 1px）
- 属性面板里开关（`.checkbox-container`，兜底）也要配：未启用加深轨道 + `inset 0 0 0 1px` 描边
- ⚠️ 开关的强调色必须钉在 `.checkbox-container` **自身**（不能只写在 `body` 上）：Cupertino 4.1.0 会在这里注入 `--interactive-accent: var(--color-green)`，
  而「元素自身声明」赢过「带 `!important` 的继承值」→ 不钉就会变系统绿。详见「Cupertino 4.x 静默失效清单」。

---

## 属性面板布局规范

- `.metadata-property-key` 默认 `align-items: flex-start`（子元素偏上），value 是 `center` → 两者不对齐。
  主题里已加 `align-items: center !important`（`src/90-onepage.css`「属性面板」章节），**不要删**。

---

## Obsidian 1.14 类名适配（⚠️ 硬改名，必修）

Obsidian 1.14 为支持 RTL 翻转，把工作区物理方位类换成了逻辑方位类（`app.js` 里 `TS(side)` / `AS(side, tpl)`）：

| 元素 | 1.13 旧类 | 1.14 新类 | 是否双类并存 |
| --- | --- | --- | --- |
| 左侧功能区 ribbon | `.workspace-ribbon.mod-left` | `.workspace-ribbon.mod-primary` | ❌ **只输出新类（硬改名）** |
| 左侧边栏 split | `.mod-left-split` | `.mod-primary-split` | ✅ 新旧都输出（`AS()` 返回两个类） |
| 左栏开关 | `.is-left-sidedock-open` | `.is-primary-sidedock-open` | ✅ 新旧都输出 |

- **只有功能区是硬改名**，所以主题里所有 `.workspace-ribbon.mod-left` 规则在 1.14 **全部失配**。Cupertino 基座里给功能区 `position:relative; z-index:11` 的那条规则失配后，功能区退回 `position:static`，被 OnePage「向左延伸的边栏卡片」（负 margin + 后绘制）盖住 → **Show Ribbon 打开后侧边栏工具图标全部看不见**（1.14.4 实测复现）。
- **修复方式**（历史）3.2.12 基座里全都写的是 `.workspace-ribbon.mod-left`（实测 37 处），靠 `scripts/build.mjs` 的 `PATCHES` 批量改写为
  `:is(.workspace-ribbon.mod-left,.workspace-ribbon.mod-primary)`（`expected: 37` 断言命中数）。
  `:is()` 取参数中最高特异性，两个参数同为 `(0,2,0)`，改写后**特异性不变**，1.13 / 1.14 双兼容。
  ✅ **4.1.0（2.0.0）起基座改用裸 `.workspace-ribbon`**（不再输出方位类）→ 该补丁已删除，`PATCHES` 现在是**空数组**。
- **侧边栏不需要版本判断**：左栏 split / 开关是**双类并存**（`app.js` 里 `AS(side,tpl)` 同时输出 `mod-primary-split` + `mod-left-split`、`is-primary-sidedock-open` + `is-left-sidedock-open`），所以主题里所有 `.mod-sidedock.mod-left-split` 规则在 1.13 / 1.14 都生效（1.14.4 的 `app.js` 已核对）。**只有功能区是硬改名**。
- 版本相关的事实来源（1.14.4 `app.js`）：`TS(e){return "left"===e?"primary":"right"===e?"secondary":e}`；功能区 `createDiv("workspace-ribbon side-dock-ribbon")` + `addClass("mod-"+TS(side))`。
  1.13.7 `app.js` 对照：功能区 `createDiv("workspace-ribbon side-dock-ribbon")` + `addClass("mod-"+side)`（即 `mod-left`）；边栏 `addClass("mod-"+side+"-split")` / `addClass("is-"+side+"-sidedock-open")`。
- **实测工具**：`npm run check:obsidian -- <app.css…>` —— 把指定版本的 `app.css` + `theme.css` 内联进最小 DOM，用无头 Chrome 读 `getComputedStyle`，同时验 1.13 类名（`.mod-left`）与 1.14 类名（`.mod-primary`）下功能区是否都拿到 `position:relative` + `z-index>=11`、左侧栏是否拿到卡片 margin。
  旧版本 `app.css` 的取法：GitHub Release 里单独下 `obsidian-<ver>.asar.gz`（仅 8.7MB），`gunzip` 后 `npx @electron/asar extract`。
  已实测 1.13.7 + 1.14.4：两种类名、两个版本均 ✅（工具本身也自检过：用未打补丁的 theme.css 会报 ❌）。
- ⚠️ **换基座后构建会因为 `expected` 命中数不符而直接失败**（这正是设计目的，代替过去「静默失配」）。用 `node scripts/build.mjs --base | python3 -c "import sys;print(sys.stdin.read().count('.workspace-ribbon.mod-left'))"` 数出新命中数，再更新 `PATCHES`。
  - 已发生：**4.1.0 改用裸 `.workspace-ribbon`** → 命中数为 0，补丁已删除。
  - 本项目所有 Obsidian 原生变量（`--ribbon-width`、`--checkbox-size`、`--mono-rgb-100`、`--font-normal`、`--size-4-2` 等）已逐一在 1.13.7 与 1.14.4 的 `app.css` 里核对存在，侧边栏/复选框等规则在 1.13 上不会因变量缺失而失效。
- 相关说明写在 `src/90-onepage.css`「Obsidian 1.14 兼容层」注释块。

---

## Obsidian 1.14 高亮色（highlight colors）⚠️

1.14 新增高亮色：光标落在高亮文字上时，行内出现色环 widget。DOM 为
`.cm-highlight-color-widget > img.highlight-swatch`（0.9em 圆点，**该 img 没有 `width` 属性**）。

- **踩坑**：基座（Cupertino）的「全宽元素」规则
  `body:not(.full-width-media-off) .cm-content img:not([width],.cm-widgetBuffer,.link-favicon,.emoji,[alt=banner])`
  会命中这个裸 `img`，把它拉成整行宽（用户看到的「颜色红圈被拉宽到和文字一样宽」），且同组的 `background:var(--background-primary-alt)` 还会把圆点颜色覆盖成纸色。
- **修复（历史）**：3.2.12 时靠 `PATCHES` 补丁在基座该 `img:not(...)` 排除列表里补 `.highlight-swatch`（`expected: 4`）。定制层另有一条 `!important` 兜底（`src/90-onepage.css`「Obsidian 1.14 兼容层」），**兜底规则故意不设 `background-color`**，让官方 `.highlight-swatch[data-highlight=red]{background-color:var(--color-red)}` 的配色原样生效。
- ✅ **4.1.0 已自行修复**（排除列表里带了 `.highlight-swatch`，4 处）→ 基座补丁已于 2.0.0 删除，**定制层兜底保留**（防上游回退）。
- 验证示例（无头 Chrome，把 1.14.4 的 `app.css` + `theme.css` 内联进页面）：色环应 `width:14.39px`（0.9em @16px）、`border-radius:50%`、背景为 `--color-red`；同时**真实图片仍是 `width:600px` 全宽**，证明未误伤全宽媒体。

---

## Mermaid / Pele（Obsidian 1.15+，与旧 Mermaid 完全不同）⚠️

1.15 起笔记里的 mermaid 改由 Pele 渲染（`obsidian.asar` 内 `/lib/pele.min.js`），**Pele 不读 Mermaid 主题**，只认 CSS 变量。
Obsidian 在 app.css 的 `body` 里提供 `--mermaid-*`，再由 `body, .mermaid { --pele-*: var(--mermaid-*) }` 转成 Pele 变量
→ 主题**只覆盖 `--mermaid-*`**，不要另写一套 `--pele-*`（双份默认值，还会绕过 Obsidian 的映射）。

- 接线在 `src/20-tokens.css` §7：背景 / 文字 / 墨线 / 面 / 边框 / 强调 / 错误 + 8 个分类色；
  浅色分类色 = 标题/Callout 色**兑 35% 纸面**（满色铺大面积饼图/树图太沉；暗色本来就是提亮版，不兑）；
  结构性规则（层带卡片、元素描边/圆角、`:::key` 语义标签、时序 note/critical、`==>` 主线）在 `src/90-onepage.css` §19。
- Style Settings「配色 → Mermaid 图表配色」：`mermaid-custom` 开关 + 13 个 `variable-themed-color`
  （元素底 / 层带底 / 描边 / 文字 / 连线 + 8 个分类色）。**开关关闭时走派生值**（跟随纸面/标题/Callout），
  打开才切到 `--onepage-mermaid-*` 实色。别把这组实色直接接到默认路径 —— 否则用户改背景时图不跟随
  （「暴露变量别依赖暴露变量」的镜像问题）。新增颜色项时记得 `@settings` default 与 `body`/`body.theme-dark` 的令牌逐字一致。
  配色与结构**照 `~/Documents/ob-dev/.obsidian/plugins/onepage-diagrams/styles.css` 抄**（同作者的临时插件，已走查过）；
  改之前先对齐那份，别自己另调一套。分类色复用「彩色排版」标题色与 Callout 墨色 → 用户改标题 / Callout 时图表分类色跟着变（有意，别改成写死 hex）。
- ⚠️ Obsidian 1.15 内置的是 Pele **1.8**，节点矩形圆角写在 `style="rx:var(--_r)"`（不是 `rx` 属性）→
  `rect:not([rx])` 会命中**全部**节点矩形（胶囊也会被压平）。插件写的是 1.12 的 DOM，抄规则时要按 1.8 校对。
- **没有任何设置项**：笔记渲染只给 `pele.mount` 传了 `{zoom:{labels}}`，`config` / `autoDirection` /
  `directionBreakpoint` / `fontSize` 全是 Pele 默认值（响应式 true、自动转向阈值 **640px 容器宽**、字号 16）。
  `mermaidAPI.setConfig()` 只影响插件调 `mermaid.render()` 的路径，不影响笔记内渲染。
- 每张图可用 frontmatter / `%%{init}%%` 覆盖 Mermaid 兼容配置（`useMaxWidth: false` = 按自然尺寸画、不缩到容器宽）。
  ⚠️ init 里 JSON 非法（例如全角逗号 `，`）会被**静默丢弃**，不报错，看起来像「配置没生效」。
- `useMaxWidth: false` 挡不住 <640 的自动转纵向；`autoDirection` 不是 Mermaid 配置项，frontmatter 改不了。

---

## Canvas 画布（分组标题骑线）⚠️

画布在基座里几乎是裸的（Cupertino 4.1.0 全表只有一条 `.canvas-card-menu`），整套画布语言是 OnePage 自己加的：

| 层 | 位置 |
| --- | --- |
| 六色预设 `--onepage-canvas-color-1…6` | `src/20-tokens.css` §1（复用 Callout 墨色 / 强调色 / 标题色） |
| 圆角、描边浓度、点阵、连线宽、标题字号 | `src/20-tokens.css` §4.1 |
| `--canvas-*` ← 令牌的接线 | `src/20-tokens.css` §8 |
| 结构与位置规则 | `src/90-onepage.css` §23 |
| Style Settings「Canvas 画布」组 | `src/00-settings.css`（卡片圆角 + 分组标题画在框外） |

DOM / 变量事实（Obsidian 1.14 `app.css`，逐条实测过）：

- `.canvas-group-label` 是 group 节点 `.canvas-node` 的**直接子元素**，纯 CSS 绝对定位、**没有 inline style**
  → 改位置不用 `!important`，`.canvas-node-group > .canvas-group-label` 的特异性（0,2,0）就压得住原生（0,1,0）。
- 原生位置在框**外**上方：`top: calc(-1 * var(--size-4-1) * var(--zoom-multiplier))` + `translateY(-100%)`、
  `transform-origin: bottom left`、`font-size: 1.5em`。
- `--zoom-multiplier` = **1/√实际缩放**（实测缩放 0.65 → 1.24），让标题比画布缩得慢；标签的
  `max-width: calc(100% / var(--zoom-multiplier))` 也靠它。**改位置必须保留这两项**，否则缩小后标题
  相对分组越来越小 / 长标题不省略直接溢出。它在 `app.css` 的 `.canvas-wrapper` 上，已在 `verify.mjs` 的
  `EXTERNAL_VARS` 登记（同批还有 `--shadow-stationary`、`--size-4-1`）。
- **group 的 z-index 极负**（实测 -137808），整块在卡片下层 → 标题只要进框就会钻到卡片下面。
- `.canvas-node-group:not(.is-focused):not(.is-selected) { pointer-events: none }`，只有 `.canvas-group-label`
  是 `pointer-events: initial` + `cursor: grab` → **标签是分组唯一的拖拽 / 双击改名热区**，被内容盖住就等于
  分组拖不动、改不了名。
- `--canvas-color` 原生硬编码 `#c0c0c0`（暗色 `#7e7e7e`），六色靠 `.mod-canvas-color-N` 在**元素自身**
  覆盖 `--canvas-color: var(--canvas-color-N)` → **只重绑 `--canvas-color-N`，别动 `--color-*`**
  （那会连带标签 / 报错 / 插件配色一起变）。
- ⚠️ `--canvas-color`（未着色的默认灰）在 app.css 里写了**两处**：`body` = `#c0c0c0`、`body.theme-dark` = `#7e7e7e`。
  后者特异性 (0,1,1) 高于 `body`，**只在 `body` 里接线的话暗色画布仍是原生冷灰**（实测暗色读到 `#7e7e7e`）。
  现在两处都接 `--onepage-canvas-default`（Style Settings「未着色的默认灰」，浅 `#ada396` / 暗 `#68615a`），
  同一个令牌还供：缩略图方块与视野框（原生 rect 走 `--background-modifier-border`、视野框是 `silver`）、
  连线端点的小圆环（原生 3px 实心冷灰环）。

现行实现是**骑线 legend**：压在分组边框上、下半截进框，只吃掉约 10px。所以库里 Canvas 规范
「卡片内边距 18px + 标题带 58px 在框外」生成的图不会被压住，规范不用改。

Style Settings 暴露项（「Canvas 画布」组，`src/00-settings.css`）：

- 卡片圆角、分组标题画在框外（class-toggle）；
- **六色**：`canvas-custom` 开关 + 6 个 `variable-themed-color`（令牌 `--onepage-canvas-solid-N`）。
  默认关 → 六色走派生（跟 Callout 墨色 / 强调色 / 标题色）；打开才切固定 hex（默认值 = 派生结果的快照）。
  这就是 Mermaid 那套「派生默认 + 开关切实色」的复刻 —— **别把派生令牌直接挂 themed-color**：
  `verify` 会拿 `default-light/dark` 与令牌逐字比对，而派生令牌写的是 `var(--onepage-callout-*)`，必然对不上。
- **浓度与几何**：卡片描边 / 卡片底 / 分组底 / 发丝 / 点阵 / 连线粗细 / 分组标题字号（全是 number-slider，
  `default` + `format` 必须与令牌逐字一致，例如 `45` + `%` = 令牌 `45%`）。

嵌入限制：`![[x.canvas]]` 渲染的是 `svg.canvas-minimap`（每个节点一个 `rect`，**没有文字、不可缩放**），
永远不是真实画布 → 主题只把它做成一张缩略图卡片。要「真实图」只能命令面板 `Export canvas as image`
导出 PNG 再 `![[x.png]]`，或用链接跳转 `[[x.canvas|图名]]`。

- 为什么不做成「完全进框」：内容坐标写死在 `.canvas` 文件里，标题进框 20px 就直接压住第一行卡片（实测）。
- 例外：图片 / 文件节点铺满分组（内容贴到框顶）时，骑线标签仍会被卡片盖住（实测 TOGAF 图）→
  Style Settings「分组标题画在框外」（`body.canvas-label-outside`）退回原生位置，只保留字号与配色。
- 分组标题的 `background-color` 必须是纸面色：它靠这块底把边框线“啃”出缺口；有主题色的分组只用
  **彩色文字**标记归属（原生是整块 `--canvas-color` 背景 + 白字，压上去像一块色块）。

性能：画布交互就是**每帧写 inline style**，所以 §23 里**禁 `:has()` / `[style*=]`**（`[style*=` 等于告诉
浏览器“任何 style 变化都可能影响我”→ 全文档重算，2.0.0 就栽在这类写法上）。实测 `style_write` 场景
132µs → 130µs，无回归；改这一节后要跑 `npm run perf -- <app.css> --tree 2000`。

---

## Style Settings 颜色控件的浅/暗预览底（⚠️ 与 `body.` 前缀有关）

`variable-themed-color` 的 UI 是「浅色底 + 色块 / 暗色底 + 色块」两块，插件给它写的是
`background: var(--background-primary)`（`styles.css:216`）。

坑：OnePage 的背景变量只定义在 `body.theme-light` / `body.theme-dark` 上，而预览块是
`.themed-color-wrapper > div.theme-light/.theme-dark` —— **不是 body**，只能继承当前模式的值，
于是两块底色完全相同（实测都是 `rgb(250,247,241)`），用户看不出「这个颜色在暗色下是什么样」。

修法（`src/90-onepage.css`「Style Settings 颜色控件的浅/暗预览底」）：
用两个**不随当前模式变化**的常量令牌 `--onepage-preview-bg-light/dark`（默认纸面色）钉住底色，
并加一圈 inset 发丝描边。不能用 `--onepage-bg-primary`：它在当前模式下只有一个值，两块还是会一样。

### 第二个坑：色块本身是透明棋盘格（`--pcr-color` 空值）

插件在「用户从未设置过」时执行 `style.setProperty("--pcr-color", "")` —— **CSSOM 里空字符串等价于移除属性**，
于是 wrapper 上没有 inline style，`background: var(--pcr-color)` 无 fallback → `::after` 透明，用户看到棋盘格。

修法：`scripts/build.mjs` 的 `buildPreviewColorDefaults()` 从 `@settings` 每个 `variable-themed-color` 的
`default-light/dark` 生成两条规则：

```css
.setting-item[data-id="onepage-accent"] .themed-color-wrapper > .theme-light { --pcr-color: #0e6e63; }
.setting-item[data-id="onepage-accent"] .themed-color-wrapper > .theme-dark  { --pcr-color: #6db3a3; }
```

- 没设置过 → 规则生效（显示默认色）
- 用户改过 → 插件写 inline style，**inline 永远赢普通声明** → 显示用户值
- 值是 @settings 的 default，而 default 又被 `verify` 校验与令牌一致 → 不会漂移
- `verify` 会检查「生成条数 = themed-color 项数 × 2」，漏生成直接失败

这个坑对所有 `variable-themed-color` 项通用。**验证必须在真机/完整 DOM 上做**（构造 DOM 时 `.picker` 必须带
`pickr` 类，否则 Pickr 样式不生效，会误判成「色块没颜色」）。

### 第三个坑：重置按钮图标贴下缘

插件 `.themed-color-wrapper .pickr-reset > button` 只设 `padding: 9px; line-height: 1`，svg 仍是 inline 基线对齐；
叠上基座 `body:is(.mod-macos,…) .clickable-icon { padding: 10px }` 后图标偏下。
定制层已改为 `display: flex; align-items: center; justify-content: center; padding: 9px`（`src/90-onepage.css` 同一小节）。

---

## 插件兼容（继承 Cupertino）

Cupertino 基座里有一段第三方插件兼容层（上游 `src/app/community-plugins.scss`），会直接改插件元素，**已有踩坑**：

- `Relative Line Numbers`（`nadavspi/obsidian-relative-line-numbers`）：基座给了 `.relative-line-numbers-mono{position:absolute;width:100%}`。该标记只在**当前行**渲染，而它最近的 positioned 祖先是 `.cm-scroller`（CM6 基座 `position: relative`；`.cm-gutters`/`.cm-gutter` 均无 position），于是命中区 = 整个编辑区宽，盖在正文上抢鼠标事件 → 同一段落内重复点击/选字丢失焦点。
  主题已在定制层加 `pointer-events: none`（**不要删**）；后续从上游合并 Cupertino 时注意别把这条覆盖回去，也建议顺手给上游提 issue（baseline / lumin 等衍生主题同样中招）。
- `Notebook Navigator`（`johansan/notebook-navigator`）：基座把左侧栏底部的 Vault 选择做成**绝对定位浮层**
  （`inset: auto 0 0`），再用 `body:not(.is-mobile) .mod-sidedock.mod-left-split .workspace-leaf-content > .view-content{padding-bottom:64px}`
  把内容顶上去；可基座的 NN 兼容层又写了 `body:not(.is-mobile) .view-content.notebook-navigator{padding:0 !important}`（NN 要全出血）。
  两条一抵消 → NN 的列表 / 底部工具栏画到卡片最底，被 Vault 选择盖住最后几行（实测 NN 列表 bottom=791，Vault 选择 top=739）。
  修法：`src/90-onepage.css` §20 用更高特异性把 64px 补回来，**只作用于 `.view-content.notebook-navigator`**，不影响其它视图；
  且**只在 `body.vault-switcher-always` 时生效**——关掉「始终显示 Vault 选择」时 Vault 选择只是悬停浮层、平时不挡内容，
  预留在下方就是一块死白。以后 NN 改布局 / 换基座后要先量：开着该开关时 NN 容器 bottom 必须 < Vault 选择 top。
- `Notebook Navigator` 的**配色**：另见下文「Notebook Navigator 配色适配」（§22）。
- 排查同类问题的手法：定位元素 → 看 class → 在 `vendor/` 基座里 grep 该 class（3.2.12 是压缩两行要用 python；4.1.0 已是格式化输出，`grep -n` 即可）→ 优先在 `src/90-onepage.css` 里加修正。

---

## Cupertino 4.x 静默失效清单（踩过的坑，改动前先读）

换到 4.1.0（2.0.0）时实测到的「不报错但失效/变形」三处，均已修在 `src/90-onepage.css`：

1. **开关（toggle）被基座染成系统绿**。4.1.0 新增
   `body:not(.accented-interface) .checkbox-container{--interactive-accent:var(--color-green)}`（`accented-interface` 全表只出现这一次、无人设置）。
   ⚠️ 它声明在 `.checkbox-container` **自身**，而 OnePage 的 `--interactive-accent: var(--text-accent) !important` 声明在 **`body`** 上：
   **CSS 里「元素自身的声明」永远赢过「继承值」（哪怕继承值带 `!important`）** → 继承链防不住。
   修法：定制层 `.checkbox-container { --interactive-accent: var(--text-accent) !important; }`。
2. **活跃 tab 的 `background:` 简写会吃掉 OnePage 的 `background-color` 覆盖**。4.1.0 把活跃 tab 从
   `background-color: rgba(primary/75%) + box-shadow: var(--shadow-tab)` 改成 `background: var(--raised-background) + box-shadow: var(--raised-shadow)`
   （`--shadow-tab` 已删除）。`background` 是**简写**，会一并设上 `background-image: linear-gradient(...)`，
   只写 `background-color` 的旧覆盖会静默失效（渐变盖在上面）。
   修法：定制层用 `background: <色> !important` 或补 `background-image: none !important`。
3. **Callout 的「边框」不是 border，而是 box-shadow 里的两层 `0 0 0 0.5pt` 环**。4.1.0 在 macOS 下 callout 已是
   `border: none`（实测 `border-width: 0px`），那圈框来自 `box-shadow`：
   `color(accent / var(--callout-border-opacity)) 0 0 0 0.5pt` + `rgba(0,0,0,.075) 0 0 0 0.5pt`（后者来自 `--shadow-edges` 首层，最显眼）。
   ⇒ **`border: none` / `--callout-border-width: 0` 一点用都没有，必须重写 `box-shadow`**。
   修法见 `src/90-onepage.css` §18（保留 inset 内高光 + 柔和投影，去掉两层环与左右细线；排除 `note-toolbar` / `banner-icon` 两个非内容 callout）。
   同一节还有另两条与基座无关、但同样容易踩的：
   - **不要给 callout 加 `margin-block`**：两个 callout 之间**必须空一行**才分得开，**那一行本身就是间距**
     （实时预览 ≈ 一个行高 28px@17px；阅读视图是 core 的 `1em`=16px）。多加 margin 会变成「空行 + 额外间距」，
     用户第一眼就是“距离太大”。
     ⚠️ 方法论坑：曾用无头 Chrome 合成 DOM 量到“实时预览间距 0px”并据此加过 1.5em —— 那是合成 DOM
     **漏了空行对应的 `.cm-line`** 造成的假象。**涉及 CM6 行距/空行/块间距的测量，必须在合成 DOM 里补上空行节点，否则数值不可信。**
   - **但嵌入态（`![[...]]`）是例外，必须给间距**：实时预览里的嵌入内容是一个**嵌套的只读编辑器**，
     它继承了 core 的 `.mod-cm6 .callout{margin:0}`，而嵌入里不渲染源码空行 → 相邻 callout 贴死。
     定制层用 `.markdown-embed .callout:not(.callout .callout) { margin-block: 1em }` 抬高（值取 core 阅读视图默认值，
     所以在阅读视图的嵌入里等于没改）。注意：**不能用 `.callout + .callout` 相邻选择器** —— LP 里两个 callout
     各自在 `.cm-line > .cm-embed-block` 里，不是兄弟节点。
   - **配色走 OnePage 自定的 14 个 `--callout-*` 语义变量**：基座用的是 macOS 系统色（高彩度偏冷），
     放在暖白/暖棕纸面上像贴纸。另：callout **不再用 `--raised-background`**（那层 ~50% 透明玻璃渐变会把 13% 淡染冲成灰白，
     实测分不出类型）。改配色只改 §18 那张表，**不要去改 `--color-*`**（那会影响标签 / canvas / 报错等全局配色）。

另有两处**值变了但没报错**的变量（已实测，待目视定标）：
- `--background-modifier-border`：3.2.12 = `rgba(var(--mono-rgb-100), .075)`（墨 7.5% 透明）→ 4.1.0 = 不透明冷灰 `#d0d0d2` / `#4d4d51`。
  OnePage 自用四处（代码块描边、行内代码底、状态栏上边框、滚动条）。在暖白/暖棕纸面上会显冷，如需回暖色可用
  `color-mix(in srgb, var(--text-muted) 22%, var(--background-primary))`。
- `--shadow-s`：4.1.0 换成带 `0 0 0 var(--border-width) hsl(0 0% 0% / .05)` 环的新配方（`--shadow-tactile` 已删除）→
  Bases 卡片的 fallback `var(--shadow-tactile, var(--shadow-s))` 会连带多一圈环。
- `--border-width`：0.5px → 1px（OnePage 只有状态栏一处用到）。

---

## 窗口透明（`is-translucent`）不是「非透明换色版」（⚠️ 2.0.2 用户反馈过「竖线」）

透明模式（macOS 设置 → 外观 → 窗口透明）下，边栏卡片的**几何完全不同**，别直接套用非透明模式的数值：

| | 非透明（默认） | 透明（`is-translucent`） |
| --- | --- | --- |
| 卡片 `margin` | `8px`（四周留白，浮起的卡片） | `0`（贴窗口左边、贯通全高） |
| 卡片 `padding-left` | `0`（靠合并规则给 44px） | `0` |
| 卡片左边框落点 | 合并后 x=8（图标左侧，像卡片圆角边） | 合并前 x=44 = **功能区右缘** |

- **症状**：用户报「侧边工具栏和目录栏之间有一条纵向分割线」。原因不是谁多画了线，而是透明模式下
  「功能区融入卡片」那组规则被 `:not(.is-translucent)` 排除掉，卡片停在 x = `--ribbon-width` 处，
  它自己那条 `border: 1px solid color-mix(text-muted 14%)`（§7 毛玻璃）正好压在功能区右缘、从头贯到底。
- **修法**（已落在 `src/90-onepage.css`「窗口透明时同样让功能区落在卡片上」）：透明模式的卡片**没有 8px 外留白**，
  所以合并公式是 `margin-left: calc(-1 * var(--ribbon-width))`（不是 `-ribbon + 8px`）+ `padding-left: var(--ribbon-width)`，
  并把卡片左边框置透明（它此时落在窗口最左缘，只会剩一条比旁边深 1px 的竖带）。
  修完透明 / 非透明的**内容列几何一致**（内容 x=45 vs 53，树宽都是 254）。
- 功能区不用另加规则：Cupertino 已给它 `position: relative; z-index: 11`，卡片 z-index 为 auto，图标本来就在卡片之上。
- **仍未修（已知遗留）**：移动端/平板 Obsidian 会把功能区搬进抽屉并改名 `.workspace-drawer-ribbon`
  （`app.js`: `removeClass("workspace-ribbon"); addClass("workspace-drawer-ribbon")`），
  core 给这个类留了 `border-inline-end: 1px solid var(--background-modifier-border)`，
  而 Cupertino（只重置 `.workspace-ribbon`）与 OnePage（只重置 `:is(.mod-left,.mod-primary)`）都没覆盖
  → iPad 上仍有一条冷灰竖线。要修就补一条 `body .workspace-drawer-ribbon { border-inline-end: none !important }`。
- **测量方法**：这类间距/描边要在**真机**里量（独立 `--user-data-dir` 起第二个 Obsidian + CDP 枚举所有竖向 border）。
  用合成 DOM 容易漏 DOM 结构；而且基座给 `.workspace-split` 挂了 `transition: all .32s`，
  后台窗口里 transition 可能不推进，`getComputedStyle` 会一直返回旧值 → **量之前先注入
  `*{transition:none!important}`**（否则会误判成「透明模式也合并了」）。

---

## 「悬停侧边栏」（hover-sidedock）在 OnePage 里会抖动（⚠️ 已修）

基座 `hover-sidedock` 的几何假设是**侧栏贴窗口边缘**：收起态 `translate(width - 4px)`，窗口最右/最左 4px 是触发带；
悬停后 `transform: none`，面板边缘 = 窗口边缘 → 鼠标仍在面板上，`:hover` 保持。

但 OnePage 的侧栏卡片有 `--onepage-sidebar-gap`（默认 8px）外边距（透明模式还有 1px 边框）：

| | 基座/无留白 | OnePage（8px 留白） |
| --- | --- | --- |
| 收起态可视触发带 | 4px（贴边） | 8 + 4 = 12px（正常） |
| 悬停后面板缘 | 贴窗口边缘 | 缩回窗口内 8px |
| 鼠标停在最后 8px | 仍在面板上 → 稳定 | **落在留白里 → hover 丢失** |

后果：面板收起 → 鼠标又落回触发带 → 弹出 → 再收起 ……（用户报「浮层不停出现消失」）。
鼠标压在边缘时 Blink 会一直跑过渡帧，**连 CDP 的 `Input.dispatchMouseEvent` 都会超时**（实测卡死）。

修法（`src/90-onepage.css` §21）：给悬停中的面板补一块**透明命中区**（`::after`），
把卡片留白接到窗口边缘，并额外衬到窗口外 6px（避免光标压最后一像素时落空）、
内侧多盖 10px（盖住卡片圆角切掉的命中区）、纵向多探出 6px（盖住面板上下缘与窗口边缘的留白）。
只扩大命中区、不改视觉；基座用 `::before` 画渐变，所以这里用 `::after`。

- 范围：`body.hover-sidedock` + `.is-sidedock-collapsed[style*=display]`，左右两侧都补。
- 改了 `--onepage-sidebar-gap`（0~16）也自动跟随；`0` 时命中区只有衬到窗口外的 6px，无副作用。
- 验证：真机 + CDP，在 x=1014 / 1020 / 1023（窗口 1024 宽）各做 ±1px 抖动，面板 `x` 必须稳定在 696、
  `:hover` 恒为 true；**注意不要把鼠标 dispatch 到 x=窗口宽**（越界会人为制造 hide，误判成抖动）。
- 排查同类问题时先量「收起态可视触发带」与「悬停后面板缘」是否重合。

### 第二个坑：标签栏是 `-webkit-app-region: drag`，浮层够不到切换图标

浮层展开后，鼠标往上去点侧栏的标签图标（大纲 / 日历 …）时，会先经过
`.workspace-tab-header-container` 的 **窗口拖拽区**（`-webkit-app-region: drag`）。
Chromium 对 drag 区域不派发正常 mouse 事件 → 侧栏的 `:hover` 丢失 → 浮层在碰到图标之前就收回去，
用户表现为「切不了 tab」。

基座原本有一条「四段选择器」的规则把这块设成 `-webkit-app-region: no-drag`，
但构建期为了性能把整块删掉了（其中三段带 `:hover` / `:has` / 兄弟组合子）。§21 补回一条静态规则：

```css
body:not(.is-mobile).hover-sidedock .mod-sidedock
  :is(.workspace-tab-header-container, .workspace-tab-header-container-inner) {
  -webkit-app-region: no-drag;
}
```

⚠️ **不要**把 `.is-sidedock-collapsed` 写进选择器（基座原版就是那样）：
`perf-probe` 的 `sidebar_toggle` 场景会切换这个 class，选择器里有它就要求在侧栏子树里
重新匹配 `div:is(...)` → 实测 240µs 飙到 **11.6ms**（比原生高两个数量级）。
改成只依赖 `body.hover-sidedock`（用户设置，几乎不变）后恢复 240µs。
副作用：开启「悬停侧边栏」后侧栏的标签栏不再能拖窗口（主编辑区标签栏不受影响），可以接受。

验证：`getComputedStyle(侧栏内 .workspace-tab-header-container).webkitAppRegion === "no-drag"`。
（这类问题在后台/非聚焦窗口里不一定复现：drag 区域会保留上一次的 hover 状态，必须真机聚焦窗口测。）

### 第三个坑：点展开按钮时侧栏「出现两次」

hover-sidedock 收起态把侧栏宽度强制成 320px（为了做屏幕外的浮层），并且带着 `transition: all`。
点展开按钮时：class 去掉 → 宽度从 320 开始过渡，而 Obsidian 的展开动画会把 inline width
先设 0 再设 300 → 宽度先缩回 0 再展开，肉眼就是「出现两次」。

修法（§21）：展开态**不做任何 CSS 过渡**（宽度由 Obsidian 自己逐帧动画 0 → 300）：

```css
body:not(.is-mobile).hover-sidedock .mod-sidedock:not(.is-sidedock-collapsed) {
  transform: none !important;
  opacity: 1 !important;
  transition: none !important;
}
```

两条都不能恢复：
- **width 过渡**：收起态宽 320，会先缩回 0 再展开（出现两次）；
- **transform / opacity 过渡**：面板会从屏幕外滑进来，而布局宽度已经开始变 →
  内容明显比边栏慢一截（用户反馈）。

实测（真机 CDP，点按钮后每 35ms 采样 `[x, width, opacity, collapsed]`）：
修复前 `2/194/266/293 → 73/42/18/2 → 300`；只留 transform 过渡时 `1330/2 → … → 716/300`
（面板从屏幕外滑入，内容滞后）；现在 `1014/2 → 803/213 → 750/266 → 720/296 → 716/300`，
与未开启浮层时的展开曲线一致（宽度和内容同步）。

### 第四个坑：点「收起」后浮层立刻又出现

收起时鼠标还停在侧栏的标签栏里（正是收起后面板的命中区）。class 刚变成
`.is-sidedock-collapsed` 时 `:hover` 仍然成立 → 收起态浮层立刻按「悬停展开」显示，
看起来像收起没生效、浮层又冒出来。

修法（§21）：收起后 340ms 内让面板不参与命中测试，等它滑到屏幕外再恢复；
此时鼠标已不在右侧触发带（窗口最右 12px）上，不会再次触发。

```css
@keyframes onepage-hover-sidedock-cooldown {
  0%, 100% { pointer-events: none; opacity: 0; }
}
body:not(.is-mobile).hover-sidedock .mod-sidedock.is-sidedock-collapsed[style*=display] {
  animation: onepage-hover-sidedock-cooldown 340ms linear;
}
```

单纯屏蔽命中（`pointer-events: none`）还不够：收起落到 `display:none` 的那一刻，基座的收起态样式
（transform translateX / opacity 0）会从展开态**过渡**过来，于是完整面板会在 696 处闪一下再淡出。
关键帧里同时钉住 `opacity: 0`，动画优先级高于普通声明 → 面板从收起态那一刻起就不可见。

实测：宽度动画 300 → 0（~150ms），之后 hover 面板在屏幕外滑动但 opacity 恒 0，**不再闪**；
移到窗口右缘仍能正常唤出（0 → 1 的过渡不受影响）。
⚠️ 两个关键帧**都**要写（只写 `0%,99% none; 100% auto` 会在 50% 处提前恢复，中途闪一下完整面板；
`pointer-events` / `opacity` 的离散/连续插值端点必须一致）。


---

## Notebook Navigator 配色适配（`src/90-onepage.css` §22）

NN 的配色是一整套 `--nn-theme-*` 变量，定义在**插件样式表的 `body` 块**里。
Obsidian 的加载顺序是「插件样式 → 主题样式」，所以主题里同特异性的 `body` 声明能覆盖它
（基座 Cupertino 就是这么把 nav/list 背景设成 transparent 的）。

映射原则：**只覆盖主题默认值**，用户在自己「外观」面板里设的颜色（文件夹/标签/属性色、
自定义背景）走别的变量或 inline style，不受影响。

| NN 变量 | 接到 |
| --- | --- |
| `--nn-theme-nav-bg` / `list-bg` / `*-header-bg` | `transparent` → 透出 OnePage 侧栏卡片 |
| `--nn-theme-foreground-muted` / `faded` / `faint` | `--onepage-text-muted` / muted 72% / muted 32% |
| `navitem-selected-bg` / `file-selected-bg` | accent × `--onepage-active-tint`（与原生文件树一致） |
| `*-selected-name-color` | accent × `--onepage-active-text` 与 text-normal 混色 |
| `*-selected-inactive-bg` | `--background-modifier-hover`（失焦中性色） |
| `divider-border-color` / `list-separator-color` / 搜索框 / 快捷工具栏边框 | muted 14% 暖色发丝线（4.1.0 的 `--background-modifier-border` 是冷灰） |
| `list-search-active-bg` | accent 18%（OnePage 没有 `--text-highlight-bg`，NN 默认会解析成透明） |
| `calendar-weekend-bg` / `day-today-bg` / `day-today-color` | muted 8% / accent 14% / accent 文字 |

⚠️ **日历底**：`--nn-calendar-right-sidebar-bg` 是 NN 定义在 `.nn-calendar-right-sidebar`
**元素自身**上的（不是继承链），`body` 级覆盖不到。它默认是 `--background-secondary`
（一块不透明的冷灰）——非透明模式下只是略有色差，但**透明模式下会变成一块不透明的灰色矩形**，
和半透明卡片明显不搭（用户反馈的正是这里）。必须用 `.nn-calendar-right-sidebar` 选择器把它改成
`transparent`，让卡片自己透出来；`--nn-calendar-cell-surface-bg` 会跟随同一个变量。
验证：透明模式下量日历外壳的 computed `background-color` 必须是 `rgba(0,0,0,0)`。

⚠️ **悬停 Tips（`.nn-tooltip`）**：NN 用 `--background-modifier-message` 做底、文字硬编码 `#fafafa`。
OnePage 在 macOS 下把这个变量重绑成 `--raised-background`（浅色下是近透明的玻璃色）→
浅色模式变成「透明底 + 白字」，完全看不见；暗色模式白字碰巧可读（用户反馈）。
§22 把 `.nn-tooltip` 重做成 OnePage 的卡片，而不是只换颜色：
- 纸面底（`--background-primary`）+ 发丝描边 + 柔和投影，去掉 NN 的小三角（popover 观感）；
- `display: grid`：标题（600 / 正文色）与路径同一行、路径右对齐且在 60% 宽处省略；
- 日期块用发丝线分隔、字号降一档（0.92em）+ `--text-muted`；
- 标签药丸改用 `--tag-*`（NN 为深色气泡硬编码的 `#fafafa` 系不再适用）。
验证：浅色下 tooltip bg = `#faf7f1`、title = `#3d3730`、muted = `#857d70`；
暗色 = `#262322` / `#cfc7bd` / `#948d83`。tooltip 只在窗口**聚焦**时出现（后台窗口不弹，别误判成没修好）。
⚠️ 截图时 `Page.bringToFront` 可能让 tooltip 收起；先用 `Runtime.evaluate` 读 computed style，再单独截图。

⚠️ **吸顶分组标题没有遮罩**：NN 的「按日期分组」吸顶标题用 `--nn-theme-list-bg` 做底，
而 Cupertino 把它设成 `transparent`（让列表透出侧栏卡片）→ 吸顶时文件名从标题文字下面穿过去，两行字叠一起。
§22 把这个变量**只在 `.nn-list-sticky-header` 子树里**换回来：
非透明模式 = `--onepage-sidebar-bg`（与列表底完全一致），透明模式 = 96% 卡片色（近不透明、不 blur）。
**不要全局改 `--nn-theme-list-bg`**，否则整个列表会失去透明/毛玻璃效果。
验证：滚到有吸顶头的位置，`getComputedStyle(吸顶头).backgroundColor` 必须是不透明色（非透明模式等于卡片色）。

---

## 性能：不要让选择器触发「全文档样式重算」（⚠️ 2.0.0 踩过，用户反馈"慢"）

CSS 里有几类写法**不报错、不改外观、也不影响任何断言**，但会让浏览器在**每次 DOM 变更**时重算整个文档。
2.0.0 就因为下面三类混在一起，把常见操作放大 40~250 倍（用户反馈"响应有点慢"，快机器上只表现为轻微掉帧）：

| 场景（6000 节点合成 DOM，µs/次） | 原生 Obsidian | 2.0.0 | 修复后 |
| --- | --- | --- | --- |
| 滚动（CM6 视口换 5 行，**笔记含引用块**） | 233 | **17 315** | 1 753 |
| 滚动（不含引用块） | 228 | 17 315 | **222** |
| 切标签页 | 60 | **17 028** | 37 |
| 文件树点选 | 1.7 | **1 203** | 33 |
| 折叠/展开侧栏 | 90 | **17 240** | 265 |
| 写一次 inline style（拖分隔条/画布/浮层定位） | 15 | **16 943** | 132 |

### 三类元凶（附 2.0.1 的处理）

1. **挂在 `body` 上的 `:has()`**：任何元素改 class 都要从 body 重新求值一遍。
   - 基座 `… .mod-root:has(+ .mod-sidedock…:hover)`（**即使 `.hover-sidedock` 关着也照付**）、
     `… .mod-sidedock:has(> .workspace-tabs.mod-active)` → 已在 `scripts/build.mjs` 的 `PATCHES` 里删掉。
   - 定制层「聚焦弱化」曾用 `body:has(.workspace-leaf.mod-active .markdown-source-view) …`（8 个选择器）
     → 改成无条件弱化（见 `src/90-onepage.css` §9）。**想按状态分支时，优先找 Obsidian 已经维护好的类名**
     （如 `.workspace.is-left-sidedock-open`），而不是写 `:has()`。
2. **`:hover` 参与的兄弟选择器与 `:has(... :hover)`**：`… :hover + .mod-root …`、`… :hover ~ .mod-root …` 同理，
   改 class 就要重新判定 hover 依赖，实测 7ms。基座 hover 模式那条 `-webkit-app-region: no-drag` 规则已整块删掉
   （`-webkit-app-region` 只影响窗口拖拽区，不参与绘制，无视觉影响）。
3. **在 `<html>` 上按 `style` 属性做子串匹配**：基座三条手机端键盘判定
   `body.is-phone:not(html:where([style*="--keyboard-height: 0px"], … ) body) …`
   等于告诉浏览器"任何元素的 style 变化都可能影响根节点" → 每次写 inline style 全文档重算（实测 11ms/次）。
   已用 `@media (pointer: coarse)` 包起来（桌面端本来就不可能命中，手机端判定不变）。

### 验收方式

```bash
node scripts/perf-probe.mjs /tmp/ob1144/app.css --tree 2000   # 或 npm run perf -- <app.css>
```

三行对照 `app`（原生）/ `theme`（当前构建），任一场景超过 `max(2ms, 原生×20)` 会 **exit 1**。
换基座后必须跑一遍；改定制层里任何带 `:has(` / `:hover +` / `[style*=` 的规则也要跑。

### 已知的"地板"（不必再折腾）

- 基座规则体量本身就比原生多 ~1100 条规则，编辑器每帧样式重算 ≈ 0.2~1.3ms（原生 ~0.2ms）。
- **笔记里有引用块时**，滚动每帧还要多 ~1.5ms：基座用
  `.HyperMD-quote:first-child, .cm-line:not(.HyperMD-quote) + .HyperMD-quote` 和
  `.cm-line.HyperMD-quote:has(+ .cm-line:not(.HyperMD-quote))` 给引用块首尾行做圆角，
  这两个选择器依赖兄弟/后继节点，删行插行都要重新判定。要抹掉它就得放弃引用块首尾圆角，暂不处理。
- 无头 Chrome 量到的绝对值和真机不同，看**相对倍数**，别看绝对值。

### 改视觉时的回归检查（合成 DOM 对比）

改动若声称"不影响外观"，用同一份 DOM 把旧/新 `theme.css` 先后注入，逐元素比
`getComputedStyle`（含 `::before/::after`）+ `getBoundingClientRect` + 整页截图逐像素；
同时用**同一份 CSS 连拍两张**做噪声对照（跨帧重绘会有假差异）。
2.0.1 实测 9 个场景（浅/深/透明/侧栏折叠/悬停功能区/演示模式/手机键盘收放）像素差异 0，
仅两处**有意**差异：非笔记视图（画布/图谱）激活时侧栏也会 8% 弱化；hover 模式下拖 tab 头不再禁用窗口拖拽。

---

## 变更纪律

- **只改 `src/`，改完必须重建并校验**：
  ```bash
  npm run build && npm run verify
  ```
  `verify` 会检查：产物与源是否一致（防忘构建）、大括号平衡、选择器改写残渣、`@settings` 元数据、`manifest`/`versions` 版本一致性、变量体检。
- 提交信息用 `fix(...)` / `refactor(...)` / `release: vx.y.z` 风格，中文说明，写清动机。
- 改完记得同步：代码提交 + （如涉及版本）tag + Release 三步都要。

## 「属性面板默认收起」为什么是 CSS 而不是设置项（⚠️ 已踩过两次坑）

Obsidian **没有**「属性面板默认收起」这个设置项（`app.js` 里设置默认值只有
`propertiesInDocument: visible / hidden / source`），而且它的「记忆」只在**阅读视图**生效：
`MarkdownView` 上有个全局静态 `collapseProperties`（默认 `true` = 收起），但只有阅读视图的加载路径
会 `setCollapse(它)`；**实时预览的 frontmatter 每次新建视图都是展开的** → 用户感受就是「每次都要手动点收起」。

OnePage 用 Style Settings 开关 `properties-collapsed`（`src/90-onepage.css` §12.1）在 CSS 层补上。
**当前实现 = 焦点机制**（`src` 里有完整注释）。

**对外说明（写在 @settings 的 description 里，注意 class-toggle 的描述只支持纯文本单行 ——
Style Settings 的 class-toggle 渲染走 `setDesc`，不解析 markdown，`\n` 也不会换行）**：

- 默认收起（只留「属性」标题栏）；点击属性卡片展开并保持；
- **再次点击卡片不会收起** —— 收起要点卡片以外的任意位置（点进属性行编辑不算）；
- 状态不记忆（换笔记/重启回到收起）；侧栏「属性」视图不受影响；
- Style Settings 会为 class-toggle 自动注册命令（`Toggle <title>`）→ 可绑快捷键随时切换。

- 默认隐藏 `.metadata-content`；点击属性卡片 → `.metadata-container`（Obsidian 给了 `tabindex="-1"`）获得焦点
  → `:focus-within` 成立 → 展开；点到别处失焦 → 自动收起；
- 收起态把 `.metadata-properties-heading` 设成 `pointer-events: none`，让点击**穿透到卡片本身**
  （否则点标题栏只会触发 Obsidian 自己的折叠开关，而那个开关的状态我们不用）；
- 展开态必须 `!important` 压掉 `display`/`height`/`overflow`，并恢复 `.metadata-property { display: flex }`
  （core 有 `.metadata-container.is-collapsed .metadata-property { display: none }`）；
- 作用域限定在正文：侧栏「属性」视图（`.workspace-leaf-content[data-type=file-properties]`）复用同一套 DOM/类，
  不限定会连它一起收起。

### ❌ 两次失败尝试（别再回头试）

1. **用 `:hover` 展开** —— 用户否：鼠标移开就缩回，晃动。
2. **用 `.is-collapsed` 反色显示**（借用 Obsidian 自己的点击开关，点标题栏切换）—— **不可靠**：
   markdown 视图的 `metadataEditor` 实例在「阅读视图 / 实时预览」之间是**同一个 DOM 复用**的，
   只要某篇笔记在阅读视图里被套用过收起状态（全局 `collapseProperties` 默认就是 true），
   切到实时预览就带着 `is-collapsed` 进来 → 反色后正好显示成展开。用户实测「总有些笔记打开是展开的」。

### 验证方法（可复现）

不要只靠合成 DOM 推测 —— 用 CDP 派发**真实鼠标点击**才能证明焦点链路：
`/tmp/cdp-click-test.mjs`（思路：headless Chrome 开 `--remote-debugging-port`，
`Input.dispatchMouseEvent` 点击收起后的标题栏区域，再读 `document.activeElement` 与
`.metadata-content` 的 computed display）。实测结论：
点击前 59px（只有标题栏）→ 点击后 137px（展开，`activeElement` = `.metadata-container`）→ 点正文失焦后回到 59px；
带 `is-collapsed` 残留的容器同样能正常展开。

### 属性面板里的多选药丸（aliases / cssclasses / tags）⚠️

core 有一条 **`.metadata-property-value .multi-select-pill { --pill-padding-x: 0; --pill-padding-y: 0 }`**
（Obsidian 的设计：属性面板里的 pill 贴住文字、看起来像纯文本）。它比定制层那条全局 `.multi-select-pill`
（`src/90-onepage.css`「标签 = 青色」章节）**特异性高**，而 OnePage 给这些 pill 加了青色底 + 圆角 →
**底色生效、内边距被归零** → 文字和 × 按钮直接贴着青色底边缘（用户反馈「底框和内容之间没有空隙」，
aliases / cssclasses 这种较长的值最明显）。

修法：在同章节里追加一条同特异性、后写的覆盖，把内边距还给属性面板内的 pill
（`.metadata-property-value .multi-select-pill { --pill-padding-x: 0.55em; --pill-padding-y: 0.2em }`）。
**Bases 表格/卡片里的 pill 不受影响**（core 那条归零规则不含 Bases 作用域），改这里不要去动 Bases 的规则。

验证手法：无头 Chrome 量「药丸盒子 vs 文字盒子的四个间隙」（`/tmp/probe-pill.mjs`），
修复前 文字左/下/×右 间隙全是 `0`，修复后为 `6.3 / 2.3 / 6px`，行高仍是 28px（不撑高行）。
