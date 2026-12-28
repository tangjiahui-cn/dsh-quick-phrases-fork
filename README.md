<p align="center">
  <img src="icon.svg" alt="dsh-quick-phrases-fork 图标" width="96" height="96">
</p>

<h1 align="center">dsh-quick-phrases-fork</h1>

<p align="center">给 DeepSeek Harness 的输入框加一排可自定义的快捷短语按钮。</p>

[![CI](https://github.com/tangjiahui-cn/dsh-quick-phrases-fork/actions/workflows/ci.yml/badge.svg)](https://github.com/tangjiahui-cn/dsh-quick-phrases-fork/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/tangjiahui-cn/dsh-quick-phrases-fork)](https://github.com/tangjiahui-cn/dsh-quick-phrases-fork/releases)
[![npm](https://img.shields.io/npm/v/dsh-quick-phrases-fork?logo=npm)](https://www.npmjs.com/package/dsh-quick-phrases-fork)
[![License: MIT](https://img.shields.io/github/license/tangjiahui-cn/dsh-quick-phrases-fork)](LICENSE)

把「继续」「提交」「推送」「发版」这类常用文本放在输入框旁，点一下就能直接发送或填入。按钮显示名称与真正发送的内容分开编辑：按钮可以很短，发送内容可以很长。

![快捷短语行](docs/images/row-dark.png)

> [!NOTE]
> 文档截图是 `test/preview.mjs` 使用真实组件和宿主主题 token 渲染出的界面示意图，不是真机截屏；实际界面以运行中的 DSH 为准。

## 功能

- **一键发送或填入**：默认直接发送；也可改为只把短语填入输入框。输入框已有文字或附件时，改为在光标处插入，不覆盖正在写的内容。
- **全局 / 项目两级**：全局短语所有会话可见，项目短语只在当前项目出现。短语行默认项目在前、全局在后；每个项目可选择合并或项目优先。相同的全局与项目短语会合并显示，并支持逐条复制或转移到另一级。
- **三个显示位置**：输入框下方（默认）、输入框上方、工具行右侧。
- **四种短语行形态**：整排、按钮组、收成胶囊、彻底隐藏；可手动收起，也可在输入时自动收起。
- **窄屏自适应**：按真实可用宽度依次舍弃尾部内容；也可改为换行或横向滚动。常显短语不会被数量上限或窄屏舍弃。
- **每条短语可调**：支持 30 个内置图标或任意 emoji；按钮密度、内容、边框、最多显示条数、超出方式、管理入口和收起按钮均可配置。
- **两标签设置页**：「短语」标签负责全局 / 项目管理；「显示与交互」标签提供实时行预览、十一项设置、按需说明、单项重置和两步确认的全部重置。修改即时生效，Host Config 可作为初始值。
- **插件详情页设置入口**：插件管理器的「快捷短语」详情页中，「设置」标签复用同一设置页，数据仍保存在本地。
- **本地优先、零构建**：客户端是一个纯 `client.js`，没有构建步骤，也没有第三方客户端依赖；短语和设置保存在本机 `localStorage`。

## 安装

支持 DSH 桌面端或 Web 端，兼容版本为 `^0.2.2-rc.3 || ^0.3.0-rc.1 || ^0.4.0-rc.1`，即 0.2.2-rc.3–0.2.x、0.3.0-rc.1–0.3.x 及 0.4.0-rc.1–0.4.x。客户端没有构建步骤；Host 侧只依赖 DSH 自带的 `@deepseek-ai/schemastery` 校验配置。

### 从 npm 安装

```bash
dsh plugin --profile <你的 profile> add dsh-quick-phrases-fork
```

安装后重启 DSH，或在会话页按 `Ctrl+R`。升级时把 `add` 换成 `update dsh-quick-phrases-fork`。

### 从插件市场安装

在 DSH 中打开 **Plugins → Discover → Index sources**，添加：

```text
https://raw.githubusercontent.com/tangjiahui-cn/dsh-quick-phrases-fork/main/index.json
```

然后在 Discover 中搜索「快捷短语」并安装。

### 从本地目录安装

在 DSH 中打开 **Plugins → Add plugin**，选择本仓库目录；或让 DSH 中的 Agent 执行：

```text
plugin_manager install_bundle target=/path/to/dsh-quick-phrases-fork
```

本地目录以 `link:` 方式安装，修改 `client.js` 后通常只需重载页面，不必重装。

> [!IMPORTANT]
> 三种方式安装的是同一个 bundle，不要同时安装多份；从一种方式切换到另一种之前，先卸载旧的那份。

## 快速上手

1. 打开 **设置 → 快捷短语**。
2. 在「短语」标签选择「全局」或「项目」，新增、编辑、拖动排序、选择图标，或切换单条短语的显隐、常显、复制 / 转移。
3. 在「显示与交互」标签调整显示位置、行形态、点按行为、密度、最多显示等设置，顶部预览会立即反映效果。
4. 短语行右侧的齿轮可以打开同一页；也可以在设置中把管理入口隐藏。

界面文案跟随 DSH 的语言设置，目前提供简体中文、English、Español、Français、Deutsch、Русский、Português 七种语言。

![管理页（示意图 · 深色）](docs/images/manager-dark.png)

![输入框有草稿时自动收起（示意图）](docs/images/folded-dark.png)

## 文档

| 文档 | 内容 |
| --- | --- |
| [使用说明](docs/DETAIL.md) | 完整功能与操作说明 |
| [显示参考](docs/DISPLAY.md) | 显示位置、四种形态、自动收起与窄屏降级 |
| [配置参考](docs/CONFIGURATION.md) | 十一项设置的取值、默认值、存储键与 Host Config |
| [实现说明](docs/ARCHITECTURE.md) | 插槽、数据层、样式、测试与兼容性说明 |

使用说明还提供 [English](docs/DETAIL.en.md)、[Deutsch](docs/DETAIL.de.md)、[Español](docs/DETAIL.es.md)、[Français](docs/DETAIL.fr.md)、[Português](docs/DETAIL.pt.md)、[Русский](docs/DETAIL.ru.md) 版本。

## 数据与隐私

短语和设置按 DSH 站点保存在浏览器 `localStorage` 中，换机器或清空站点数据后会丢失。全部 16 个存储键及默认值见 [配置参考 · 存储键](docs/CONFIGURATION.md#存储键)。

客户端不访问外部网络、不读写文件、不执行 `eval` 或外部命令。唯一的同源请求是读取 Host 配置路由 `/plugins/dsh-quick-phrases-fork/config`，作为从未修改过的设置的初始值；读取失败时静默回退到内置默认值。短语是纯文本，不解析变量，也不执行命令。

## 开发

无需构建，直接运行测试：

```bash
node --check client.js
node --check index.js
node test/smoke.mjs
node test/preview.mjs
node test/preview.mjs --shot
```

`smoke.mjs` 用最小 React 和模块加载器替身运行真实 `client.js`。`preview.mjs` 把真实组件渲染成 HTML；加 `--shot` 时会尝试用 Playwright 缓存中的无头 Chromium 截图，可用 `DQP_CHROME=/path/to/chrome` 覆盖浏览器路径，用 `DQP_ASAR` 覆盖 DSH 安装路径。

主要文件：

```text
client.js             客户端插件逻辑与全部界面
index.js              Host 侧 Config schema 和只读配置路由
cordis.patch.yml      bundle 插件行
locale/*.json         插件管理器的标题、描述与详情（七种语言）
docs/                 使用、显示、配置与实现文档
docs/images/          由 preview.mjs 生成的界面示意图
test/smoke.mjs        行为测试
test/preview.mjs      预览与截图
```

截图与隐私审图规范见 [docs/images/README.md](docs/images/README.md)。

---

[MIT](LICENSE) © 2026 tangjiahui-cn · 欢迎到 [GitHub 仓库](https://github.com/tangjiahui-cn/dsh-quick-phrases-fork) 点个 Star。
