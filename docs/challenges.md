# 可选独立挑战
在每种语言的教程 MDX frontmatter 中添加（省略则不显示）：
```yaml
challenge:
  version: 1
  title: 独立挑战 · 补测试
  prompt: 在练习仓库给空输入补测试。
  checks:
    - 我确认了预期结果。
    - 我运行测试并记录了实际结果。
```
版本必须是正整数，文案非空，检查项至少一条且不可重复。各语言版本号和检查项顺序、含义必须一致，浏览器按 slug、版本和数组位置共享自评。增删、重排或改变含义时同步升级版本；纯翻译不用升级。构建时校验，页面和 `/agents/<slug>.<locale>.json` 共用配置。不要写入秘密或把自评描述为自动验证。

可选 `challenge.localTest` 包含非空 `source`（独立测试源码）和 `command`（如 `node --test verify.cjs`）。双语共用相同测试，prompt 写明文件名、目录、审阅要求和通过范围。Agent JSON 仅供阅读，不自动执行。禁止上传、读取密钥或自动勾选。站点构建后，维护者审阅源码再运行 `node scripts/check-local.cjs`，用临时项目验证正反例。
