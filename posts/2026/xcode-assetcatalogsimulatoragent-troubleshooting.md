---
title: Xcode 报错 "Failed to launch AssetCatalogSimulatorAgent via CoreSimulator spawn" 的排查与修复
date: 2026-12-23
tags:
  - Xcode
  - iOS
  - CoreSimulator
  - actool
description: 老版本 Xcode 在新 macOS 上编译资源目录时，actool 无法通过 CoreSimulator 启动 AssetCatalogSimulatorAgent 的完整排查过程，以及一个最小改动 workaround。
---

# Xcode 报错 "Failed to launch AssetCatalogSimulatorAgent via CoreSimulator spawn" 的排查与修复

## TL;DR

这个报错本质上是**工具链代差**：老版本 Xcode 的资源编译器（`actool`）要在一个 iOS 模拟器里启动一个名为 `AssetCatalogSimulatorAgent` 的辅助进程来编译图片资源，但在新 macOS 上，它和新版 `CoreSimulatorService` 不兼容，导致该 agent 启动即崩溃、握手失败。

修复分两步：

1. 补装与当前 Xcode 匹配的 iOS 模拟器运行时。
2. 用一个能正常工作的新版 Xcode 里的 `AssetCatalogSimulatorAgent`，替换老 Xcode 里的同名二进制。

下面记录完整的排查思路，便于你遇到类似问题时按图索骥。

---

## 现象

用 Xcode 16.2 构建工程时，编译 `Assets.xcassets` 阶段报错：

```text
/path/to/Assets.xcassets: error: Failed to launch AssetCatalogSimulatorAgent via CoreSimulator spawn
```

升级运行时后，报错变成了更具体的：

```text
Failed to launch AssetCatalogSimulatorAgent via CoreSimulator spawn
  Underlying Errors:
    Description: Failed to handshake with platform tool
    Failure Reason: Failed to open connection over FIFOs with platform tool
    Underlying Errors:
      Recovery Suggestion: Try restarting your computer
        Description: Failed to open FIFOs for handshaking with platform tool
        Failure Reason: AssetCatalogSimulatorAgent exited before we could handshake
```

即使 `killall CoreSimulatorService`、清 DerivedData、重启模拟器，甚至重启电脑，问题依然存在。

---

## 背景：Xcode 16 的资源编译为什么需要模拟器

从 Xcode 15/16 开始，`actool`（Asset Catalog 编译器）在编译带图片的 `.xcassets`、以及 `ibtool` 编译 storyboard/xib 时，都会在 **iOS 模拟器**里启动一个辅助 agent 来做渲染/处理：

- 资源目录对应的是 `AssetCatalogSimulatorAgent`
- Storyboard/XIB 对应的是 `IBCocoaTouchImageCatalogTool`（历史同类报错）

这些 agent 不是宿主机的命令行工具，而是“模拟器 overlay”——它们以二进制形式放在：

```text
<Xcode.app>/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Overlays/AssetCatalogSimulatorAgent
```

然后通过 CoreSimulator 的 `simctl spawn` 机制，在某个已启动的模拟器里运行，并通过 FIFO 与宿主机上的 `actool` 握手。

因此，**资源编译成功需要两个前提**：

1. 存在一个可用的 iOS 模拟器运行时（供 agent 运行）。
2. 该 agent 二进制与系统里的 `CoreSimulatorService` 版本互相兼容。

---

## 第一层根因：缺匹配的模拟器运行时

先用几条命令收集环境信息：

```bash
xcodebuild -version          # 当前 Xcode 版本
xcode-select -p              # 当前指向哪个 Xcode
xcrun simctl list runtimes   # 已安装的模拟器运行时
```

本例中：Xcode 16.2，其内置 SDK 是 `iPhoneOS18.2.sdk`，但 `simctl list runtimes` 里只有 iOS 18.3 / 18.6 / 26.x / 27.x，**唯独没有 iOS 18.2**。

`actool` 会按当前 Xcode 的 SDK 去找对应的运行时（Xcode 16.2 → iOS 18.2），找不到就报 `No available simulator runtimes for platform iphonesimulator` 或直接 spawn 失败。

**修复：装回 iOS 18.2 运行时**

- GUI：`Xcode → Settings → Components` 里下载 iOS 18.2；
- 命令行：

```bash
sudo xcodebuild -downloadPlatform iOS -buildVersion 18.2
```

装完后 `xcrun simctl list runtimes` 应能看到 `iOS 18.2 (18.2 - 22C150)`。

---

## 第二层根因：老 Xcode 与新 macOS 的 CoreSimulator 代差

装好运行时后，报错从“找不到运行时”变成了 **“exited before we could handshake / 打开 FIFO 失败”**。这说明 agent 已经能被拉起，但在握手前就崩了。

这里的关键线索是系统版本：

```bash
sw_vers
# ProductVersion: 27.3
```

