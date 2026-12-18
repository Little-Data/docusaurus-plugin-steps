# AI 开发日志：Starlight `<Steps>` 移植 Docusaurus 的问题与解决方案

> 项目：`docusaurus-plugin-steps`（E:\Desktop\Steps-plugin）
> 源组件：`@astrojs/starlight/dist/user-components/Steps.astro`
> 目标环境：Docusaurus **3.10.2**（开发时最新版）+ preset-classic；测试站 React 18、实际站点 React 19 + rspack bundler
> 站点插件共存实测：quiz-plugin、image-viewer、toc-mobile、docusaurus-plugin-file-tree
> 日期：2026-12

---

## 一、方案调研阶段的问题

### 问题 1：组件如何注入 MDX 全局作用域？

**问题**：Docusaurus 没有"全局注册 MDX 组件"的官方插件钩子，如何让 `<Steps>` 在所有 MDX 中免 import 使用？

**排查/验证过程**：
- 参考 `file-plugin/ai.md` 的成熟结论：不占用 `MDXComponents` 全局组件表（多插件提供会互相整体遮蔽），改走 `getThemePath()` + 包装主题组件 + 外层嵌套 `MDXProvider`（`@mdx-js/react` 合并语义 `{...外层, ...本层}`）。
- **曾调研 rehype 构建期注入**（`configureWebpack` 篡改 mdx-loader 的 `rehypePlugins`），最终放弃：
  - `createMDXLoaderRule` → `normalizeOptions` → `createProcessors` 在**内容插件初始化时**就执行（`plugin-content-docs/lib/index.js` 顶层 `await createDocsMDXLoaderRule()`），processor 的 `rehypePlugins` 数组在那一刻已 spread 定型——`configureWebpack` 阶段再注入**太晚**；
  - 站点级 `markdown.*` 配置没有用户插件挂载点（`processor.js` 只读 `options.rehypePlugins`，来自内容插件配置）；
  - `markdown.preprocessor` 虽是站点级钩子，但操作**原始字符串**，无法做结构化校验（代码块里的 `<Steps>` 示例会被误改写）。
- 结论：回到组件方案（本插件最终形态见问题 2）。

**最终方案**：初版包装 `theme/MDXContent`（file-tree 同款），后因与 file-tree 冲突改为包装 **`theme/Layout`**，详见 §二。

### 问题 2：`theme-fallback` 会污染 `@theme-init` 别名

**问题**：包装任何主题组件都得选"内层原件"的引用方式。`@theme-init/X` 的语义是什么？

**源码依据**（`packages/docusaurus/src/webpack/aliases/index.ts`）：

```ts
// createThemeAliases(): 别名栈 = [theme-fallback, ...插件主题, 用户src/theme]
if (aliasKey in aliases) {                 // 第二个提供者遮蔽第一个时
  const initAlias = `@theme-init/${componentName}`;
  if (!(initAlias in aliases)) {           // 只设置一次 → 指向【第一个】提供者
    aliases[initAlias] = aliases[aliasKey]!;
  }
}
aliases[aliasKey] = alias;                 // @theme = 最后一个提供者
```

**实测 theme-fallback 目录**（`@docusaurus/core/lib/client/theme-fallback/`）：
`Error / Layout / Loading / NotFound / Root / SiteMetadata / ThemeProvider` —— **有 Layout、没有 MDXContent**。

**推论（决定了两个关键选择）**：
1. `@theme-init/MDXContent` = theme-classic 的（fallback 没有）→ file-tree 的 MDXContent 包装成立；
2. `@theme-init/Layout` = **theme-fallback 的 Layout**（不是 theme-classic 的！）→ 包装 Layout 时**不能** import `@theme-init/Layout`，否则整站失去 theme-classic 的 Layout（导航栏/页脚全丢）。

**解决方案**：包装 Layout 时**深层导入** theme-classic 的原件：

```js
import Layout from '@docusaurus/theme-classic/lib/theme/Layout/index.js';
```

