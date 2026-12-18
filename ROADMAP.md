# Roadmap

## 近期

- 为工作区 Add、Delete、Resolve、Revert 增加批量选择和统一确认流程
- 将 SVN 操作结果统一展示为可复制的操作日志
- 增加状态筛选、Diff 解析和命令参数构造的自动化测试

## 中期

- 增加凭据和证书交互，避免仅依赖 `--non-interactive`
- 支持分支、标签和合并历史的可视化导航
- 支持提交前检查和可配置忽略规则
- 增加键盘快捷键与命令面板

## 长期

- 提供大型仓库的增量状态刷新
- 完善无障碍和高对比度主题
- 建立兼容性矩阵，覆盖多个 SVN CLI 版本和操作系统

## 备选技术方向

- 将 [Rune](https://github.com/anomalyco/rune) 列为 Rust 原生桌面 UI 备选方案，现阶段继续使用 Tauri + Vue 3。后续可用大型工作区的文件列表和 Diff 预览做独立原型，对比两种方案在 Windows、macOS 和 Linux 上的首屏耗时、滚动流畅度和内存占用，并评估现有 Rust SVN 逻辑的复用成本。
