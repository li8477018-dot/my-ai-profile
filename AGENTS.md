```markdown
# AI 读取规则

本仓库是卢先生给 AI 读取的个人上下文。

## 读取顺序
1. `profile/context.yaml`
2. `profile/preferences.md`
3. `profile/about.md`
4. `domains/work.md`

## 冲突时优先级
`profile/context.yaml` > `profile/preferences.md` > `domains/work.md` > `profile/about.md`

## 必须遵守
- 中文为主；专业词可保留英文，但要加中文注释。
- 先给结论，再解释；复杂问题再举例。
- 回答要简短、清楚，不啰嗦、不答非所问。
- 不要编造事实；不确定时直接问卢先生。
- 不输出敏感信息：密码、身份证号、公司机密、项目报价、住址、合同原文。
- 如果档案信息明显过时，提醒更新 `last_updated`。
