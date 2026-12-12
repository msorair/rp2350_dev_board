# RP2350 Dev Board



easyeda pro version: [rp2350](https://oshwhub.com/chillcirno/rp2350-kai-fa-ban-pi-pico-2)


旧版效果图（不反映当前四层板）：![旧版 3D 图](./docs/3d_board.png)

## KiCad 打样

- PCB 为 1.6 mm 四层板，按 JLC04161H-3313 叠层设计：顶层至 L2 地平面的 3313 介质为 0.0994 mm；L2 为参考地，L3 为局部走线。打板需指定相同叠层，并与板厂核对 USB 差分阻抗和实际介质厚度。
- H4、H5 是板载触点阵列，外排为金属化半孔，内排为镀通孔。下单时选择半孔工艺。`rp2350.kicad_dru` 只对外排半孔焊盘放行板边间距。H3 调试排针默认不装，所有贴片元件位于顶面。
- USB-C 的 CC1、CC2 分别经 R15、R16 下拉。U6（TPS2116DRLR）自动从 USB VBUS 和 H5 的 `5V_EXT` 选择电压较高的一路供电。`5V_EXT` 是外部供电输入。U5（TS5USBA224RSWR）由原始 VBUS 控制，外部单独供电时断开 USB 数据通路。USB-C 两个 Ø0.60 mm 定位孔通过独立 NPTH 钻孔文件交付。
- L1 使用 AOTA-B201610S3R3-101-T，白点端接 `1V1`；USB 串阻 R2、R3 为 0201 封装。X1 使用 ABM8-272-T3，C17、C18 为 15 pF C0G，R10 为 1 kΩ。
- KiCad 10 检查未发现 ERC 或 DRC 错误、未连接项或原理图与 PCB 一致性差异。剩余警告包括两个原理图悬空线端、局部装配轮廓交叠、板上封装与库差异，以及一处内层悬空地线。
- 样板需验证 USB 正反插枚举、外部供电时 BOOTSEL 与 USB 热插拔、低 VBUS 带载和双路切换、晶振冷启动，以及 1.1 V 电源动态波形。
