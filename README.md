# zuel-handbook-skill

中南财经政法大学（ZUEL）校园手册技能包，适配 Marvis（马维斯）Agent 的自定义 Skill 格式。

## 功能

- 覆盖报到流程、军训攻略、宿舍条件、食堂推荐、交通快递、奖助学金、社团组织、学生活动、竞赛、体育体测等校园生活问题
- 支持三种模式：对话式问答（默认）、资料文件下发、两者结合
- 内容经过时效性筛查（见 `docs/AUDIT.md`），金额、政策、时间类信息已按最新标准修正
- 命中年度浮动项（报到时间、奖学金金额、赛事资助、票价等）时自动提示"以当年学校正式通知为准"

## 目录结构

```
zuel-handbook-skill/
├── skill.md                  # Skill 定义（YAML name/description/license + 指令）
├── data/
│   └── zuel-handbook.md      # 校园手册主数据文件
├── docs/
│   └── AUDIT.md              # 内容时效性筛查报告
└── zuel-handbook-skill.zip   # 打包好的 Skill 安装包（首层直接为 skill.md/LICENSE/data/docs）
```

## 关联到 Marvis

在 Marvis 的「链接添加」中，Skill 链接填本仓库根地址即可。为保证审核通过，`zuel-handbook-skill.zip` 首层直接是 `skill.md`、`LICENSE`、`data/`、`docs/`，其中 `skill.md` 的 YAML 头已含 `license: MIT` 声明。

## 安装到 Marvis

1. 将 `zuel-handbook-skill/` 目录（或解压 zip）放入 Marvis 用户技能目录：
   `~/Library/Application Support/com.tencent.mac.marvis/MarvisData/User/<uid>/skills/custom/`
2. 重启 Marvis 或新开一个会话，技能即被加载
3. 向 Marvis 提问中南财经政法大学相关问题时，会自动调用本技能

## 说明

- 手册中的政策、金额、时间等信息以最新官方通知为准，如有变动请以学校当年发布的通知为准

## License

This Skill is licensed under the MIT License. The complete license text is included in [LICENSE](LICENSE).

SPDX-License-Identifier: MIT
