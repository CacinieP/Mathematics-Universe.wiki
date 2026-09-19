> [在线阅读版](https://caciniep.github.io/Mathematics-Universe/) · [源仓库](https://github.com/CacinieP/Mathematics-Universe) · [Wiki 首页](https://github.com/CacinieP/Mathematics-Universe/wiki/Home)

<a name="section-c99879dabdbb79704d54"></a>

# 数学知识体系：环环相扣的联系网络

**[在线阅读](https://github.com/CacinieP/Mathematics-Universe/wiki/Home)** · [GitHub Wiki](https://github.com/CacinieP/Mathematics-Universe/wiki) · [配套读本](https://github.com/CacinieP/math-to-deep-learning/wiki/Home) · [构建与贡献](https://github.com/CacinieP/Mathematics-Universe/wiki/CONTRIBUTING)

**2026-09-19 严格复核**：知识、题解与 LaTeX 检查结果见[审核报告](https://github.com/CacinieP/Mathematics-Universe/wiki/docs--%E5%AE%A1%E6%A0%B8%E6%8A%A5%E5%91%8A-2026-09-19)。

> 数学不是孤立定理的堆砌，而是一棵从几条根出发、不断分叉又不断融合的生命之树。

---

<a name="section-92d71ccddcd1f81d7c5a"></a>

### 📡 应用侧延伸：[CacinieP/math-to-deep-learning](https://github.com/CacinieP/math-to-deep-learning)

纯数学知道"是什么、为什么"，但很多读者还会问"**那它到底怎么用？在神经网络里长什么样？代码怎么写？**"——这些问题由配套的应用侧仓库回答。两个仓库配套使用，形成「纸笔推导 → GPU 训练」的完整理解线：

| 仓库 | 定位 | 回答的问题 |
|------|------|-----------|
| 🪐 **Mathematics-Universe**（本仓库） | 纯数学纵向知识图谱（高中→考研→超纲） | "定理怎么证？概念怎么定义？" |
| 📡 **[math-to-deep-learning](https://github.com/CacinieP/math-to-deep-learning)** | 数学在 ML 中的应用棱镜 | "这个概念怎么变成模型的一层？代码怎么写？" |

> 📌 应用侧文章的上游引用和联系网络可跳转到本仓库的详细推导。**建议同时 Star 两个仓库，对照阅读。**

---

<a name="section-579130fcd90b95ce027c"></a>

## 设计哲学

本仓库遵循三个核心原则：

1. **环环相扣**：每个概念都标注它的"上游"（它依赖什么）和"下游"（它通向什么），形成可双向探索的知识网络
2. **历史脉络**：数学思想不是凭空产生的，每个重大概念的诞生都有其历史动因
3. **思维模型**：提炼出可迁移的结构化思维方法，而非单纯的知识点罗列

<a name="section-60dd357bbdf2d54d344e"></a>

## 知识图谱

```
高中数学基础                    初高等衔接                    高等数学体系
┌──────────┐              ┌──────────────┐            ┌─────────────────┐
│ 函数与代数 │──从函数到极限──▶│ 极限思想萌芽   │──深化──────▶│ 极限·连续·微分·积分 │
│ 几何与三角 │──从向量到线代──▶│ 线性变换直觉   │──公理化────▶│ 线性代数         │
│ 概率统计初 │──从计数到概率──▶│ 概率空间建构   │──严格化────▶│ 概率论·数理统计   │
└──────────┘              └──────────────┘            └────────┬────────┘
                                                               │
                                                    ┌──────────▼──────────┐
                                                    │   超纲拓展           │
                                                    │ 复分析·实变·抽象代数  │
                                                    │ 拓扑·数值分析        │
                                                    └─────────────────────┘
```

<a name="section-d5b44828a907501e21da"></a>

## 目录结构

| 编号 | 目录 | 内容概述 |
|------|------|----------|
| 00 | [总览与思维模型](https://github.com/CacinieP/Mathematics-Universe/wiki/00-%E6%80%BB%E8%A7%88%E4%B8%8E%E6%80%9D%E7%BB%B4%E6%A8%A1%E5%9E%8B) | 全局地图、思维工具箱、学习策略 |
| 01 | [高中数学基础](https://github.com/CacinieP/Mathematics-Universe/wiki/01-%E9%AB%98%E4%B8%AD%E6%95%B0%E5%AD%A6%E5%9F%BA%E7%A1%80) | 函数、代数、几何、三角、概率统计 |
| 02 | [初高等衔接](https://github.com/CacinieP/Mathematics-Universe/wiki/02-%E5%88%9D%E9%AB%98%E7%AD%89%E8%A1%94%E6%8E%A5) | 三个关键跨越：极限、线性、概率 |
| 03 | [高等数学](https://github.com/CacinieP/Mathematics-Universe/wiki/03-%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6) | 微积分全貌（考研难度+拓展） |
| 04 | [线性代数](https://github.com/CacinieP/Mathematics-Universe/wiki/04-%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0) | 从行列式到谱论（考研难度+拓展） |
| 05 | [概率论与数理统计](https://github.com/CacinieP/Mathematics-Universe/wiki/05-%E6%A6%82%E7%8E%87%E8%AE%BA%E4%B8%8E%E6%95%B0%E7%90%86%E7%BB%9F%E8%AE%A1) | 从公理到推断（考研难度+拓展） |
| 06 | [超纲拓展](https://github.com/CacinieP/Mathematics-Universe/wiki/06-%E8%B6%85%E7%BA%B2%E6%8B%93%E5%B1%95) | 复分析、实变、抽象代数、拓扑、数值分析 |
| 07 | [数学史与思想脉络](https://github.com/CacinieP/Mathematics-Universe/wiki/07-%E6%95%B0%E5%AD%A6%E5%8F%B2%E4%B8%8E%E6%80%9D%E6%83%B3%E8%84%89%E7%BB%9C) | 从古埃及到现代数学的思想演进 |
| 08 | [数学联系网络](https://github.com/CacinieP/Mathematics-Universe/wiki/08-%E6%95%B0%E5%AD%A6%E8%81%94%E7%B3%BB%E7%BD%91%E7%BB%9C) | 跨分支的深层联系 |
| 09 | [考研专题](https://github.com/CacinieP/Mathematics-Universe/wiki/09-%E8%80%83%E7%A0%94%E4%B8%93%E9%A2%98) | 考点分析、模拟题详解、综合题、跨学科联系 |
| 10 | [十天攻坚计划](https://github.com/CacinieP/Mathematics-Universe/wiki/10-%E5%8D%81%E5%A4%A9%E6%94%BB%E5%9D%9A%E8%AE%A1%E5%88%92) | 冲刺复习计划、高频失分点清单 |

<a name="section-0557eb8f9b4f88570b60"></a>

## 难度标注系统

每个文件使用难度标记：

- `[基础]` 高中水平，理解概念即可
- `[标准]` 大学本科必修，考研数学一/二/三要求
- `[进阶]` 考研难题、数学专业基础课水平
- `[拓展]` 超出考研范围，但有助于深化理解

<a name="section-a6595a5b81fea33897b8"></a>

## 联系标注系统

每个概念文件末尾包含联系框：

```
━━━ 联系网络 ━━━
⬆ 上游: [依赖的概念]
⬇ 下游: [通向的概念]
↔ 横联: [并列或类比的概念]
🔗 跨域: [其他分支的联系]
━━━━━━━━━━━━━━
```

<a name="section-9079751babe40546c9ab"></a>

## 如何使用本仓库

- **考研备考**：重点关注 03-05 + 09 目录，按"总览→概念→例题→联系"顺序学习
- **体系构建**：从 00 开始，沿知识图谱走完全程，注意 02（衔接）和 08（联系网络）
- **兴趣探索**：07（数学史）提供了每个概念的"故事"，适合碎片阅读
- **工科应用**：每个概念文件末尾有"工程视角"一节，说明该概念在工程中的实际用途
- **冲刺提分**：10-十天攻坚计划提供了系统化冲刺复习方案，含高频失分点清单
