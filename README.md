# zeta-ui

**桌面与终端 UI 框架**：现代化原生 C++ UI 框架，同一套组件同时打包 GUI 与 TUI：立即构建与状态槽、Scene 分层与 CPU/GPU 混合后端、终端单元格后端与图片协议管线、自研布局求解与 HarfBuzz 文本、完整组件库（含编辑器与终端网格组件）。

> 状态：初始化阶段，尚无可构建发布物。本仓为独立仓库，由 Zeta Agent 主仓在验收后以 Git submodule 钉版引入组装（桌面端开发框架）；执行计划与任务分解以本仓任务文档维护。

## 功能

- 组件与布局：完整组件目录（虚拟列表、表格、树、编辑器、终端网格、对话框、菜单、命令面板等）、五规则尺寸布局、焦点链与动作系统
- 渲染：Scene 分层混合后端（CPU 光栅与 GPU 按层分配、脏区重绘、空闲零帧）；TUI 单元格后端（差分刷新、Kitty/Sixel/半块图片管线、终端能力探测）
- 文本与无障碍：HarfBuzz 塑形与字体回退、UAX 断行与双向文本、有序主题令牌、动画时钟与弹簧、抽象无障碍树
- 标记层：XML 子集原生解析（仅命名绑定）、开发期热预览，与 C++ 组件主路径混排

## 非范围

- WebView 或任何内置浏览器、JS 运行时（明确排除的路线）
- 图表库与 HTTP 客户端（应用层能力，不进框架）
- Agent 会话与工具语义（在 zeta-agent-framework，主仓应用层适配）

## 快速开始

首个标签发布前，下游仓库以下列目标方式接入本仓（接口以首个标签冻结的公共头为准）：

```cmake
find_package(zeta-ui REQUIRED)
target_link_libraries(your_target PRIVATE zeta_ui)
```

## 构建与测试

CMake presets 由 bootstrap 任务建立；目标命令如下，建成后以 preset 为准：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

- 跑单个测试：`ctest --test-dir build -R <pattern>`
- 质量门：测试计数棘轮（只增不减、零未登记跳过）、ASan/UBSan 构建常绿、TUI 单元格快照与 GUI 离屏快照双跑。

## 依赖关系

| 关系 | 内容 |
| --- | --- |
| 上游 | 无（叶子 UI 框架仓） |
| 下游 | Zeta Agent 主仓桌面应用（经 Git submodule 钉版引入） |
| 第三方 | SDL3、HarfBuzz、FreeType、WebGPU 实现等（全部经 Git submodule 按锁定提交引入，清单以本仓规格为准） |

- 第三方只经 Git submodule 按锁定提交引入，禁止 FetchContent 与构建期下载。
- 许可证红线：GPL、LGPL、AGPL、MPL 一律先找替代、无替代则自研。

## 开发

参与开发（含 AI 智能体）先读本仓 `AGENTS.md`：它规定了命令、风格、测试与不可逾越的边界。

## 许可证

MIT，见 `LICENSE`。版权持有人行待确认后定稿。