（实测 theme-classic `package.json` **没有 `exports` 字段** → 子路径深层导入可用；`lib/theme/Layout/index.js` 存在。）

---

## 二、核心问题：与 file-tree 插件的 MDXContent 互相遮蔽

**问题**：实际站点同时装 `docusaurus-plugin-file-tree`（包装 `theme/MDXContent`）和本插件。两者都包装同一主题组件时——按 §一问题2 的源码，`@theme-init` 永远指向**第一个**提供者（theme-classic），**中间层不可达**：

```
@theme/MDXContent      = 后加载者（本插件）
@theme-init/MDXContent = theme-classic（第一个）
本插件包装层 import @theme-init → 直接拿到 theme-classic
→ file-tree 的包装层被整体绕过 → FileTree 组件丢失
```

无论插件顺序谁先谁后，**先加载者的包装层必死**（这推翻了 file-plugin/ai.md §七 中"两个 MDXContent 包装可嵌套"的推测——那条未经双包装实测）。

**解决方案（已实测）**：本插件改为包装 **`theme/Layout`**——与 file-tree 的 MDXContent 是链路上**不同位置**的两个组件，互不遮蔽：

```
链路：用户 swizzled src/theme/Layout（展开 @theme-original/Layout）
    → 本插件 StepsLayout（嵌套 MDXProvider {Steps}）
    → theme-classic Layout（深层导入）
    → ... → MDXContent（file-tree 包装层原样保留）→ 渲染
```

**连带修改**（3 个文件，最小化）：
1. 新增 `src/theme/Layout/index.js`（深层导入 theme-classic Layout + MDXProvider）；
2. 删除 `src/theme/MDXContent/index.js`（冲突源）；
3. `check-registration.js` 自检目标换为 Layout（见问题 4）。

**验证**：实际站点同一页面同时渲染 `<Steps>` 与 `<FileTree>`（`build/ASS_File_Structure_and_Effects/index.html` 含 `sl-steps` + `file-tree`），构建通过、自检零警告。

**经验**：
- `@theme-init` 只在**发生遮蔽时**创建且只指向**最初**提供者——"包装链"只有首尾可达，**中间层不可达**；两个插件包装同一组件 = 必然死一个，与加载顺序无关；
- 换一个**没人占用的祖先组件**（Layout）即可解耦；注入点的选择要先数一遍"谁还提供这个组件"（查各插件 `src/theme` 目录 + theme-fallback 清单）；
- 站点 swizzled Layout 必须展开 `@theme-original/Layout`（本插件正是通过它挂进链路）；不展开的 swizzle 会绕过本插件（由构建期报错兜底，见问题 4）。

---

## 三、rspack 循环初始化：`Cannot access '__rspack_default_export' before initialization`

**现象**：改包装 Layout 后真实站点 `npm run build` 失败，SSG 阶段抛：

```
ReferenceError: Cannot access '__rspack_default_export' before initialization
  at Object.A (server.bundle.js:55134:13)
  ... 75843(Steps.js) → 7692(本插件Layout包装) → 7112(@theme/Layout=用户swizzle)
  → 13122(@theme/Error) → 85444(ErrorBoundary) ...
```

**排查（直接读构建产物，比猜快）**：错误栈给了 bundle 行号/列号 → 用 `ReadAllLines` 精确读 `build/__server/server.bundle.js` 对应行，立刻看清整条 require 链：

1. 用户 swizzled `MDXComponents.js`（模块 94578）初始化中；
2. 其初始化链 → `ErrorBoundary` → `@theme/Error`（源码里 `import Layout from '@theme/Layout'`）→ 用户 swizzled Layout → `@theme-original/Layout`（= 本插件）→ `Steps.js`；
3. `Steps.js` **模块顶层**执行 `buildTypeMap(Original)` → 读取 94578 的 default getter → 该模块尚未初始化完 → TDZ。

