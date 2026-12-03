# 陈荣旭 · MCU / 嵌入式软件实习

四川农业大学 · 物联网工程本科 · 2028 届<br>
**地点不限 · 可随时到岗 · 可全职实习 6 个月** · [邮箱联系](mailto:Rongxu1126@foxmail.com)

主要做 **C、STM32 和 FreeRTOS** 开发。从裸机外设驱动到多任务应用，实践过 I2C / SPI 通信、任务间同步，以及使用 UART 日志和逻辑分析仪排查板级问题。

## [STM32 + FreeRTOS 环境监测与报警终端](https://github.com/chenrongxu1010-web/stm32-environment-monitor)

在 **NUCLEO-F401RE** 上用 AHT20 采集温湿度，驱动 OLED 显示、串口输出和蜂鸣器报警。项目从裸机主循环演进为 CMSIS-RTOS2 调度的五任务固件。

- **五任务、三路队列。** 采集、显示、报警、UART 和按键各有独立任务。采集数据分别投递到三路容量为 5 的队列，记录各路投递失败次数，并监测五个任务的栈高水位。
- **共享总线与报警。** 用 Mutex 保护 AHT20 和 OLED 共用的 I2C 总线。EXTI 按键消抖后通过二值信号量通知任务。温湿度任一项达到触发阈值即报警，两项均满足恢复条件才解除。
- **板级调试。** 用 PulseView 解码 W25Q64 的 SPI 事务，结合串口日志和状态寄存器排查通信与接线。历史采集中读到的 JEDEC ID 为 `EF 40 17`。

正常、队列压力和 Flash 只读捕获三种配置均有实际构建记录，**0 errors / 0 warnings**（2026-11-22）。默认固件使用 RAM 阈值，Flash 擦写可靠性和掉电持久性仍待真机验证。

[查看五任务架构](https://github.com/chenrongxu1010-web/stm32-environment-monitor/blob/main/docs/architecture.md) · [构建记录](https://github.com/chenrongxu1010-web/stm32-environment-monitor/blob/main/docs/build-record.md) · [SPI 调试档案](https://github.com/chenrongxu1010-web/stm32-environment-monitor/blob/main/docs/flash-diagnostics.md)

<details>
<summary>展开实物接线与 SPI 波形</summary>

**实物接线**

<img src="assets/stm32-freertos-hardware.jpg" alt="NUCLEO-F401RE、面包板、外设模块和 USB 逻辑分析仪的联调接线" width="580">

**SPI 波形** · PulseView 解码显示 `9F` 命令与 `EF 40 17` 响应。

<img src="assets/spi-jedec-capture.jpg" alt="逻辑分析仪采集的 W25Q64 SPI 波形及 JEDEC ID 解码照片" width="580">

</details>

## [小禾校园搭子](https://github.com/chenrongxu1010-web/campus-assistant-prototype)

已上线的校园服务微信小程序，提供课表管理、校园信息和美食查询。微信后台的 2026-11-01 快照记录了 **326 名累计用户**。

- 个人开发，负责需求拆解、真机验收与版本发布。借助 Codex 实现小程序和 FastAPI / MySQL 服务，参与云托管部署与提审。
- 处理课程已保存但页面返回失败导致的重复新增。将写入和跳转拆成独立状态，让重试只执行跳转，并通过模拟器和回归测试检查新增与编辑。

[界面预览与工程案例](https://github.com/chenrongxu1010-web/campus-assistant-prototype#界面预览) · 微信搜索 **小禾校园搭子** 可体验已发布版本。

## 开发与调试工具

STM32CubeMX、STM32CubeIDE、ST-LINK、PulseView、GCC、GDB、WSL / Ubuntu、Git。

[自动化测试与日志分析工具](https://github.com/chenrongxu1010-web/auto-test-log-analyzer) · 用 Python / Shell 批量跑模拟任务并生成测试报告。
