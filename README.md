# 对话编辑器（Dialog Editor）

面向游戏策划/剧本创作者的桌面端对话创作工具。本阶段实现**文本视图链路的完整闭环**：用类 Inky 的纯文本语法编写剧本，手动编译为内存数据模型（DataModel），并在 DataModel 与文本之间双向转换，打通 `.dlg` / `.dlg.script` 文件的打开与保存。（Flow 流程图视图不在本阶段范围。）

## 技术栈

- Electron + React + TypeScript
- 构建：electron-vite + Vite 5
- 文本编辑器：CodeMirror 6（自定义语法高亮）
- 状态管理：zustand
- 样式：Tailwind CSS 3
- 测试：Vitest

## 开发与运行

```bash
npm install      # 安装依赖
npm run dev      # 开发模式（启动 Electron + 热更新）
npm run build    # 生产构建（主/预加载/渲染三端）
npm run typecheck# 类型检查
npm test         # 运行单测与往返一致性测试
```

## 目录结构

```
electron/                 # 主进程
  main.ts                 # 窗口创建、IPC 注册
  preload.ts              # contextBridge 暴露受控 fileAPI
  ipc/fileHandlers.ts     # .dlg / .dlg.script 文件读写
src/
  App.tsx                 # 应用外壳（顶部栏 + 文件面板 + 编辑区 + 状态条）
  components/
    FileExplorer.tsx      # 文件管理面板（新建/删除/重命名/脏标记）
    EditorPane.tsx        # CodeMirror 容器，与 store 双向绑定
  editor/
    codemirrorSetup.ts    # 编辑器配置：行号、深色主题、快捷键、错误行高亮
    dialogLanguage.ts     # 类 Inky 语法高亮
  core/                   # 纯 TS 核心逻辑层（零 UI / Electron 依赖）
    types.ts              # 类型定义
    DataModel.ts          # 运行时单一真相源（正/反向引用自动维护）
    parser.ts             # 文本 → DataModel（递归下降 + 缩进栈）
    renderer.ts           # DataModel → 文本（带缩进还原）
    serializer.ts         # DataModel ↔ .dlg JSON
    textMapper.ts         # 节点 ID ↔ 行号映射
    idGenerator.ts        # 节点 ID 生成（前缀_自增）
  state/
    useEditorStore.ts     # 编辑器状态与文件链路编排
tests/core/               # Parser 单测 + 往返一致性测试
```

## 编译与保存流程

- **编译（Ctrl+Enter / 保存时触发）**：`parse(文本)` → 成功则更新 DataModel；失败则保留错误并在状态条/错误行提示。
- **保存（Ctrl+S）**：始终落盘 `.dlg.script`（脚本原文）；仅在编译成功时写入 `.dlg`（结构 JSON）。
- **加载**：优先读取 `.dlg.script` 原文；若仅有 `.dlg`，则反序列化后 `render` 回填编辑器（即"DataModel → 文本"机制）。

## 与设计文档的一处补充

为保证「DataModel → 文本」对分支收束（`-` / `--`）的**无歧义还原**与往返一致性，在分支节点上新增了可选字段 `merge_id`，指向其收束节点。该字段同时写入 `.dlg`，由解析器在遇到收束符时自动写入；运行时反向引用 `incoming` 与节点 `type` 仍不写入 `.dlg`（加载时分别重建/推断）。

> 注：本阶段不实现 Flow 视图，故 `TextMapper.shiftLines`（Flow → 文本增量同步）与设计文档 4.8 中针对 Flow 的锁定逻辑暂作接口预留。
# -2.0