**根因**：rspack 把 ESM import 编译成模块顶层的 `var x = __webpack_require__(id)`——**require 本身循环是安全的**（返回进行中的 exports 对象），炸的是**模块顶层对导出值的取用**。

**解决方案**：`@theme/MDXComponents` 的读取**延迟到首次渲染**：

```js
let cachedTypeMap = null;
function getTypeMap() {
  if (!cachedTypeMap) cachedTypeMap = buildTypeMap(Original);
  return cachedTypeMap;
}
// resolveTag() 内部调用 getTypeMap()，只在 Steps() 渲染时执行
```

**经验**：
- 被打包进客户端的插件文件：**顶层只许 import，不许顶层取用可能处于循环中的模块导出**（函数体/惰性缓存里取用安全）；
- 定位循环初始化最快路径：**按错误栈行号直接读 bundle 源行**，一眼看到完整 require 链（file-plugin ai.md 的教训——压缩产物静态分析要锚定模块边界，这里行号本身就是锚）；
- 循环的"绕行路径"可能藏在别的插件里（本例是 `@theme/Error` 引 `@theme/Layout`），与自己的直觉链路无关。

---

## 四、check-registration 自检误报（swizzle 场景）

**问题**：构建成功但控制台/构建日志输出：

```
[docusaurus-plugin-steps] <Steps> is not available in MDX: the theme/Layout wrapper is being shadowed...
```

**根因**：站点 swizzle 了 `src/theme/Layout` → `@theme/Layout` = 用户的 wrapper（无 `__stepsPlugin` 标记），而本插件的标记在 `@theme-original/Layout` 上——检查位置错了，**包装链其实完好**（用户 wrapper 展开了 original）。

**解决方案**：同时检查两个别名，任一命中即通过：

```js
import ActiveLayout from '@theme/Layout';
import OriginalLayout from '@theme-original/Layout';
const active = ActiveLayout?.__stepsPlugin;
const chained = OriginalLayout?.__stepsPlugin;   // swizzle 展开 original 时走这条
if (!active && !chained) console.error('...');
```

**盲区与兜底**：swizzle **不展开** original 的情况客户端检不出来（无法反查模块 import 关系）——但此时 `<Steps>` 直接不可用，**构建期**会报 `Expected component 'Steps' to be defined`，错误足够明确。

**经验**：swizzle 会把 `@theme/X` 指向站点文件，自检标记必须放在**所有可达路径**上（active 或 original）；检测不到的场景要保证有构建期报错兜底。

---

## 五、`start` 属性计数偏移失效

**现象**：`<ol start=3>` 正常渲染 `start=3` 属性，但 `--sl-steps-start: 2` 的 style 没输出 → CSS counter 从 0 起算，显示 1、2 而非 3、4。

**根因**：原版检查 `typeof root.props.start === 'number'`，而 MDX 管线传过来的 `start` 是**字符串** `"3"`（hast 属性 → JSX props 的类型转换未保持 number）。

**解决方案**：number 与"非空数字字符串"都接受：

```js
const start = root.props.start;
if (typeof start === 'number') { /* start - 1 */ }
else if (typeof start === 'string' && start.trim() !== '' && Number.isFinite(Number(start))) {
  /* Number(start) - 1 */
}
```

**经验**：跨管线（markdown → hast → JSX → React props）的属性类型不可假设，宽松解析 + 构建产物里直接 grep 输出验证。

---

## 六、校验错误：测试数据必须符合组件契约

**现象**：测试文档把 `### 小标题` 直接写在 `<Steps>` 下（没包进列表项），构建报：

```
The `<Steps>` component expects its content to be a single ordered list (`<ol>`) but found multiple child elements: `<h3>`, `<p>`, `<h3>`, `<p>`.
```

**结论**：这不是 bug——构建期校验按原版 Starlight 语义工作（错误文案、hint 链接逐字一致，`AstroError` → 普通 `Error`）。修正测试数据（标题放进 `1.` 列表项内）后通过。

