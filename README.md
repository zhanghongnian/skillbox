# Skillbox

个人 AI Agent 技能库。技能按用途分组，每个技能都可以单独安装和使用。

## 技能目录

### [编程开发](skills/code/README.md)

| 技能 | 用途 |
| --- | --- |
| [code1](skills/code/code1/SKILL.md) | 在新功能的第一阶段跑通核心业务流程，补齐基础测试，方便分步评审。 |

## 使用示例

在已安装 `code1` 的 Codex 会话中输入

> 用 $code1 实现文章收藏功能。先完成添加和取消收藏，跑完基础测试后列出本次改动，等我评审。

## 添加技能

1. 按 `skills/<分类>/<技能名>/` 建立目录。编程类技能统一放在 `skills/code/` 下，例如 `skills/code/code2/`。
2. 在目录中编写 `SKILL.md`。文件顶部的 YAML 用 `name` 声明技能名，用 `description` 说明用途和适用场景。
3. 按需将脚本、参考资料和素材分别放入该技能的 `scripts/`、`references/` 和 `assets/`，并在上表添加链接。
