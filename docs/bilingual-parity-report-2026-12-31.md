# 双语内容 parity 检查 · 2026-12-31

## 检查范围

- 44 个教程目录
- 检查 `en.mdx` / `zh.mdx` 是否成对存在
- 对比标题/描述存在性、步骤结构、`LessonTask`、`Checkpoint`、`CopyBlock`、`TimeBlock`、内部链接和正文长度

## 结果

- 44/44 教程都有英文和中文文件；没有缺失 locale 文件。
- 结构指标整体一致：步骤、检查点、时间块没有发现明显错位。
- 需要人工复核的差异候选：
  - `user-interview-1hour`：英文 11,301 字符，中文 4,599 字符；结构基本一致，但英文解释更丰富，后续应补中文细节。
  - `competitive-analysis`：英文 6,638 字符，中文 2,976 字符；结构一致，但中文可能过度压缩。
- 这次没有自动重写正文，避免把内容审核误变成机器翻译。

## 结论

双语文件完整性已经达标；**内容等价性仍需按优先级人工复核**。第一批优先处理 `competitive-analysis`，因为它本身已经被标记为 `needs-review`；之后处理 `user-interview-1hour`。

## 下一步

1. 对 `competitive-analysis` 做中英文逐节对照，补齐中文的解释、示例和限制；
2. 对 `user-interview-1hour` 做同样处理；
3. 修复后重新 build 和 Playwright；
4. 将 parity 阶段标记为 done，再进入 AI Coding 路径规整。