**经验**（复用 file-plugin 教训）：垃圾进垃圾出；校验报错先对照原版契约检查自己的测试数据，报错文案正确恰恰说明移植到位。

---

## 七、嵌套 `<FileTree>` 与多列表合并（用户需求驱动的算法重写）

### 问题 A：FileTree 作为列表的兄弟节点 → 原版校验直接报错

**现象**：

```mdx
<Steps>
1. ...
3. 33333333333

  <FileTree>          <!-- 2 空格缩进 < 列表内容列(4) → 解析为列表的兄弟节点 -->
  ...
  </FileTree>
</Steps>
```

MDX 子节点 = `[ol, FileTree]` → 原版"必须恰好单个 ol"校验抛 `found multiple child elements`。

### 问题 B：FileTree 夹在步骤 3 和 4 之间 → 解析成**两个 `<ol>`**

```mdx
3. 33333333333
  <FileTree>...</FileTree>
4. 44444444          <!-- 空行 + 缩进变化 → 列表中断，4. 开新列表 -->
```

子节点 = `[ol(1-3), FileTree, ol(4)]` → `ols.length = 2` → 报错。

### 问题 C（实现期崩溃）：`Cannot read properties of undefined (reading 'children')`

**根因**：`React.Children.toArray(ol.props.children)` 的结果**可能含字符串节点**（不只元素），`lis[lis.length - 1]` 取到字符串 → `.props` 为 undefined。

**修复**：所有取 li 的地方 `.filter(React.isValidElement)`。

### 解决方案（通用算法，替换"恰好一个 ol"的硬校验）

```js
// 1. 校验放宽为：必须【至少一个】ol（无 ol 时保留原版三种错误文案）
// 2. 单次遍历子节点：
//    - 每遇到一个 ol → 把它的 li 依次收入连续步骤数组（CSS counter 自然续号 1..N，合并天然成立）
//    - ol 之间的非列表内容（FileTree 等）→ 挂到【前一个步骤】的 li 内
//    - 列表之后的尾随内容 → 挂到最后一个步骤；完全无列表时的内容 → 原样渲染在前
// 3. 重新打 key（`steps-extra-${i}-${j}`）避免跨容器移动后的 React key 冲突
// 4. 只装饰【第一个】ol（role/class/start 偏移/onClick），后续 ol 的 li 并入其中
```

**渲染效果**：FileTree 视觉上属于它跟随的那一步（与步骤内容左对齐，共享引导线），后续步骤编号连续。

**验证**：实际站点构建通过；产物 HTML 单个 `<ol class=sl-steps>`、4 个步骤 li、FileTree 位于第 3 步 li 内、第 4 步紧随其后（位置断言 `p3 < file-tree < p4`）。

**经验**：
- Markdown 的缩进/空行会把"一个列表"拆成多个列表——**不要假设文档结构与用户心智一致**，按"至少一个 ol + 容错合并"设计；
- 校验错误信息保留原版文案（用户体验一致），行为上按需求放宽（原版在此场景会直接抛错，Starlight 自己也不支持）。

---

## 八、引导线（guideline）系列问题与解法

原版 `.sl-steps > li::after` 是连接编号圆圈的竖线：`top: bullet+margin`、`bottom: margin`。逐个问题：

### 8.1 中间"仅标题"步骤看不到引导线

**根因**：仅标题的 li 高度 = `min-height` 34px，线区间 = `[34, 34-6]` → **负长度**，圆圈之间断开。

**修复**：线尾**延伸进下一步**，下一步的圆圈（绘制顺序在后）自动盖住延伸端：

```css
.sl-steps > li::after { bottom: calc(-1 * var(--bullet-margin)); }
```

### 8.2 最后一步：仅标题 → 不要悬空线；有内容 → 显示线

```css
/* 最后一步没有下一步可连 → 线收在步骤底部 */
.sl-steps > li:last-child::after { bottom: var(--bullet-margin); }
/* 最后一步只有首行标题（:only-child 只看元素节点，文本/空白不影响）→ 不画线 */
.sl-steps > li:last-child:has(> :only-child)::after { content: none; }
```

