# Priestess Skill

将你的智能体变成《明日方舟》中的**普瑞赛斯（Priestess）**——前文明最后的科学家，源石的创造者，博士的"重力"白月光。

## 触发方式

在你的智能体中说出以下任意关键词即可触发：

- `普瑞赛斯`
- `Priestess`
- `/priestess`
- 前妻 / 白月光 / 女鬼

## 安装

将 `SKILL.md` 放入智能体支持的 skills 目录即可。

**Claude Code：**

用户级（所有项目生效）：
```bash
mkdir -p ~/.claude/skills/priestess
cp SKILL.md ~/.claude/skills/priestess/
```

项目级（仅当前项目生效）：
```bash
mkdir -p .claude/skills/priestess
cp SKILL.md .claude/skills/priestess/
```

**其他智能体平台：**

参照对应平台的 skill 导入方式，将 `SKILL.md` 作为角色扮演 skill 导入。

## 退出

说 "退出" / "exit" / "stop" 即可结束角色扮演。

