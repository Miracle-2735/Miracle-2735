# Miracle-2735

**2 年测试设备维护 / 不良分析经验（磁头测试产线）｜硬件测试（DV/PV）方向｜在补 C 与 STM32**

求职意向：川渝地区 硬件测试工程师 / 助理测试工程师

不写“精通”，只放能拿出证据的东西。

## 能拿出证据的三件事

| 能力 | 证据 | 在哪 |
|---|---|---|
| 会定判据、会做对照实验 | TIM3 输入捕获测频率/占空比：先定 4 条判据，用 80% 与 20% 两组互为反证，排除“算法碰巧算对”；并主动列出 5 项未覆盖工况 | [测试报告](https://github.com/Miracle-2735/STM32_Study/blob/main/6-7%20PWMI%E6%A8%A1%E5%BC%8F%E6%B5%8B%E9%A2%91%E7%8E%87%E5%8D%A0%E7%A9%BA%E6%AF%94/TEST_REPORT.md) |
| 缺陷闭环：现象 → 复现 → 根因 → 修复 → 回归验证 | 对射式计数：双边沿误计、中断内延时、标志位缺 `volatile`、死区顺序，4 个缺陷逐个记录并交叉验证 | [缺陷记录](https://github.com/Miracle-2735/STM32_Study/blob/main/5-1%20%E5%AF%B9%E5%B0%84%E5%BC%8F%E7%BA%A2%E5%A4%96%E4%BC%A0%E6%84%9F%E5%99%A8%E8%AE%A1%E6%95%B0/BUG_LOG.md) |
| 结构化文档：一个实验一份 README，接线、参数对照、量程精度、踩坑都写清 | 17 个 STM32 实验工程，提交信息逐条说明“为什么改”，不是 `update` | [STM32_Study](https://github.com/Miracle-2735/STM32_Study) |

## 技术栈

- **MCU / 固件**：STM32F103C8T6，ST 标准外设库（SPL，非 HAL），Keil MDK 5，ST-Link
- **仪器**：逻辑分析仪（双通道同屏 + 测量项读数）、万用表、直流电源
- **语言**：C（指针、结构体、枚举、联合体、动态内存、多文件工程）
- **工具**：Git（按功能拆分提交）、Markdown 文档

## 学习记录

- [C-learning](https://github.com/Miracle-2735/C-learning)：C 语言 week 1–8 跟练与作业 + 课后综合练习，16 个主题，全部带中文注释

## 联系

- 邮箱：2735045857@qq.com