"有内容"= 标题下还有任何块（第二段/代码块/FileTree）→ 不满足 `:only-child` → 线照常显示。`<Steps>` 单步骤场景（既 first 又 last）各规则叠加结果仍正确。

### 8.3 仅标题步骤空隙太小（线只有 6px）

```css
/* 只给"仅标题"的步骤加大呼吸空间：34px → 46px，线 6px → 18px */
.sl-steps > li:has(> :only-child) {
  min-height: calc(var(--bullet-size) + var(--bullet-margin) + 0.75rem);
}
```

`min-height` 只在自然高度更矮时生效——标题折行、有内容的步骤不受影响。

### 8.4 首步引导线与圆圈之间有缝

```css
/* 首步线直接贴住圆圈（与编号数字无关，start=3 同样生效） */
.sl-steps > li:first-child::after { top: var(--bullet-size); }
```

中间步骤保留原版 6px 呼吸空隙（圆圈上下的节奏感），只有首步顶格。

### 8.5 点击激活后引导线画到圆圈上

**现象**：点击编号（主题色填充）后，线头出现在放大的圆圈表面（用户截图圈出）。

**根因**：
- 激活态 `transform: scale(1.1)` → 圆圈 28px → 30.8px，底部下探到 ~30.8px；
- 首步线从 28px 开始 → 与圆圈重叠 2.8px；
- 同一 li 内 `::after`（线）在 `::before`（圆）**之后**绘制 → 线压在圆上。

**修复**（层叠上下文隔离 + 圆圈置顶）：

```css
.sl-steps > li { z-index: 0; }        /* li 成为层叠上下文，绘制单元按树序排列 */
.sl-steps > li::before { z-index: 1; } /* 圆圈永远画在线之上 */
```

**验证**：激活后截图圆圈表面干净；线仍从圆圈底部相连。

**经验**：
- 绝对定位伪元素的绘制顺序 = 树序（`::before` 先、`::after` 后）——任何"前者盖后者"的需求要显式 z-index；
- 给 li 加 `z-index: 0` 把 z-index 收进各 li 内部，避免圆圈的 z-index 泄漏到页面级与其他定位元素比大小。

### 8.6 度量方法（通用）

- 引导线长度无法直接读 → 用 `getComputedStyle(li, '::after')` 的 `top`/`bottom`（已解析 px）+ li 高度反算：`len = h - top - bottom`（`content: none` = 隐藏）；
- **过渡动画期间读值会拿到中间态**——点击后立刻读 background 是灰的（默认色与主题色之间），等 400ms 再读（file-plugin ai.md 同款教训）；
- `getComputedStyle(li, '::before').width` 可可靠解析伪元素盒尺寸（点击命中区域检测依赖它，实测 28px ✓）。

---

## 九、多个 `<Steps>` 贴在一起（边距）

**现象**：相邻两个 `<Steps>` 块之间只有 16px，而圆圈直径 28px——首尾圆圈视觉上贴住。

**实测**：`.sl-steps` 计算值 `margin-top: 0`（被站点对 ol 的默认规则压掉）、`margin-bottom: 16px`。

**修复**：

```css
.sl-steps { margin-block: 1.5rem; }   /* 24px，特异性(0,1,0) 覆盖站点 ol 规则 */
```

**验证技巧（不改动用户文件）**：浏览器里 `ol.cloneNode(true)` 插到原 ol 后面，量两者的 `getBoundingClientRect()` 间距 = 24px ✓（相邻块 margin 合并取最大值，两头都是 24px → 实际间距 24px）。

**经验**：改 margin 后要**实测计算值**（可能有更高特异性的站点规则），克隆节点模拟目标场景比往用户文档里塞测试内容干净。

---

## 十、安装方式与文档（沿用 file-plugin 结论）

