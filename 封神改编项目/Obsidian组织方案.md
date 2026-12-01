# Obsidian 文档规范与索引体系

以 `封神改编项目/` 为 Obsidian 仓库，开启核心插件 Bases、Backlinks、Search、Bookmarks、Tags View 与 Properties View。将 [README](README.md) 加入书签作为 Home。目录归档，索引导航，Properties 管理，链接关联，来源验证，Bases 提供审核视图。整个体系只依赖原生功能。

## 导航与目录

Home → [世界观大纲](世界观大纲.md)、[玩法设计索引](玩法设计索引.md)、[来源索引](来源索引.md)、[设计决策索引](设计决策索引.md) → 独立知识笔记。一个知识笔记维护一个可独立审核的主题，正文应说明它定义什么与适用范围。世界观、玩法、决策、来源四个目录存放正式笔记，同时提供审核覆盖范围。`审核/` 存 Bases，`模板/` 存模板，MOC 在库根。新增跨领域 MOC 时可链接同一份原文。

## Properties

从[正式笔记模板](模板/正式笔记.md)复制。`id`、`type`、`status`、`evidence`、`parent` 为文本；`sources`、`related`、`depends_on`、`derived_from`、`contradicts` 为列表；`reviewed` 为复选框，`review_date` 为日期，`tags` 为 Obsidian 原生标签列表。链接值使用带引号的 `"[[标题]]"`。空列表用 `[]`，未审核日期留空。ID 使用稳定前缀 `WR`、`WC`、`WS`、`GS`、`ME`、`D`、`SRC`，文件名保留编号。

| 字段 | 固定值与含义 |
|---|---|
| `type` | `world_rule` 世界规则、`world_concept` 概念、`world_system` 世界体系、`game_system` 游戏系统、`mechanic` 机制、`decision` 决策、`source` 来源 |
| `status` | `draft` 草案、`review` 待审、`approved` 已批准、`deprecated` 已废弃 |
| `evidence` | `primary_source` 原典、`adaptation` 改编、`project_decision` 项目决定、`derived` 推导、`unverified` 未核实 |

`status` 描述决策进度，`evidence` 描述依据性质。人工审核当前正文后才设 `reviewed: true`，填写 ISO 日期，并在审核记录注明审核人、结论和影响。正文实质变更后重置当前标记，保留审核历史。

## 依据、关系和冲突

- `parent` 指向所属 MOC。`related` 用于横向关联，`depends_on` 记录规则成立所需的依赖，`derived_from` 记录实际推导输入，`contradicts` 登记已发现的冲突。用 Backlinks 从原文回查受影响的笔记，无须为一般依赖人工复制反向字段。
- 来源笔记记录 SRC 编号、作品、具体版本、章回／页码／集数、可核实原文或摘要及关联概念。资料不全时标记未核实。正文用 `[[来源笔记#具体位置]]` 引用，并区分原典事实、改编作品记载、项目解释、新增规则及逻辑推导。玩法引用参考作品时写清观察依据和本作采用范围。
- 比较同一对象、同一时点及适用条件再判定冲突。真实冲突填写 `contradicts`、加 `review/conflict`，正文记录双方条款、条件、影响与裁定进度。疑似重复先全文搜索和看反向链接，确认后用唯一条目统一维护。Bases 可以列出登记和缺项，逻辑审查由人工完成。

## 审核与搜索

打开 [文档审核](审核/文档审核.base)、[世界观审核](审核/世界观审核.base) 或 [游戏设计审核](审核/游戏设计审核.base)。先看缺项、冲突、未核实和待审核，再打开正文与出处。世界观和游戏面板按归档目录覆盖正式条目，因此误填或漏填 `type` 的笔记仍可见；归档位置和类型须在人工审核中核对。空关系列表可以表示该关系不适用。来源笔记的 `sources` 可为空，其出处位置维护在正文。

在 Search 中运行下列查询，用 Bookmarks 收藏搜索结果。标签仅用于跨域提示，如 `#review/conflict`、`#review/source-check`、`#review/consistency`、`#attention`。

| 查询 | 用途 |
|---|---|
| `[status:draft]` / `[status:review]` | 查草案或待审核 |
| `[evidence:unverified]` | 查未核实依据 |
| `[reviewed:false]` | 查尚未人工审核 |
| `tag:#review/conflict` | 查冲突标记 |
| `path:"世界观/"` | 查世界观目录 |
| `"元炁"` | 查术语出现位置，协助定位重复定义 |
| `[id:WR-001]` | 通过稳定 ID 精确定位 |

移动或重命名时核对原文链接、章节定位、属性关系和 MOC。个人书签及工作区布局由客户端保存。

官方文档：[Properties](https://help.obsidian.md/properties) · [Bases 语法](https://help.obsidian.md/bases/syntax) · [Search](https://help.obsidian.md/plugins/search)
