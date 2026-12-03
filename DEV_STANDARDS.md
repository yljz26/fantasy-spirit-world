# 《奇幻精灵世界（Fantasy Spirit World）》游戏开发规范与限制（DEV STANDARDS）

本文件定义《奇幻精灵世界》在架构设计、代码实现、资源制作、跨平台适配、性能预算以及 AI 辅助开发中的**强制规范与硬性限制**。所有贡献者（包括人类开发者与 Devin 等 AI 编程代理）在提交代码前均须严格遵守。

---

## 1. 技术栈与平台硬性限制（Tech Stack & Platform Constraints）

### 1.1 引擎与渲染
- **主引擎**：Godot 4.x（锁定同一小版本，如 `4.4.x` / `4.5.x`，禁止未经团队评审跨大版本升级）。
- **渲染后端**：
  - PC（Windows）默认使用 **Forward+ (Vulkan)**；Mac（macOS）默认使用 **Forward+ (Metal)**。
  - 所有自定义 Shader 必须同时验证 Vulkan 与 Metal 兼容性，禁止依赖单一显卡厂商的扩展特性。
- **最低支持系统**：
  - Windows 10 / 11（64-bit）
  - macOS 13.0+（原生支持 Apple Silicon，并兼容 Intel Universal 构建）

### 1.2 跨平台路径与文件系统限制（强制）
1. **禁止硬编码绝对路径或反斜杠 `\`**：所有工程内部路径统一使用 `res://`，运行时存档与用户配置统一使用 `user://`。
2. **严格区分大小写**：macOS（APFS 大小写敏感卷）与 Linux 区分文件名大小写。所有文件、目录与资源引用路径**强制全小写 `snake_case`**，禁止出现仅大小写不同的同名文件。
3. **换行符统一**：仓库强制使用 `LF`（通过 `.gitattributes` 约束），文本文件编码统一为 `UTF-8 (无 BOM)`。

---

## 2. 性能与资源预算红线（Performance & Resource Budgets）

任何新增功能、地图或特效合入 `main` 分支前，必须满足以下硬性指标：

| 指标项 | 硬性限制（红线） | 测试基准 |
| --- | --- | --- |
| **目标帧率** | 稳定 **≥ 60 FPS**（主线程 + 渲染单帧 ≤ 16.6 ms） | 1080p 中高画质（中端核显 / Apple M1 及以上） |
| **物理步长** | 固定 **60 Hz**，禁止将帧率相关逻辑耦合进渲染帧 | 始终使用 `delta` |
| **运行时内存峰值** | **≤ 2.0 GB**（RAM），显存占用 **≤ 1.5 GB**（VRAM） | 连续切换 3 个区域后无持续上涨 |
| **单场景 Draw Calls** | **≤ 300**（常规探索）/ **≤ 450**（复杂 Boss 战） | 开启合批与 MultiMesh |
| **实时投影光源** | 同屏动态阴影光源 **≤ 4 盏** | 非关键光源改用烘焙或无阴影点光 |
| **加载耗时** | 区域切换加载 **≤ 3.0 秒**（使用异步加载，禁止主线程卡死） | SSD 基准 |

### 编码性能禁令
- **禁止**在 `_process()` 或 `_physics_process()` 中执行磁盘 IO、正则编译、大规模数组排序或遍历整棵场景树（如每帧 `get_nodes_in_group()`）。
- 高频创建/销毁对象（弹幕、命中特效、伤害飘字）**必须使用对象池（Object Pool）**。

---

## 3. 目录结构与命名规范（Project Structure & Naming）

### 3.1 模块化目录结构（Feature-Based）
```text
/
├── assets/               # 原始导出美术、音效、字体资源（按模块分类）
├── data/                 # 数据驱动配置（精灵表、技能表、掉落表、本地化 CSV）
├── docs/                 # 策划案、技术设计文档（TDD）、架构决策记录（ADR）
├── src/
│   ├── autoload/         # 全局单例（严格限制数量：EventBus / SaveManager / AudioManager / Settings）
│   ├── core/             # 状态机、对象池、数学/数值公式、存档序列化
│   ├── spirits/          # 精灵实体、AI 行为、进化与羁绊逻辑
│   ├── combat/           # 战斗判定、元素克制与共鸣计算、Hitbox/Hurtbox
│   ├── world/            # 生态地图、交互机关、昼夜天气系统
│   ├── sanctuary/        # 灵栖营地建造、工坊合成
│   └── ui/               # HUD、图鉴、背包、菜单（纯展示层，禁止承载核心业务状态）
└── tests/                # 单元测试与集成测试（GUT）
```

