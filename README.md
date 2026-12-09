# Voron 配置备份

Klipper / Happy Hare / ERCF 配置与调校备份（210 三叉戟 + 194 Ender 4.2.2）。

## 真源说明

- 210（Voron 三叉戟）：真源是 210 主机 `~/printer_data/config/` 下的 `printer.cfg`、`printing.cfg` 及 Happy Hare 的 `mmu/` 目录。本机 `D:\WorkBuddy\voron\printer.cfg` 是旧副本，不可作为真源传回 210。
- 194（Ender 4.2.2）：真源是 194 主机 `~/printer_data/config/mmu/`。

## 文件清单

- `210/ERCF/mmu_vars.cfg`：8 色 ERCF 定稿变量（gate offsets 0~160mm、encoder resolution 1.5047、gear rotation distance 45.4634 等）。来源 `D:\WorkBuddy\ercf\移植包_8色_210_20261201\mmu\mmu_vars.cfg`。

## 约定

- 改 Klipper 配置前后需本地 + 远端双备份；同步只用 `printer.cfg` + `printing.cfg`。
- 真实改机操作（运动类 G-code、SAVE_CONFIG、FIRMWARE_RESTART 等）按项目禁区约定执行。# voron-config-backup
