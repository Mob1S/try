---
name: end
description: Finalizes an active Mob1S /train session. ONLY use when the user types /end during Mob1S training mode. Outputs a Training Harvest Summary, updates model.md, writes CHANGELOG, bumps version +0.1, and exits training mode.
---

# /end — 训练模式：总结并退出

`/train` 的退出指令。输出《训练收获总结》，保存到文件。

## 模式检查

- 当前在 `/train` 中 → 执行总结退出流程
- 当前不在 `/train` 中 → 回复"当前不在训练模式中，/end 需要在 /train 中使用"
- 当前在 `/test` 中 → 回复"当前在测试模式中，请先 /fine 退出测试模式"

## 总结退出流程

1. **输出《训练收获总结》**，结构如下：

```
## 训练收获总结

### 新增语言特征
| 特征 | 说明 |
|---|---|
| ... | ... |

### 新增行为模式
| 模式 | 说明 |
|---|---|
| ... | ... |

### 模型已确认项
- ... ✓
- ... ✓
```

2. **更新 model.md**：将新发现的特征和模式写入 `.claude/persona/model.md`
3. **写入 CHANGELOG**：在 `.claude/persona/CHANGELOG.md` 添加新条目
4. **版本号 +0.1**
5. **宣布**：输出新版本号
6. **退出训练模式**
