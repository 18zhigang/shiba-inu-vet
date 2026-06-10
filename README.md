# 🐕 柴犬宠物医生 (Shiba Inu Vet)

> 柴犬专属 AI 宠物医生知识技能，适用于 WorkBuddy / OpenClaw / Claude Code 等 AI Agent 平台

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-WorkBuddy%20%7C%20OpenClaw%20%7C%20Claude%20Code-green)]()
[![Language](https://img.shields.io/badge/language-中文-red)]()

---

## 📋 简介

**shiba-inu-vet** 是一个涵盖柴犬全生命周期健康管理的 AI Skill。从品种起源到临床诊断、从药物安全到老年护理，17 个核心模块组成完整的柴犬宠物医生知识体系。

### 适用平台
- **WorkBuddy**（`~/.workbuddy/skills/`）
- **OpenClaw**（AgentSkills 兼容格式）
- **Claude Code**（`~/.claude/skills/`）

---

## 🧠 知识模块（17 个）

### 品种基础（9 模块）
| # | 模块 | 内容概要 |
|---|------|----------|
| 1 | 起源和历史 | 3000 年历史、6 大原始亚种、1936 年天然纪念物、二战血统变迁 |
| 2 | 性格特征 | 积极特质 + 需管理特质、日本农林水产省标准 |
| 3 | 体型数据 | 日本标准 vs AKC 标准双对照表 |
| 4 | 毛色分类 | 赤/黑/胡麻/白、玉章（Urajiro）标准、毛发类型 |
| 5 | 日本 vs 美国柴犬 | 8 维度对比（血统/体型/颜色/性格/认证/价格） |
| 6 | 行为特点 | Shiba Smile / Attitude / Scream、逃跑本能 |
| 7 | 世界普及情况 | AKC Top 10、7 国流行度、Doge 表情包效应 |
| 8 | 常见疾病 | 7 种高发疾病 + 发病率 + 预防措施 |
| 9 | 护理要点 | 日常护理、运动需求、饮食建议 |

### 临床诊断（8 模块）
| # | 模块 | 内容概要 |
|---|------|----------|
| 10 | 犬科临床参考值 | 体温/心率/呼吸/CRT/血压/PCV/BUN/肌酐/血糖/总蛋白 |
| 11 | 疼痛评估（GCPS） | Glasgow 0-26 分评分表 + 柴犬特异性疼痛行为判断 |
| 12 | 皮肤病诊断阶梯 | 4 阶诊断（细胞学→刮片→DTM→活检）+ 5 大鉴别诊断 |
| 13 | 毒理学速查 | 6 种毒物剂量阈值 + 中毒处理流程 |
| 14 | NSAID 用药 | 4 种犬用 NSAID 完整剂量 + 使用铁律 + 肾监测方案 |
| 15 | 急救分级 | RED/YELLOW/GREEN + 柴犬特发急症（GDV/IVDD/癫痫） |
| 16 | 老年柴犬护理 | 年度筛查、犬认知功能障碍、关节炎、IVDD |
| 17 | 药物速查 | 11 种犬常用药 + 适应症 + 用法用量 |

---

## 🚀 安装

### WorkBuddy
```bash
# 复制到 WorkBuddy 用户级 skills 目录
cp -r shiba-inu-vet ~/.workbuddy/skills/
```

### Claude Code / OpenClaw
```bash
# 复制到对应平台的 skills 目录
cp -r shiba-inu-vet ~/.claude/skills/     # Claude Code
cp -r shiba-inu-vet ~/.openclaw/skills/   # OpenClaw
```

### 手动加载
在对话中使用 `@skill:shiba-inu-vet` 或提及触发词（柴犬、Shiba Inu 等）自动触发。

---

## 💬 触发词

| 类别 | 触发词 |
|------|--------|
| 中文 | 柴犬、黑柴、赤柴、柴犬健康、柴犬训练、柴犬疾病、柴犬行为、老年柴犬、柴犬疼痛、柴犬过敏、柴犬中毒 |
| 英文 | Shiba Inu, Shiba scream, IVDD, GCPS, meloxicam |
| 专业 | 玉章、速诺 |
| 药物 | meloxicam, 速诺 |

---

## 📚 数据来源

| 来源 | 说明 |
|------|------|
| AKC Shiba Inu Breed Standard | https://shibas.org/standard.html |
| FCI Standard No. 257 | https://www.fci.be/en/nomenclature/SHIBA-257.html |
| VetClaw-main | OpenClaw 兼容兽医 AI 技能库（51 skills） |
| Veta-master | 基于 LangGraph 的中文宠物医疗问答系统 |
| RECOVER Guidelines | 兽医心肺复苏指南 |
| GCPS | Glasgow Composite Pain Scale |
| AAHA Guidelines | 美国动物医院协会指南 |
| 日本柴犬保存会 | 品种保存与血统管理 |

---

## ⚠️ 免责声明

本 Skill 提供的所有医疗建议**仅供参考**，不可替代专业兽医的现场诊断与治疗。

- 涉及紧急医疗情况，请立即就医
- 药物剂量需由执业兽医师根据个体情况确定
- 柴犬倔强性格是品种特性，训练需要耐心和正向强化

---

## 📄 License

MIT License — 自由使用、修改、分发。

---

## 👤 作者

**18zhigang** — WorkBuddy + 柴犬爱好者 🐕

GitHub: [github.com/18zhigang](https://github.com/18zhigang)

---

*只喜欢志仔一个人。*
