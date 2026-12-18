# docusaurus-plugin-steps

将 **Astro Starlight** 的 [`<Steps>`](https://starlight.astro.build/components/steps/) 组件移植、适配到 **Docusaurus**（在最新的 Docusaurus **3.10.2** 上测试通过）的插件。

安装后无需任何 import，即可在 Markdown/MDX 中直接书写带编号的分步列表：

```mdx
<Steps>
1. 第一步：安装依赖
2. 第二步：修改配置
3. 第三步：重新构建
</Steps>
```

渲染效果与 Starlight 一致：圆形步骤编号、连接编号的竖向引导线、首个内容块与编号对齐。

**新增交互**：点击任意步骤的圆形编号，该编号会以站点主题色填充（带平滑动画），再次点击恢复原状。状态只存在于当前页面内存中，**不持久化**——刷新页面后全部恢复原样。

## 特性

- **完整的 Starlight 语法**：单个 `<ol>` 有序列表、`start` 属性（`3. 开头` 自动从 3 计数）、首个内容块垂直对齐
- **点击高亮（本插件新增）**：点击步骤编号 → 主题色填充 + 缩放动画（0.2s），再点恢复；尊重 `prefers-reduced-motion`；刷新即重置
- **自动适配主题**：样式基于 Infima CSS 变量（`--ifm-*`），明/暗模式与站点主色自动生效
- **不与其他插件冲突**：**不占用 `MDXComponents` 全局组件表**（多个插件同时提供会互相整体遮蔽），而是通过嵌套 `MDXProvider` 合并注入，与注册全局组件的插件（quiz、组件包等）可任意顺序共存
- **构建期校验**：内容不是单个 `<ol>` 列表时，在构建阶段抛出与原版一致的清晰错误
- **零运行时依赖**：不引入 HTML 解析器，处理器为纯 React 子节点校验

## 要求

- Docusaurus **3.x**（基于 3.10.2 开发验证）
- `@docusaurus/theme-classic`（通常已通过 `preset-classic` 安装）——插件需要包装其 `MDXContent` 并读取其 `MDXComponents` 组件表，必须依赖它
- React 18 / 19

## 安装

本插件采用**纯手动安装**：不执行任何包管理器命令，插件文件夹直接放进站点仓库并随仓库提交——克隆到任何机器、或在 GitHub Actions 等 CI 上构建，都无需额外步骤。

### 第 1 步：复制插件文件夹到站点仓库

用文件管理器把**整个插件文件夹**复制到站点仓库内，仅需下面有注释的部分文件/文件夹，放入 `plugins/docusaurus-plugin-steps`：

```text
<站点仓库>/
├── plugins/
│   └── docusaurus-plugin-steps/   ← 本插件（整个文件夹）
│       ├── package.json           #   必需，插件入口为其中的 src/index.js
│       └── src/                   #   全部功能代码
├── docusaurus.config.js
└── package.json
```

> - **不要**放进站点的 `node_modules/`——它会被 `npm install` 清理，也不会随仓库提交；
> - **不要**用 `file:` 或绝对路径写进站点 `package.json` 的 `dependencies`——本机路径在其他机器和 CI 上不存在，会导致 `npm ci` 直接失败。

### 第 2 步：在 docusaurus.config.js 中注册（加一行）

```js
/** @type {import('@docusaurus/types').Config} */
const config = {
  presets: [
    [
      'classic',
      {
        docs: {sidebarPath: './sidebars.js'},
        // blog: false, pages: false 按需配置
      },
    ],
  ],
  plugins: ['./plugins/docusaurus-plugin-steps'],
};
module.exports = config;
```

> **写法说明**：Docusaurus 内部用 `createRequire(docusaurus.config.js 路径).resolve(插件字符串)` 解析——`./` 相对路径的基准就是**配置文件所在目录**，因此该字符串写法与官方文档常用的 `path.resolve(__dirname, 'plugins/...')` 写法完全等价。ESM 配置文件（`docusaurus.config.mjs`）中没有 `__dirname`，用字符串写法更简洁。

### 第 3 步：提交并验证

将插件文件夹与配置变更一并提交到仓库，重新构建站点，确认文档中的 `<Steps>` 正常渲染、点击编号有高亮动画即可。

> **顺序要求**：本插件必须排在 `@docusaurus/theme-classic` **之后**加载。
> - 使用 `preset-classic` + `plugins: [...]`（最常见）：天然满足；
> - 如果你在 `themes` 数组里显式写了 `'@docusaurus/theme-classic'`，请把本插件也放到 `themes` 中且排在其后。
>
> 顺序错误时构建会给出明确报错（或 dev 控制台输出 `[docusaurus-plugin-steps] ...` 警告）。

## 卸载

1. 删除站点仓库中的插件文件夹（如 `plugins/docusaurus-plugin-steps/`）；
2. 从 `docusaurus.config.js` 的 `plugins` 数组中移除 `'./plugins/docusaurus-plugin-steps'` 条目；
3. 删除所有文档中的 `<Steps>...</Steps>` 用法——组件已不存在，残留会导致构建报 `Expected component 'Steps' to be defined`；
4. 重新构建站点确认。

## 用法

```mdx
<Steps>
1. **准备**：安装依赖并检查配置
2. **执行**：运行构建命令
3. **验证**：打开页面确认渲染效果
</Steps>
```

- 步骤内容支持一切 Markdown：标题、代码块、链接、图片、表格……
- 从非 1 开头的编号（`start` 属性，等价于 Markdown 中以 `3.` 开始的列表）会自动正确计数；
- 第一步内的首元素（如 `### 小标题`）会自动与圆形编号垂直对齐（沿用原版行为）。

### 点击步骤编号（新增功能）

- 鼠标悬浮到圆形编号上显示手型光标；
- 点击编号：圆形以站点主题色（`--ifm-color-primary`）填充并轻微放大（0.2s 过渡动画）；
- 再次点击：恢复原始灰底样式；
- 各编号状态相互独立，可任意组合；
- **不记忆状态**：刷新页面 / 重新打开后全部恢复原状（不写入 localStorage，不影响 SEO 快照）。

## 工作原理

1. 插件通过 `getThemePath()` 提供 `src/theme/MDXContent`：包装 theme-classic 的 MDXContent，在**外层嵌套一个只含 `{Steps}` 的 `MDXProvider`**——`@mdx-js/react` 的 Provider 会将组件与外层上下文**合并**（`{...外层, ...本层}`），因此 `Steps` 与任何其他插件注册的组件同时生效、与加载顺序无关；
2. `<Steps>` 在渲染时校验子节点必须是**单个 `<ol>`**（通过实际生效的 `@theme/MDXComponents` 组件表做恒等映射，识别 theme-classic 对 `li` 等的包装），随后克隆该 `<ol>` 并注入 `role="list"`、`sl-steps` 类、计数偏移（`start`）与点击处理器；
3. 点击处理器挂在 `<ol>` 上做**事件委托**：确认命中的是直接子级 `<li>` 且坐标落在 `::before` 圆形内后，切换该 `<li>` 的 `.is-active` 类——填充与动画全部由 CSS 完成，无状态持久化。

> **为什么不占用 `MDXComponents`**：`MDXComponents` 是全局组件表，多个插件同时提供它时会**互相整体遮蔽**（后加载者丢弃前者的全部组件，Docusaurus 官方文档明确此限制）。本插件改走 `MDXProvider` 嵌套合并，与提供 `MDXComponents` 的插件可任意顺序共存。

## 限制与故障排查

- **必须安装 theme-classic**：否则 webpack 无法解析 `@theme-init/MDXContent`、`@theme/MDXComponents`（构建报 `Can't resolve`）。
- **`Steps is not defined` 构建失败**：插件加载顺序问题，见上文"顺序要求"。
- **构建报 `expects its content to be a single ordered list (<ol>)`**：`<Steps>` 里必须恰好包含一个有序列表（Markdown 的 `1. 2. 3.`），不能是无序列表、多个列表或纯文本。
- **`.md` 文件中不生效**：默认 `markdown.format: 'mdx'` 时 `.md` 也支持 JSX；若你配置了 `markdown.format: 'detect'` 或 `'md'`，请把内容放在 `.mdx` 文件中（或改回 `'mdx'`）。
- **swizzle 过 `MDXComponents`**：不影响本插件（本插件不占用该组件表）；你的 swizzle 文件正常展开原始组件即可。
- **swizzle 过 `MDXContent` 或另一个插件也包装 `MDXContent` 且加载在本插件之后**：会遮蔽本插件的包装层，dev 控制台会输出 `[docusaurus-plugin-steps] ...` 警告。swizzle 时请展开 `@theme-original/MDXContent`。
- **与其他插件的关系**：本插件只提供 `theme/MDXContent` 一个主题组件，不占用 `MDXComponents`、不修改 webpack 规则、不添加全局 JS，样式全部限定在 `.sl-steps` 内。

## 与原版（Starlight）的差异

- 新增**点击编号高亮**交互（`.is-active` + CSS 过渡），状态不持久化；
- 移除 Astro 专属部分：`Astro.slots.render`、`satteri` HTML 解析器（改为 React 子节点直接校验）；
- 样式从 Starlight 设计令牌（`--sl-*`）映射到 Infima（`--ifm-*`），明暗主题自动适配；
- 校验错误由 `AstroError` 改为普通 `Error`（构建期抛出，文案与原版一致）。

## 项目结构

```text
docusaurus-plugin-steps/
├── package.json                    # 包定义：入口 src/index.js；peerDependencies: react ^18 || ^19
├── README.md                       # 使用文档（本文件）
└── src/
    ├── index.js                    # 插件入口（CJS，仅 Node 加载，不参与打包）：
    │                               #   name / getThemePath() / getClientModules()
    ├── check-registration.js       # 客户端启动自检：若 theme/MDXContent 包装层被遮蔽则输出明确报错
    ├── theme/
    │   └── MDXContent/
    │       └── index.js            #   包装 theme-classic 的 MDXContent，外层嵌套
    │                               #   <MDXProvider components={{Steps}}>（与外层上下文合并，
    │                               #   不占用 MDXComponents，不与其他插件冲突）
    ├── components/                 # 组件层（ESM，被打包进客户端）
    │   ├── Steps.js                #   <Steps> React 组件：校验单个 <ol>、注入属性、点击委托
    │   └── styles.css              #   样式（Starlight 原版移植 + 点击高亮动画，--sl-* → Infima --ifm-*）
    └── lib/
        └── type-map.js             #   从主题组件表构建 反向查找 Map<组件引用, 标签名>
```

> **模块格式约定**（源于 FileTree 插件移植时踩过的坑，详见 `file-plugin/ai.md`）：
> - `src/index.js` 是唯一 **CJS** 文件——只在 Node 侧被 `require`，从不打包；
> - `src` 下其余文件全部为**纯 ESM**——它们会被 Docusaurus 的 babel 转译，CJS 的 `module.exports` 与 babel 注入的 ESM helper import 冲突会导致客户端水合失败。

## 致谢与许可

- 组件逻辑与样式移植自 [Astro Starlight](https://github.com/withastro/starlight) 的 `<Steps>`（MIT License © Astro Starlight contributors）；
- 本插件以 MIT License 发布。
