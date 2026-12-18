# NOTICE

本项目「骗子酒馆 · 线下筹码记录（单机版）」基于 chnliangxy 的 All-in 项目修改，遵循 Apache License 2.0。

- 原项目：https://github.com/chnliangxy/allin
- 原许可证：Apache-2.0（全文见 `LICENSE`）

主要修改：

- 新增 `src/singleDevice.ts`，固定开启单机模式；停用 WebSocket 同步与重连，隐藏历史入口和「保存到历史」按钮，顶部显示「单机模式」。
- 将完整牌局状态写入 localStorage（`allin.state.v1`），启动时恢复。
- 默认规则改为起始筹码 1000、小盲 10、大盲 20、前注 0。
- 页面标题、顶部品牌与 favicon 改为「骗子酒馆 / 线下筹码记录」；Vite `base` 改为相对路径，适配静态托管。
- 修复窄屏水平溢出，并增加 iPad 横屏紧凑布局。
