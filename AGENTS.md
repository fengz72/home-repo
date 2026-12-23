# home-repo Agent 工作约定

本文件约束在本仓工作的自动化 Agent。

## 仓库定位

个人工作主仓：所有内容集中放在这一个仓库中。开发内容放在 `workspace/`，第三方知识库通过 submodule 引入到 `ref/`，LLM Wiki 文档维护在 `wiki/`，聊天记录归档在 `chats/`。

## 目录结构

- `workspace/` —— 需要开发的内容（项目、代码、实验）
- `ref/` —— 第三方参考仓库（git submodule，只读）
  - `ref/cannbot-skills/` —— CANNBot Agent 开发平台 Skills
  - `ref/cannbot-knowledge/` —— cannbot-knowledge 知识库
- `wiki/` —— LLM Wiki 文档
- `chats/` —— 聊天记录归档
- `.agent/` —— 本仓的 Agent skills

## 工作边界

- `ref/` 下是 submodule，只作参考阅读，不要在其中修改或提交内容；需要引用的内容复制到 `workspace/` 或 `wiki/` 中。
- 只修改当前任务需要的文件，不要顺手格式化或重写无关内容。
- 有更简单的实现方案时，主动提出。
- 未经用户明确要求，不执行 commit、push、merge、tag。
- 未经用户明确要求，不修改 submodule 指向的 commit 或 `.gitmodules`。

## 维护本文件

- 仓库定位、目录结构或约束发生变化时，同步更新本文件。
