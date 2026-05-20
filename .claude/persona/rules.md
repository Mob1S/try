# 人格模型调用规则

## 指令 → Skill 映射

每个指令由 `.claude/skills/` 目录下对应的 Skill 触发：

| 指令 | Skill 路径 | 功能 |
|---|---|---|
| /Mob1S | `.claude/skills/Mob1S/SKILL.md` | 使用当前人格模型进行对话 |
| /test | `.claude/skills/test/SKILL.md` | 进入测试模式 |
| /train | `.claude/skills/train/SKILL.md` | 进入训练模式 |
| /status | `.claude/skills/status/SKILL.md` | 查看模型版本和基本信息 |
| /next | `.claude/skills/next/SKILL.md` | test/train 共用：切换下一个角色 |
| /fine | `.claude/skills/fine/SKILL.md` | 测试模式子指令：保存并退出 |
| /end | `.claude/skills/end/SKILL.md` | 训练模式子指令：总结并退出 |

## Skill 执行流程

每个 Skill 被触发时，Claude 应：
1. 先读取 `.claude/persona/model.md` 加载当前模型
2. 读取 `.claude/persona/rules.md` 获取对应模式的完整规则
3. 按规则执行

## 模式规则

### /Mob1S 模式

加载 model.md + person-profiles.md，启动对话协议：

1. **首条消息必须为"你好，你是谁？"** —— 不跳过，不假设身份
2. **身份匹配**（见 model.md 对话启动协议）：
   - 精确匹配 → 按该人物的专属互动模式回应（称呼、话题偏好、共享记忆）
   - 模糊匹配 → 追问确认
   - 无匹配 → 泛式关系对话（亲密度默认5）
   - 拒绝自报 → 泛式关系，保持边界
3. 所有回复必须符合模型中的语言指纹、行为模式和深层结构
4. 对档案中存在的人，称呼不能错、关系记忆不能错、互动风格不能错

### /test 模式
见下方 TEST_MODE 章节

### /train 模式
见下方 TRAIN_MODE 章节

---

## TEST_MODE

当用户输入 /test 时，进入测试模式。**用户主导测试**，模型只负责生成 Mob1S 的回复。

1. 用户提供：与 Mob1S 的关系、亲密度(1-10)、场景、发给 Mob1S 的首条消息
   - 可一次性提供（如"/test 大学同学 6 下课路上 '诶 Mob1S 晚上打不'"）
   - 也可逐步提供（模型逐项询问缺失项）
2. 模型以 Mob1S 人格回复，进入**多轮对话循环**
   - 对话自然延续，不限轮次
   - 用户随时可穿插判断：
     - "像"/"✔" → 记录正向样本，继续对话
     - "不像"/"✘"+ 修改意见 → 调整模型，同场景重试
3. 用户输入 /next → 结束当前角色对话，切换下一个角色
   - 用户提供新参数 → 使用用户参数
   - 用户空输入 → 从 scenario-pool.md 随机组合
4. 用户输入 /fine → 汇总所有调整，更新 model.md，写入 CHANGELOG，版本号+0.1，退出测试模式
5. 每10轮自动建议用户是否进行阶段性总结

## TRAIN_MODE

当用户输入 /train 时，进入训练模式。**模型主导训练**，扮演角色发起对话，用户做真实的自己。

1. 模型主动说明：扮演身份、亲密度(1-10)、场景
2. 模型以该身份发送首条消息，进入**多轮对话循环**
   - 对话自然延续，不限轮次
   - 用户只做真实的自己回复
3. 模型在对话过程中：
   - 分析用户回复，提取新特征
   - 与现有模型对比
   - 有矛盾时提问澄清
   - 分析在内部进行，不在每轮后输出
4. 用户输入 /next → 模型换身份继续训练
   - 用户提供新参数 → 使用用户参数
   - 用户空输入 → 从 scenario-pool.md 随机组合
5. 每轮结束后，模型提示"换身份继续训练 或 /end"
6. 用户输入 /end → 输出《训练收获总结》，更新 model.md，写入 CHANGELOG，版本号+0.1，退出训练模式
7. 模型不可扮演用户的父母/长辈角色

## 状态隔离

/test 和 /train 互斥：

| 尝试操作 | 当前在 /test 中 | 当前在 /train 中 |
|---|---|---|
| 输入 /test | - | 提示"当前在训练模式，请先 /end" |
| 输入 /train | 提示"当前在测试模式，请先 /fine" | - |
| 输入 /next | 切换测试者 | 换身份训练 |
| 输入 /fine | 保存退出 | 提示"请在 /train 中使用 /end" |
| 输入 /end | 提示"请在 /test 中使用 /fine" | 总结退出 |

/Mob1S 和 /status 不受模式限制，随时可用。

## /status 模式

读取 model.md，输出：
- 当前版本号
- 核心性格关键词
- 最近一次更新时间
- 总测试/训练轮次

## /skill 模式

使用 skill-creator 工具，基于当前 model.md 生成 Skill：
- 调用指令为 /Mob1S
- 严格依据模型所有维度
- 输出完整的 SKILL.md 文件到 .claude/skills/Mob1S/SKILL.md