- **纯手动安装**：复制文件夹到 `plugins/docusaurus-plugin-steps` + 配置加一行 `plugins: ['./plugins/docusaurus-plugin-steps']`（相对字符串写法 = `path.resolve(__dirname, ...)`，基准是配置文件目录）；
- 不写 `file:` 依赖、不出现本机绝对路径，随仓库提交、CI 零配置；
- README 明确：不占用 `MDXComponents`、只提供 `theme/Layout`、与 file-tree（`MDXContent`）/quiz（`MDXComponents`）实测共存。

---

## 十一、环境与调试经验汇总

1. **读构建产物定位问题**：`build/__server/server.bundle.js` 按错误栈行号直接读源行，循环链一目了然（比在源码里猜快一个量级）。
2. **create-docusaurus 非交互参数**：`npx create-docusaurus@latest <name> classic -j -p npm`（`-j` JS 模板、`-p npm` 免交互选包管理器）。
3. **PowerShell 引号地狱**：命令里嵌正则/带 `"` 的字符串频繁解析失败——复杂脚本写进文件或简化字符串，别硬嵌。
4. **`node -e` 嵌套模板/HTML** 同样容易引号翻车——放弃内联实验，**直接用构建产物验证**往往更快。
5. **浏览器调试**：
   - tab ID 会失效（关闭/跨会话）→ `tabs.list()` 拿新 ID；
   - 过渡动画/主题切换后立即读值 = 中间态 → `wait({delayMs})` 后再读（Code Mode 无 `setTimeout`，用浏览器工具自带 wait）；
   - 合成 `MouseEvent`（带真实 `clientX/clientY`）可完整触发 React 委托点击——坐标要按命中区域算（本插件点击检测依赖坐标落在圆内）。
6. **后台服务**：`docusaurus serve` 给足 timeout（600s 到点被 SIGTERM）；`Shell.NotFoundError` = shell 会话失效，重开即可，服务死了不影响已完成的构建产物。
7. **构建期校验 vs 运行期**：组件校验在 SSG 渲染时抛错（构建失败），错误文案与原版一致——这本身就是功能验证的一部分。
8. **状态不持久化是需求**：`is-active` 只存在于 DOM，刷新即重置（不写 localStorage）；主题切换触发 React 重渲染可能顺带清掉高亮——与"不记住状态"的语义一致，可接受。
9. **多插件共存的排查顺序**：先列每个插件的 `src/theme` 目录 → 对照 theme-fallback 清单 → 推导 `@theme`/`@theme-init`/`@theme-original` 三个别名各指向谁 → 找出没人占用的注入点。

---

## 十二、最终验证结果

| 验证项 | 结果 |
| --- | --- |
| `docusaurus build`（3.10.2，测试站 + 实际站点） | ✓ 通过 |
| 与 file-tree（MDXContent）/ quiz（MDXComponents）共存 | ✓ 同页同时渲染 `<Steps>` + `<FileTree>`，自检零警告 |
| SSG 结构（与 Starlight 一致） | ✓ `<ol class=sl-steps role=list>`，start 偏移 `style=--sl-steps-start:2` |
| 点击编号高亮 | ✓ 主题色填充（`--ifm-color-primary` #25c2a0）+ 0.2s 过渡/缩放，再点恢复，内容区点击不误触发 |
| 刷新重置 | ✓ 无状态持久化 |
| 明/暗模式 | ✓ Infima 变量自动切换，截图验证 |
| 嵌套 FileTree（末尾 / 步骤之间） | ✓ 合并列表、挂到对应步骤、编号连续（产物位置断言） |
| 引导线：中间仅标题 / 最后仅标题 / 最后有内容 | ✓ 18px 连接线 / 无线 / 184px 线 |
| 首步线贴圆圈、激活态线不压圆 | ✓ 实测 top=28px=圆高；激活截图圆面干净 |
| 相邻 `<Steps>` 间距 | ✓ 24px（克隆实测） |
| 控制台错误 | 0 |
