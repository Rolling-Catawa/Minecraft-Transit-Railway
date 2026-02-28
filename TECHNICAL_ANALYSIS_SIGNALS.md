# 闭塞区间 / CBTC / 列车信号系统 技术架构分析

本文档对 Minecraft Transit Railway (MTR) 项目中关于闭塞区间（Block Section）、基于通信的列车控制（CBTC）以及列车信号（Train Signals）的代码实现进行了深度的技术层面分析。

## 一、 系统架构概述

MTR 的列车控制与信号系统采用了典型的 **C/S (客户端/服务端) 架构** 结合 **事件驱动模型**，并与底层的独立运输模拟核心（`Transport-Simulation-Core`）深度集成。

*   **Fabric/Forge 模组层**：负责与 Minecraft 世界的交互，包括方块实体（BlockEntity）的渲染、玩家交互、红石信号处理。
*   **网络通信层**：通过自定义的数据包（Packets）和服务端 Servlet 处理机制（`MinecraftOperationProcessor`）在客户端、服务端和模拟核心之间同步信号状态。
*   **模拟核心层（Core）**：处理实际的路径计算、碰撞检测、闭塞逻辑和 CBTC 计算（逻辑实现在核心库中，通过 `UpdateVehiclesLifts` 等包同步给客户端）。

## 二、 闭塞区间 (Block Sections)

闭塞区间是铁路信号系统的基础。在 MTR 中，闭塞区间的划定与轨道（Rail）和节点（Node）紧密相关。

### 1. 节点 (`BlockNode.java`)
`BlockNode` 是轨道的连接点。
*   **物理表现**：在游戏中可以放置，具有方向性（`FACING`, `IS_22_5`, `IS_45`）和连接状态（`IS_CONNECTED`）。
*   **功能**：作为构建轨道路径图的顶点（Vertex）。在 `getAspectState` 等逻辑中，通过寻找节点来确定信号灯控制的轨道段起始点。
*   **交互**：破坏节点时，会发送 `PacketDeleteData.sendDirectlyToServerRailNodePosition` 通知服务端删除相关的轨道数据。

### 2. 轨道与颜色 (`Rail.java`, `SavedRailBase.java`)
在数据层面，轨道段具有多种属性。
*   **信号颜色（Signal Colors）**：MTR 创新性地使用颜色来区分和配置不同的闭塞区间。同一颜色的相连轨道被视为同一个逻辑闭塞分区。
*   客户端通过 `MinecraftClientData` 缓存了 `railIdToPreBlockedSignalColors` 和 `railIdToCurrentlyBlockedSignalColors`，用于实时记录哪些颜色的轨道目前正被列车占用（Blocked）。

## 三、 列车信号灯 (Train Signals)

信号灯负责将闭塞区间的状态可视化并反馈给玩家和红石系统。

### 1. 方块定义 (`BlockSignalBase.java`)
信号灯的基础抽象类，实现了方向控制和红石输出。
*   **核心属性**：
    *   `POWER` (0-15)：输出的红石强度。
    *   `IS_22_5`, `IS_45`, `FACING`：信号灯的旋转角度。
*   **方块实体 (`BlockEntityBase`)**：
    *   存储了该信号灯关联的闭塞颜色：`signalColors1` (正面) 和 `signalColors2` (背面，如果是双面信号灯)。
    *   控制红石行为：`acceptRedstone`（是否接受红石信号强制变为红灯）和 `outputRedstone`（是否根据信号状态输出红石信号）。
    *   **状态转换冷却（Cooldowns）**：
        *   `COOLDOWN_1` (2000ms) 和 `COOLDOWN_2` (4000ms)：模拟现实中列车驶过后，信号灯从红灯（占用，Aspect 1）逐渐变回黄灯（Aspect 2, 3）到绿灯（Aspect 0）的延迟机制。