### 3.2 命名规范（强制）
- **目录与文件**：`snake_case`（例如 `spirit_controller.gd`、`whispering_glade.tscn`）。
- **场景节点与 `class_name`**：`PascalCase`（例如 `SpiritEntity`、`CombatManager`）。
- **变量、函数与信号**：`snake_case`；信号使用过去式描述事件（如 `spirit_captured`、`health_changed`）。
- **常量与枚举成员**：`UPPER_SNAKE_CASE`（例如 `MAX_ACTIVE_SPIRITS`、`ElementType.FIRE`）。
- **私有成员**：单下划线前缀 `_internal_state`。

---

## 4. 架构与代码质量限制（Architecture & Coding Rules）

1. **组合优于继承（Composition over Inheritance）**：
   - 严禁超过 3 层的脚本继承树；通过可复用组件节点（`HealthComponent`、`ElementalComponent`、`HitboxComponent`）拼装实体能力。
2. **信号向上，调用向下（Signal Up, Call Down）**：
   - 子节点禁止直接硬编码引用父节点或兄弟节点的具体路径（禁止 `get_node("../../../Player")`）；跨模块解耦使用强类型信号或全局 `EventBus`。
3. **强制静态类型（Strict Static Typing）**：
   - 所有变量、函数参数与返回值必须声明显式类型（`var hp: int = 100`、`func apply_damage(amount: int) -> void:`），尽可能避免无类型 `Variant`。
4. **脚本复杂度上限**：
   - 单个脚本推荐 **≤ 300 行**，硬上限 **500 行**；单个函数不超过 **50 行**。超过限制必须拆分子模块或状态类。
5. **严格数据驱动（Data-Driven Only）**：
   - 精灵基础属性、元素克制倍率、技能冷却、掉落权重必须保存在 `data/` 下的 `Resource`（`.tres`）或校验过的 JSON 文件中。**禁止在业务脚本中硬编码魔数（Magic Numbers）**。
6. **国际化硬性约束（i18n）**：
   - 所有 UI 与剧情文本必须通过本地化 Key 引用（支持 `zh_CN` 与 `en_US`），**严禁在代码或场景中直接写死面向玩家的硬编码字符串**。

---

## 5. 存档、输入与安全限制（Persistence, Input & Security）

### 5.1 存档可靠性约束
- 所有存档文件必须包含 `schema_version` 字段，任何存档字段变更必须提供向后兼容的迁移函数（Migration）。
- 写入存档必须采用**原子写入**（先写 `save.tmp` 校验完整后再替换正式文件），防止崩溃导致玩家丢档。

### 5.2 输入与设备约束
- 所有操作必须通过 `InputMap` 动作名读取（如 `move_left`、`dodge`、`spirit_skill_1`），**禁止硬编码键盘键值**。
- 所有 UI 菜单必须支持**纯键盘/手柄焦点导航**，同时兼容鼠标点击；支持在设置界面自定义改键。

### 5.3 安全与版权红线
- **严禁**将任何 API Key、令牌、签名证书、个人密码或本地绝对路径提交至 Git 仓库。
- 所有第三方美术、音频、字体素材必须具有明确可商用的开源或已购授权（CC0 / MIT / 已购商用许可），并在 `assets/CREDITS.md` 中登记来源与协议。

---

## 6. Git 工作流、测试与 AI 协作限制（Workflow, QA & AI Rules）

### 6.1 分支与提交规范
- `main` 分支保持随时可编译、可运行状态，禁止直接向 `main` 强推（force push）。
- 功能开发使用独立分支：`feat/<scope>`、`fix/<scope>`、`perf/<scope>`、`docs/<scope>`。
- 提交信息遵循 **Conventional Commits**（例如：`feat(combat): add elemental resonance damage multiplier`）。

### 6.2 自动化测试门槛
- 以下纯逻辑模块**必须**配备自动化单元测试，合入前全量通过：
  - 元素克制与共鸣伤害计算公式
  - 精灵收服概率、经验值与进化条件判定
  - 存档序列化、反序列化与版本迁移逻辑
  - 有限状态机（FSM）合法/非法状态转移

### 6.3 AI 编程代理（如 Devin）协作限制
1. **最小改动原则**：每次 PR 聚焦单一任务，禁止顺手大面积重构无关文件。
2. **禁止篡改核心数值与策划设定**：未经明确指令，不得私自修改 `GDD.md` 约定的核心倍率或商业化边界。
3. **可验证交付**：涉及逻辑改动必须附带对应单元测试；涉及 UI 或跨平台构建改动须明确说明 PC 与 Mac 兼容性检查结果。
4. **文档同步**：新增核心系统、Autoload 或配置 Schema 时，必须同步更新本规范或对应设计文档。
