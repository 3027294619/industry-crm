# 工业互联网 CRM 系统

> 2027 届毕业设计 · 方向一 · 指导老师：蒋文明
> 作者：赵骏辉（学号 2505273232，互联 2531）

## 选题

**《基于 agent-skills / pstack 的工业互联网 CRM 系统开发——集成 AI 视频素材生成 Skills 子系统》**

以 SWE Skills（agent-skills、pstack、mattpocock）驱动编码 Agent，完成工业互联网 CRM 的核心业务闭环；在此基础上扩展一个可编程的视频素材生成子系统，体现"素材生成侧本地化部署、数据不出厂"的工业场景约束。

## 技术栈

| 层 | 选型 | 说明 |
|---|---|---|
| 后端 | FastAPI + SQLite | 后期可平滑迁 MySQL |
| 前端 | Vue 3 / 原生页面 | 优先保证可演示 |
| 数据 | 客户、联系人、商机、订单、工单 | 工业场景增加设备与产线维度 |
| 扩展 | Modbus / MQTT | 预留 IoT 数据接入点 |
| 视频子系统 | ComfyUI + Wan2.2（本地） | 可编程、离线、零边际成本 |

## Agent 选型

| 层 | 工具 | 成本 |
|---|---|---|
| 版本控制 | GitHub 私有仓库 | 免费 |
| 编排 | Orca（备 T3 Code） | MIT 开源，免费 |
| 协同 | Multica | 免费，已加入课题组工作区 |
| 执行 | Qoder CLI CN / Gemini CLI | 免费额度起步 |
| 模型 | 免费额度 → BYOK DeepSeek | ¥0 起步，全程约 ¥10–30 |
| 本地副手 | Qwen3-8B（LM Studio） | 零成本 |
| 文档 | 豆包工作 / 飞书多维表格 | 免费 |
| 兜底 | DeepSeek Harness | MIT 开源 |

## Skills

学习与使用顺序：

1. `agent-skills`（Addy Osmani）—— 通用工程规范
2. `pstack`（Lauren Tan，含 poteto-mode）—— 工作流编排
3. `mattpocock`（含 grill-with-docs）—— 需求审讯与文档
4. `gstack`（Garry Tan）—— 评审、QA、影响面分析

本地路径：`D:\小客气\skills-repos\`

## 目录结构

```
src/        应用代码（后端 / 前端）
docs/       需求 spec、ADR、论文材料
tests/      测试用例
scripts/    本地工具脚本
```

## 进度

- [x] 工具链就位（Orca / Multica / Qoder CLI / GitHub）
- [x] GitHub 仓库建立
- [ ] CRM 需求 spec（grill-with-docs 审讯产出）
- [ ] 客户与联系人模块（CRUD + 测试）
- [ ] 订单 / 工单模块
- [ ] 视频素材子系统接入
- [ ] 开题报告与论文初稿

## 说明

本仓库代码由编码 Agent 在 Skills 约束下生成，提交记录保留 Agent 协作过程，作为方法论验证的一部分。