### 2. 客户端渲染与状态获取 (`RenderSignalBase.java`)
信号灯的显示状态完全由客户端根据模拟核心同步的数据动态计算。
*   **核心逻辑 `getAspectState`**：
    1.  从信号灯位置出发，寻找最近的 `BlockNode` 作为信号控制的起点。
    2.  遍历连接到该节点的轨道，筛选出方向与信号灯匹配的轨道。
    3.  获取这些轨道的 `SignalColors`（绑定的闭塞颜色）。
    4.  检查 `MinecraftClientData.railIdToCurrentlyBlockedSignalColors`，如果该轨道对应的颜色正在被占用，或者轨道本身被直接标记为 blocked，则判定为占用。
*   **渲染逻辑 (`render`)**：
    *   根据占用状态和冷却时间计算当前的 `occupiedAspect` (0=绿, 1=红, 2/3=黄/双黄)。
    *   如果是持有刷子（调试模式），会在信号灯上方渲染彩色的悬浮方块，显示该信号灯监控的具体闭塞颜色及其占用状态。
    *   调用方块实体的方法：`entity.checkForRedstoneUpdate(redstoneLevel, railIds1, railIds2)`，根据当前显示状态更新红石输出。

## 四、 CBTC (基于通信的列车控制)

虽然 CBTC 的核心防撞运算（如移动闭塞计算）在底层的 `Transport-Simulation-Core` 中，但在模组代码中能看到其数据流转和交互的体现。

### 1. 状态同步 (`PacketUpdateVehiclesLifts.java`)
*   该数据包负责从服务端/模拟核心接收车辆的实时位置和状态（`VehicleLiftResponse`）。
*   **信号更新**：包内解析并更新 `signalBlockUpdate`，刷新客户端内存中哪些轨道段正在被占用：
    ```java
    vehicleLiftResponse.iterateSignalBlockUpdates(signalBlockUpdate -> {
        minecraftClientData.railIdToPreBlockedSignalColors.put(signalBlockUpdate.getRailId(), signalBlockUpdate.getPreBlockedSignalColors());
        minecraftClientData.railIdToCurrentlyBlockedSignalColors.put(signalBlockUpdate.getRailId(), signalBlockUpdate.getCurrentlyBlockedSignalColors());
    });
    ```
*   这构成了移动闭塞和固定闭塞在客户端展示的基础。

### 2. 传感器 (`BlockTrainSensorBase.java`)
配合自动驾驶/CBTC 系统的地面设备。
*   **过滤器（Filters）**：可以配置针对特定的 `routeIds`（路线），以及列车的运动状态（`stoppedOnly`, `movingOnly`）。
*   **用途**：当核心模拟判定有列车经过且符合条件时，会触发该传感器的红石输出，可用于站台屏蔽门控制、报站或其他自动化逻辑。

## 五、 数据交互网络

*   **红石强制闭塞 (`PacketBlockRails.java`)**：当信号灯设置为 `acceptRedstone` 且收到红石信号时，客户端会发送 `PacketBlockRails` 请求给服务端，强制将相关的轨道段标记为占用，迫使前方的列车停车（实现与其他红石机器/系统的互锁）。
*   **配置更新**：`PacketUpdateSignalConfig.java` 等数据包处理玩家在 GUI 中修改信号灯颜色绑定和红石行为，并持久化到 NBT 中。

## 六、 总结

MTR 的闭塞与信号系统设计巧妙：
1.  **解耦**：将复杂的路径和碰撞逻辑剥离到独立的核心库中。
2.  **性能**：客户端通过订阅和缓存区块占用状态（`CurrentlyBlockedSignalColors`），实现了无需每一帧都与服务端交互即可渲染出准确的信号灯状态（辅以基于时间的客户端平滑冷却机制）。
3.  **灵活性**：通过颜色系统而不是强绑定的物理区段来划分闭塞分区，使得复杂的道岔和进路控制配置变得极其直观和容易。
