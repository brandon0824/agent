# 个人简历 Skill 推荐与安装指南

本指南基于 [skills.sh](https://www.skills.sh/?q=resume) 上高安装量、高评价的开源简历套件 [paramchoudhary/resumeskills](https://www.skills.sh/paramchoudhary/resumeskills) 整理。仓库内所有技能均已通过安全审计，请根据你当前的求职/撰写阶段选择最适合的 Skill。

> 💡 **一次性安装全部 22 个简历技能**：
> ```bash
> npx skills add paramchoudhary/resumeskills
> ```
> 或按照下方推荐，仅安装特定阶段所需的技能。

---

## 推荐安装方案

### 场景 1：已有现成简历，想要全面检查与修改（最推荐首选）

- **推荐 Skill**：`resume-ats-optimizer` 与 `resume-formatter`（程序员推荐加装 `tech-resume-optimizer`）
- **Skill 页面地址**：
  - **`resume-ats-optimizer`**（ATS 机筛关键词与通过率优化，安装量 11.1K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-ats-optimizer](https://www.skills.sh/paramchoudhary/resumeskills/resume-ats-optimizer)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-ats-optimizer](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-ats-optimizer)
  - **`resume-formatter`**（简历排版结构与格式规范审计，安装量 8.2K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-formatter](https://www.skills.sh/paramchoudhary/resumeskills/resume-formatter)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-formatter](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-formatter)
  - **`tech-resume-optimizer`**（针对技术研发/程序员岗位的专项深度优化，安装量 8.6K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/tech-resume-optimizer](https://www.skills.sh/paramchoudhary/resumeskills/tech-resume-optimizer)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/tech-resume-optimizer](https://github.com/paramchoudhary/resumeskills/tree/main/skills/tech-resume-optimizer)
- **核心理由**：
  - **`resume-ats-optimizer`**：企业与招聘网站大多采用 ATS（自动化简历筛选系统）。此技能分析职位关键词覆盖率与格式阻碍，诊断为什么简历“石沉大海”，大幅提高初筛通过率。
  - **`resume-formatter`**：全方位检查简历的可读性、版面结构、逻辑层次，清理冗余废话，让 HR 在 10 秒扫读中快速捕捉亮点。
- **安装命令**：
  ```bash
  # ATS 关键词与机筛优化（首推）
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-ats-optimizer

  # 排版格式与结构审计
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-formatter

  # 技术研发岗位专属优化（选装）
  npx skills add https://github.com/paramchoudhary/resumeskills --skill tech-resume-optimizer
  ```

---

### 场景 2：正准备投递特定岗位（投递冲刺阶段最实用）

- **推荐 Skill**：`resume-tailor` + `job-description-analyzer`
- **Skill 页面地址**：
  - **`resume-tailor`**（对标岗位定制简历，安装量 8.7K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-tailor](https://www.skills.sh/paramchoudhary/resumeskills/resume-tailor)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-tailor](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-tailor)
  - **`job-description-analyzer`**（拆解岗位 JD 核心诉求，安装量 8.2K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/job-description-analyzer](https://www.skills.sh/paramchoudhary/resumeskills/job-description-analyzer)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/job-description-analyzer](https://github.com/paramchoudhary/resumeskills/tree/main/skills/job-description-analyzer)
- **核心理由**：
  - 这是直接提升面试邀请率的最有效方式。
  - 先用 `job-description-analyzer` 深度拆解用人单位的隐性需求与核心能力标签；再由 `resume-tailor` 依据目标 JD 重新对齐你的经历重点，凸显匹配度最高的技能与成果。
- **安装命令**：
  ```bash
  # 岗位针对性定制
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-tailor

  # 岗位需求深度拆解
  npx skills add https://github.com/paramchoudhary/resumeskills --skill job-description-analyzer
  ```

---

### 场景 3：正在从零写简历，或经历描述单薄（冷启动与表达打磨）

- **推荐 Skill**：`resume-section-builder` + `resume-bullet-writer` + `resume-quantifier`
- **Skill 页面地址**：
  - **`resume-section-builder`**（搭建经历骨架与各个模块，安装量 7.9K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-section-builder](https://www.skills.sh/paramchoudhary/resumeskills/resume-section-builder)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-section-builder](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-section-builder)
  - **`resume-bullet-writer`**（撰写与打磨履历要点，安装量 9.4K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-bullet-writer](https://www.skills.sh/paramchoudhary/resumeskills/resume-bullet-writer)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-bullet-writer](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-bullet-writer)
  - **`resume-quantifier`**（STAR/XYZ 原则量化数据与成果，安装量 8.0K）：
    - skills.sh: [https://www.skills.sh/paramchoudhary/resumeskills/resume-quantifier](https://www.skills.sh/paramchoudhary/resumeskills/resume-quantifier)
    - GitHub 源码: [https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-quantifier](https://github.com/paramchoudhary/resumeskills/tree/main/skills/resume-quantifier)
- **核心理由**：
  - **`resume-section-builder`**：通过互动式问答挖掘你的工作、项目与技术背景，快速整理成规范模块，告别“面对空白文档无从下手”。
  - **`resume-bullet-writer`**：将大白话的日常流水账工作，转换为以动词开头、有主谓逻辑的专业履历要点（Bullet Points）。
  - **`resume-quantifier`**：专门引导你补充业务影响度、性能提升比、效率优化等量化指标（如 Google XYZ 原则：`Accomplished [X] as measured by [Y], by doing [Z]`），大幅增加说服力。
- **安装命令**：
  ```bash
  # 模块与骨架构建
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-section-builder

  # 履历要点撰写与润色
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-bullet-writer

  # 数据量化与成果增强
  npx skills add https://github.com/paramchoudhary/resumeskills --skill resume-quantifier
  ```

---

## 最佳实践：求职三阶段组合

| 阶段 | 推荐搭配 Skill | 核心解决问题 |
| :--- | :--- | :--- |
| **阶段一：简历准备** | `resume-section-builder` + `resume-bullet-writer` + `resume-quantifier` | 摆脱空白页，写出高说服力、量化指标清晰的优质履历 |
| **阶段二：质量把关** | `resume-ats-optimizer` + `resume-formatter` (+ `tech-resume-optimizer`) | 杜绝排版暗病，提升 ATS 机筛关键词匹配与通过率 |
| **阶段三：定向投递** | `job-description-analyzer` + `resume-tailor` | 针对特定岗位精准调整，最大化面试邀约率 |