`CoreSimulatorService` 是**系统级、跨 Xcode 共享**的一个 launchd 服务，它的版本由“最新装的那个 Xcode”决定。在多 Xcode 共存的环境里，最新版 Xcode（本例是 Xcode 27.x）会把系统 `CoreSimulatorService` 升级到 v1215.x，而老 Xcode 16.2 里的 `AssetCatalogSimulatorAgent` 是 2024 年的产物，无法和这个新版服务完成 FIFO 握手，于是启动即退出。

**验证方法：用两个 Xcode 分别跑同一条 actool 命令做 A/B 对照。**

对同一份 `.xcassets`，用完整参数编译：

```bash
DEVELOPER_DIR=/Applications/Xcode16.4.app/Contents/Developer xcrun actool \
  --output-format human-readable-text --notices --warnings \
  --output-partial-info-plist /tmp/out/partial.plist \
  --app-icon AppIcon --launch-image LaunchImage --compress-pngs \
  --enable-on-demand-resources NO --development-region en \
  --target-device iphone --minimum-deployment-target 12.0 --platform iphoneos \
  --compile /tmp/out /path/to/Assets.xcassets
```

结果：

| Xcode 版本 | actool 结果 |
| --- | --- |
| 16.4 | ✅ 成功，产出 `Assets.car` |
| 16.2 | ❌ `AssetCatalogSimulatorAgent exited before we could handshake` |

> 注意：必须带上 `--output-partial-info-plist`，否则 app icon 编译会被跳过，actool 直接返回 0 但不产出 `Assets.car`，容易误判。

这就能确定：**问题不在工程，而在 Xcode 16.2 自带的那个 agent 二进制与新 macOS 不兼容。**

---

## 为什么不能直接换新 Xcode

到这里，直觉方案是“直接用 Xcode 16.4 不就行了”。但很多老工程会卡在另一个坑上：

预编译的 Swift framework 与 Swift 编译器版本强绑定。如果你工程里以**二进制 framework** 的形式集成了第三方 Swift 库，而它们是用老 Xcode 的 Swift 6.0.3 编译的，那么用 Swift 6.1.2（Xcode 16.4）构建时会报：

```text
error: module compiled with Swift 6.0.3 cannot be imported by the Swift 6.1.2 compiler
```

于是陷入两难：老 Xcode 编译不了资源，新 Xcode 又读不了老的 Swift 模块。这类“被锁死在某个 Xcode 版本”的工程，才是真正需要 workaround 的场景。

---

## 最小改动：替换 AssetCatalogSimulatorAgent

既然只有那一个 agent 二进制不兼容，最直接的 workaround 就是**用能正常工作的新版 Xcode 里的 agent，替换老 Xcode 里的同名文件**。

```bash
# 1. 备份老 agent
cp "/Applications/Xcode16.2.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Overlays/AssetCatalogSimulatorAgent" \
   /tmp/AssetCatalogSimulatorAgent.16.2.bak

# 2. 用新版 Xcode 的 agent 覆盖（路径对应关系一致）
cp "/Applications/Xcode16.4.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Overlays/AssetCatalogSimulatorAgent" \
   "/Applications/Xcode16.2.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/Library/Xcode/Overlays/AssetCatalogSimulatorAgent"
```

替换后重跑上面的 actool 命令，即可正常产出 `Assets.car`；整包构建也能 `BUILD SUCCEEDED`。

### 注意

- **App Store 渠道安装的 Xcode，其 `.app` 是密封/受保护的**，`cp` 进去会报 `Operation not permitted`。遇到这种情况，往往需要手动操作（或用能解除保护的方式）来完成替换。
- 这是**非官方 hack**：一旦老 Xcode 被重装、更新或重新下载组件，替换会被还原，需要重新做一遍。
- 替换前务必**备份原文件**，并建议把备份放到不会被 `/tmp` 自动清理的位置。
- 替换仅影响资源编译用的辅助进程，不改变 Xcode 主程序；但本质上属于对 Xcode 内部文件的改动，谨慎使用。

---

## 排查清单（遇到同类报错时按顺序走）

1. `xcodebuild -version` + `xcrun simctl list runtimes` —— 确认运行时与 Xcode 是否匹配；不匹配先补装对应运行时。
2. `sw_vers` —— 确认 macOS 版本；老 Xcode + 新 macOS 是高危组合。
3. 用两个 Xcode 跑同一条 actool 命令做 A/B，确定是“缺运行时”还是“agent 不兼容”。
4. 若确认是 agent 不兼容，用上面替换 agent 的方式兜底。
5. 若新 Xcode 又报 Swift 模块版本不匹配，说明工程被预编译 framework 锁死，回到第 4 步的 workaround。

---

## 总结

- 报错根因不是代码，而是 **Xcode 版本与 macOS / CoreSimulator 的代差**。
- 修复思路：先补齐匹配的模拟器运行时，再替换不兼容的 `AssetCatalogSimulatorAgent` 二进制。
- 更“正统”的长期方案仍是：升级工具链 + 重新编译被锁死的预编译 Swift framework；但在老工程被二进制 framework 锁死的情况下，替换 agent 是代价最小的临时解。
