# Xilinx IODelay 级联

## 1 背景

在 FPGA 的高速接口应用中，接口时序常常要求非常严格。因此，经常会利用 IOB（I/O Block）中的 IODelay 资源对端口信号进行延时调整。单个 IODelay 所能提供的延时有限，当需要更长的延时时，可以采用 IODelay 级联。

本文以 UltraScale 的 HP/HR Bank 和 UltraScale+ 的 HP Bank 中的 `ODELAYE3`、`IDELAYE3` 为例，介绍级联时的布局要求，以及由此引起的 I/O 资源冲突。

## 2 问题

在以太网工程应用中，为了对输出时钟 `TXC` 端口进行延时，采用了 `ODELAYE3` 和 `IDELAYE3` 级联。然而，在绑定 I/O 端口时遇到了报错。

![Vivado 12-1411 报错，TXC 级联所需的 IDELAY 位置已被占用](./Images/Vivado_LOC_Conflict.png)

## 3 分析

由报错可知，`TXC` 端口所需的 `IDELAYE3` 位置 `BITSLICE_RX_TX_X0Y178` 已被 `RX_CTRL` 占用。为了避免此类冲突，需要先了解 IODelay 级联对物理位置的要求。

### 3.1 理论分析

![I/O Bank 结构，包含 52 个 IOB 和 4 个 Byte 组](./Images/IO_Bank_Overview.png)

如图所示，这种 I/O Bank 包含 52 个 IOB，可以分为 4 个 Byte 组。

![Byte 组结构，包含 13 个与 I/O 对应的 RXTX_BITSLICE](./Images/Byte_Group_Overview.png)

每个 Byte 组包含 13 个 I/O 端口，每个 I/O 端口对应一个 `RXTX_BITSLICE`。

![RXTX_BITSLICE 内部的输入延时和输出延时资源](./Images/RXTX_BITSLICE_Block_Diagram.png)

每个 `RXTX_BITSLICE` 中都包含 IODelay 资源。如果 I/O 端口需要使用 IODelay 调整延时，则必须使用与该 I/O 对应的延时资源。

![CASCADE 属性说明，级联不能跨越 Byte 边界，且沿向下方向连接](./Images/CASCADE_Attribute.png)

当所需延时超过单个延时单元的范围时，需要采用级联模式。在 `TIME` 模式下，单个延时单元可设置的延时上限为 UltraScale 的 1.25 ns、UltraScale+ 的 1.10 ns，图中的说明也区分了这两个器件系列。

IODelay 级联有以下布局要求：

1. 级联的 IODelay 不能超出所在 Byte 组的边界。
2. 级联沿物理布局中的向下方向进行，后续延时单元必须位于前一级延时单元的下方。

用于级联的延时单元及其对应的 IOB 将不再能供设计中的其他信号使用。因此，可用的级联长度还取决于起始 I/O 在 Byte 组中的位置，以及后续资源是否空闲。

![ODELAYE3 与 IDELAYE3 级联连接示意](./Images/ODELAYE3_Cascading.png)

在 IODelay 级联时，延时单元之间使用专用布线连接。上图展示了三个延时单元的级联方式，本文中的以太网示例使用其中的 `ODELAYE3` 与 `IDELAYE3` 级联。

### 3.2 示例分析

在以太网工程中，`TXC` 端口采用了 `ODELAYE3` 和 `IDELAYE3` 的级联方式。其中，`ODELAYE3` 必须使用与 `TXC` 所绑定的 I/O 对应的输出延时资源。

根据上述级联要求，后续 `IDELAYE3` 必须满足以下两个条件：

1. 不能超出所在 Byte 组的边界。
2. 必须位于 `TXC` 所对应的 `ODELAYE3` 的下方。

因此，对于需要使用 IODelay 级联的 `TXC`，选择 I/O 位置时需要同时检查：

1. 该 I/O 对应的 `ODELAYE3` 资源没有被占用。
2. 下方用于级联的 `IDELAYE3` 及其对应的 I/O 资源没有被其他信号占用。
3. `ODELAYE3` 与级联的 `IDELAYE3` 位于同一个 Byte 组内。

## 4 问题解决

当前 `TXC` 所需的级联位置 `BITSLICE_RX_TX_X0Y178` 已被 `RX_CTRL` 占用，不满足上述资源空闲要求。可以从以下两种引脚分配方案中选择：

1. **调整 `RX_CTRL` 的 I/O 位置**，释放 `BITSLICE_RX_TX_X0Y178`，供 `TXC` 的级联延时单元使用。
2. **调整 `TXC` 的 I/O 位置**，选择一个满足级联方向、Byte 边界和资源空闲要求的位置。

## 5 参考资料

- [UltraScale Architecture SelectIO Resources User Guide（UG571）](https://docs.amd.com/api/khub/documents/kFbaUC5HGcXyGNauhgU6Gw/content)，参见 I/O Bank 结构、延时原语及 CASCADE 属性相关说明。
