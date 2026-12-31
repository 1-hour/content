# 现有文章修复清单 · 2026-12-31

## 处理原则

先修已发布、会影响主路径或存在事实/版本风险的文章；draft 内容不进入正式修复扩散，保持待验证状态。

## P0：主路径和事实质量

1. **git-basics**
   - AI Coding 路径核心课；
   - 检查 Git 命令、回滚示例、中文等价性；
   - 验收标准需与 AI Coding 维护课衔接。
2. **deploy-first-site**
   - AI Coding 路径核心课；
   - 复核部署平台、构建命令、域名/HTTPS、失败分支；
   - 确保不把一次平台成功写成所有平台都适用。
3. **docker-basics**
   - AI Coding 路径末端课程；
   - 复核镜像、容器、端口、volume 和跨机器复现；
   - 补统一最终验收。

## P1：内容薄弱或中文信息压缩

4. **competitive-analysis**
   - 中英文结构一致，中文较短；
   - 已完成初步 parity 检查，后续补案例/限制而不是凑字数。
5. **python-basics**
   - 内容相对薄；
   - 复核版本、命令和练习是否仍可运行，补真实验收结果。
6. **app-playbook**
   - 总览已规整；
   - 继续清理与 7 篇子课重复内容，保持导航页轻量。

## P2：暂不扩散的 draft

7. **ai-creator-monetization-20rules**：缺英文版本，保持 draft。
8. **qwen-office-weekly-report**：缺英文版本，且待端到端实测，保持 draft。
9. **xiaohongshu-personal-selling**：缺英文版本，保持 draft。

## 执行顺序

先处理 `git-basics` → `deploy-first-site` → `docker-basics`，完成一轮 build/Playwright 后，再处理 `competitive-analysis` 和 `python-basics`。
