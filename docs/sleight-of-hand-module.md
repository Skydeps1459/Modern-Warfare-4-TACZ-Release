# 灵巧快手（Sleight of Hand）模块配件 — 机制与接线交接

> 2026-12-13。模块物品本体已建；**图标待用户给文件**；**换弹动画重定向待用户的枪**。
> 依赖：客户端 TACZ ≥ 1.2.0 + TACZExpands(Arcana) 1.4.2（`module` 附件槽由它注册）。

## 1. 已建好的模块物品（type = module）

| 文件 | 内容 |
|---|---|
| `data/mw4/index/attachments/sleight_of_hand.json` | `type:"module"`，name/tooltip/display/data 指向 |
| `assets/mw4/display/attachments/sleight_of_hand_display.json` | 仅 `slot` + install/uninstall 音效（纯动画模块无需 3D 模型，参照 ammo_mod） |
| `data/mw4/data/attachments/sleight_of_hand_data.json` | `weight 0.1`（暂未加数值效果） |
| `assets/mw4/lang/{zh_cn,en_us}.json` | `灵巧快手` / `Sleight of Hand` + desc |

- **图标待补**：`assets/mw4/textures/attachment/slot/sleight_of_hand.png`（display 的 `slot` 已指向它，**文件还没放**）。
- **未挂任何枪**：没进任何 `allow_attachments`，符合"暂不全枪开放"。

## 2. 反汇编确认的机制（TACZExpands/Arcana，字符串已解密）

- `module` 是注册附件类型：`AttachmentType.valueOf("module")`；语言键 `tooltip.tacz.attachment.module`=模块配件；
  独立创造页签 `itemGroup.tab.taczexpands.module`；模型挂点 `module_pos`/`module_default`、相机 `refit_module_view`。
- **装备→换动画**靠枪包根目录 `gunpack_skills.json` 的技能系统：
  - `SkillConfig(name, lore, guns, attachments, trigger, flags, conditions, actions, reverseActions)`
  - 触发器枚举含 `ON_CHANGE_ATTACHMENT`、`ON_OFF_HAND`、`ON_AIM`、`ON_JUMP`、`ON_PRE_RELOAD` 等。
  - 条件：`HasAttachment(attachments, useRegex)`、`IsChangeAttachment(prev, now, useRegex)`。
  - **`Animation` 动作**：`(action, track, name, to, blending, playMode, transitionTime, selector, volatile, delay)`
    - `action` = `ADD_REDIRECT` / `REMOVE_REDIRECT`（把动画 `name` 重定向到 `to`，**不改枪的状态机**）。
    - `playMode` = `once_hold` / `once_stop` / `loop` / `stop`。
  - 装上模块 → `actions` 加 `ADD_REDIRECT`；卸下 → `reverseActions` 用 `REMOVE_REDIRECT` 撤销。

## 3. ISO45 已接入（2026-12-13，版本 1.16.0-Release）

ISO45 是首把开放模块的枪。**模块不改变外观**（sleight_of_hand display 只有 slot，无 3D 模型），
**装上后改变各个换弹动画** —— ISO45 源动画自带快速换弹片段，正好做重定向目标：

| 基础片段（状态机播放） | 装模块后重定向到 |
|---|---|
| `reload_tactical` | `reload_fast` |
| `reload_tactical_ads` | `reload_fast_ads` |
| `reload_empty` | `reload_empty_fast` |
| `reload_empty_ads` | `reload_empty_fast_ads` |

已完成：`allow_attachment_types` 含 `"module"`（禁 stock/extended_mag/laser）；
白名单 `allow_attachments/iso45.json` 含 `mw4:sleight_of_hand`；geo 补 `module_pos`/`refit_module_view`。

### 重定向技能（2026-12-13 已落地）

**实证结论**：技能 body 是 **YAML 文件**，放游戏目录 `config/taczexpands/skills/<技能名>.yaml`
（`VZAiFpbh` 枚举 SKILL→skills；配置类 `wO7dXtpN` 含 `skills/`、`conditions/`、`actions/` 及官方
`example.yaml.disabled`）；枪包侧 `assets/mw4/gunpack_skills.json`（loader `YgNu7gPs`，
`ResourceLocation(namespace, "gunpack_skills.json")`）做 `{gunId:[技能名]}` 引用。
两者**都要部署**：YAML 在实例 `config/`，json 在枪包 zip。

- 已写 `config/taczexpands/skills/iso45_soh_enable.yaml`（装模块 add_redirect ×4）与
  `iso45_soh_disable.yaml`（卸模块 remove_redirect ×4），复制到 4 个实例。
- 条件用 `IsChangeAttachment(prev="tacz:empty", now="mw4:sleight_of_hand")` 区分装/卸。
- `Animation.action` 序列化值 = `add_redirect` / `remove_redirect`（小写）；`playMode`=`once_stop`。
- 枪包 `gunpack_skills.json` = `{"mw4:iso45":["iso45_soh_enable","iso45_soh_disable"]}`。

**待游戏内实测**：装/卸模块是否真的切换/撤销四条换弹动画。schema 全部来自官方 `example.yaml.disabled`
与反汇编，但 `IsChangeAttachment` 的 prev/now 精确语义（now="tacz:empty" 是否正确）需实测确认；
若装/卸不触发，改用 `HasAttachment` 条件或 `ReverseActions`。

实际落地文件（YAML，示例见 `E:\-shot 2.6.8\.minecraft\versions\1.20.1-Forge_47.4.10\config\taczexpands\skills\example.yaml.disabled`）：

```yaml
Name: "iso45_soh_enable"
Guns: ["mw4:iso45"]
Trigger: "ON_CHANGE_ATTACHMENT"
Conditions:
- !<IsChangeAttachment>
  prev: "tacz:empty"
  now: "mw4:sleight_of_hand"
  useRegex: false
Actions:
- !<Animation>
  action: "add_redirect"
  track: 0
  name: "reload_tactical"
  to: "reload_fast"
  blending: true
  playMode: "once_stop"
  transitionTime: 0.0
  selector: null
  volatile: null
  delay: null
  # … 另三条 ads / empty 同理
ReverseActions: null
```
`Animation` 动作字段 `(action, track, name, to, blending, playMode, transitionTime, selector, volatile, delay)`；
`action` 序列化值 = `add_redirect`/`remove_redirect`/`play`/`stop`（小写，已反汇编 `qjIb2niB` 确认）；
`playMode`=`once_hold`/`once_stop`/`loop`/`stop`。

**下一步**：游戏内实测装/卸模块换弹切换、其它枪不受影响。若 `IsChangeAttachment` 的 now 值写法不对
（装/卸不触发），改 `HasAttachment` 条件或 `ReverseActions`。

## 4. 当前状态

- 手套图标已装（`MW4_icons_new\perk_icon_fastreload.png` → slot/sleight_of_hand.png）。
- ISO45 已整合并部署（1.16.0-Release）；hud/slot 用用户提供的 `MW4_icons_new\ISO45_{hud,slot}.png`。
- 模块可装备、不改外观；**换弹重定向待技能body来源确认**（见 §3）。