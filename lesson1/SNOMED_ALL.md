# SNOMED_ALL.csv 数据文档

## 文件概述

| 属性 | 说明 |
|------|------|
| **文件名** | SNOMED_ALL.csv |
| **文件路径** | `lesson1/SNOMED_ALL.csv` |
| **数据类型** | 医学术语标准词表 |
| **来源标准** | SNOMED CT (Systematized Nomenclature of Medicine Clinical Terms) |
| **用途** | 医疗概念标准化、RAG 知识库检索、术语编码映射 |

---

## SNOMED CT 简介

SNOMED CT 是全球最全面的临床术语系统，由国际卫生术语标准制定组织 (IHTSDO) 维护。它提供了一套标准化的医学概念编码体系，用于：

- 电子病历中的临床描述标准化
- 医疗数据分析与统计
- 不同系统间的医疗数据交换
- 临床决策支持系统
- 医学研究与流行病学调查

---

## 数据字段详解

### 1. concept_id

| 属性 | 说明 |
|------|------|
| **字段名** | concept_id |
| **数据类型** | 整数 (Integer) |
| **示例值** | `42538812`, `4084170` |
| **说明** | 概念的唯一内部标识符，通常由 OMOP CDM 或特定系统分配 |
| **用途** | 数据库主键，用于关联其他表中的概念引用 |

**注意**：这个 ID 是特定系统（如 OMOP CDM）内部使用的，不同系统的 concept_id 可能不同。

---

### 2. concept_name

| 属性 | 说明 |
|------|------|
| **字段名** | concept_name |
| **数据类型** | 字符串 (String) |
| **示例值** | `Somatic hallucination`（躯体幻觉）, `Non-allergic anaphylaxis caused by whole blood`（由全血引起的非过敏性过敏反应） |
| **说明** | 概念的显示名称，即该医学术语的常用表述；实际数据里通常是英文，阅读时可结合中文翻译理解 |
| **用途** | 用户界面展示、搜索索引、自然语言处理 |

---

### 3. domain_id

| 属性 | 说明 |
|------|------|
| **字段名** | domain_id |
| **数据类型** | 字符串 (String) |
| **示例值** | `Condition`（疾病/病症）, `Procedure`（操作/程序）, `Drug`（药物）, `Observation`（观察/检查） |
| **说明** | 概念所属的领域/类别，用于分类和筛选 |

**常见 domain_id 值及含义**：

| domain_id | 中文含义 | 说明 |
|-----------|----------|------|
| `Condition` | 疾病/病症 | 诊断、症状、综合征等临床发现 |
| `Procedure` | 操作/程序 | 医疗操作、手术、治疗程序 |
| `Drug` | 药物 | 药品、化学物质、生物制品 |
| `Observation` | 观察/检查 | 体征、测量、临床观察结果 |
| `Measurement` | 测量 | 实验室检验、生理测量值 |
| `Spec Anatomic Site` | 解剖部位 | 身体结构、解剖位置 |
| `Specimen` | 标本 | 生物样本类型 |
| `Location` | 地点 | 事件发生地点 |

---

### 4. vocabulary_id

| 属性 | 说明 |
|------|------|
| **字段名** | vocabulary_id |
| **数据类型** | 字符串 (String) |
| **示例值** | `SNOMED` |
| **说明** | 概念来源的词表标识 |
| **用途** | 标识术语来自哪个标准词表 |

本文件中所有记录的 vocabulary_id 都是 `SNOMED`，表示这些概念都来自 SNOMED CT 标准。

---

### 5. concept_class_id

| 属性 | 说明 |
|------|------|
| **字段名** | concept_class_id |
| **数据类型** | 字符串 (String) |
| **示例值** | `Clinical Finding`（临床发现）, `Disorder`（疾病/障碍）, `Procedure`（操作）, `Substance`（物质） |
| **说明** | SNOMED CT 内部的概念分类 |

**常见 concept_class_id 值**：

| concept_class_id | 中文含义 | 说明 |
|------------------|----------|------|
| `Clinical Finding` | 临床发现 | 症状、体征、观察结果 |
| `Disorder` | 疾病/障碍 | 明确的医学诊断 |
| `Procedure` | 操作 | 医疗干预程序 |
| `Substance` | 物质 | 药物、化学物质 |
| `Observable Entity` | 可观察实体 | 可测量的医学实体 |
| `Body Structure` | 身体结构 | 解剖学结构 |
| `Specimen` | 标本 | 生物样本 |
| `Location` | 地点 | 地理位置或场所 |

---

### 6. standard_concept

| 属性 | 说明 |
|------|------|
| **字段名** | standard_concept |
| **数据类型** | 字符串 (String) |
| **示例值** | `S`, 空值 |
| **说明** | 标识是否为标准概念 |

**取值说明**：

| 值 | 含义 |
|----|------|
| `S` | Standard - 标准概念，推荐使用 |
| `C` | Classification - 分类概念 |
| 空值 | 非标准概念，可能是过时或特定用途的概念 |

---

### 7. concept_code

| 属性 | 说明 |
|------|------|
| **字段名** | concept_code |
| **数据类型** | 字符串 (String) |
| **示例值** | `762620006`, `241944009` |
| **说明** | SNOMED CT 的官方概念编码 (SCTID) |
| **用途** | 与外部 SNOMED CT 系统交换数据时使用 |

**特点**：
- SNOMED CT 的概念编码是全球唯一的
- 编码格式为纯数字，长度通常为 6-18 位
- 可以在 [SNOMED CT 浏览器](https://browser.ihtsdotools.org/) 中查询

---

### 8. valid_start_date

| 属性 | 说明 |
|------|------|
| **字段名** | valid_start_date |
| **数据类型** | 日期 (YYYYMMDD 格式) |
| **示例值** | `20180131`, `20020131` |
| **说明** | 概念在该词表中开始生效的日期 |
| **用途** | 版本控制，判断概念何时被引入 |

---

### 9. valid_end_date

| 属性 | 说明 |
|------|------|
| **字段名** | valid_end_date |
| **数据类型** | 日期 (YYYYMMDD 格式) |
| **示例值** | `20991231` |
| **说明** | 概念在该词表中失效的日期 |
| **用途** | 版本控制，判断概念是否仍然有效 |

**注意**：`20991231` 通常表示该概念当前仍然有效，没有计划失效日期。

---

### 10. invalid_reason

| 属性 | 说明 |
|------|------|
| **字段名** | invalid_reason |
| **数据类型** | 字符串 (String) |
| **示例值** | 空值, `D`, `U` |
| **说明** | 概念失效的原因 |

**取值说明**：

| 值 | 含义 | 说明 |
|----|------|------|
| 空值 | 有效 | 概念当前有效 |
| `D` | Deleted | 概念被删除 |
| `U` | Updated | 概念被更新/替换 |
| `R` | Renamed | 概念被重命名 |

---

### 11. FSN (Fully Specified Name)

| 属性 | 说明 |
|------|------|
| **字段名** | FSN |
| **数据类型** | 字符串 (String) |
| **示例值** | `Somatic hallucination (finding)`, `Non-allergic anaphylaxis caused by whole blood (disorder)` |
| **说明** | 概念的完整规范名称，包含语义标签 |
| **用途** | 消除歧义，精确标识概念含义 |

**特点**：
- FSN 以括号中的语义标签结尾，如 `(finding)`, `(disorder)`, `(procedure)`
- 一个概念可能有多个同义词，但只有一个 FSN
- 对于机器理解和语义推理非常重要

---

## 数据示例解析

### 示例 1：疾病概念

```csv
concept_id: 42538812
concept_name: Somatic hallucination
concept_name_zh: 躯体幻觉
domain_id: Condition
vocabulary_id: SNOMED
concept_class_id: Clinical Finding
standard_concept: S
concept_code: 762620006
valid_start_date: 20180131
valid_end_date: 20991231
invalid_reason: (空)
FSN: Somatic hallucination (finding)
FSN_zh: 躯体幻觉（临床发现）
```

**解读**：这是一个关于"躯体幻觉"的临床发现概念，SNOMED 编码为 762620006，是标准概念，从 2018 年 1 月 31 日开始生效。这里的 `finding` 可理解为“临床发现”。

---

### 示例 2：操作概念

```csv
concept_id: 40447056
concept_name: Venom immunotherapy
concept_name_zh: 毒液免疫治疗

domain_id: Procedure
vocabulary_id: SNOMED
concept_class_id: Procedure
standard_concept: S
concept_code: 243189001
valid_start_date: 20220228
valid_end_date: 20991231
invalid_reason: (空)
FSN: Venom immunotherapy (regime/therapy); Venom immunotherapy (procedure); Venom immunotherapy [Ambiguous]
FSN_zh: 毒液免疫治疗（治疗方案/疗法）；毒液免疫治疗（操作）；毒液免疫治疗[有歧义]
```

**解读**：这是一个关于"毒液免疫治疗"的操作概念，有多个同义词表述。其中 `regime/therapy` 可理解为“治疗方案/疗法”，`Ambiguous` 表示该术语在某些上下文里存在歧义。

---

### 示例 3：药物/物质概念

```csv
concept_id: 4009400
concept_name: Para-methyl hippurate
concept_name_zh: 对甲基马尿酸

domain_id: Drug
vocabulary_id: SNOMED
concept_class_id: Substance
standard_concept: (空)
concept_code: 102652007
valid_start_date: 20020131
valid_end_date: 20991231
invalid_reason: (空)
FSN: Para-methyl hippurate (substance); para-Methyl hippurate (substance); para-Methylhippurate (substance)
FSN_zh: 对甲基马尿酸（物质）；对甲基马尿酸（物质）；对甲基马尿酸（物质）
```

**解读**：这是一个化学物质概念。`substance` 可以理解为“物质”。注意 `standard_concept` 为空，表示它可能不是 OMOP CDM 中的标准药物概念。

---

## 英文医学词汇速查

| 英文 | 中文 |
|------|------|
| hallucination | 幻觉 |
| somatic | 躯体的 |
| anaphylaxis | 过敏性休克 / 严重过敏反应 |
| non-allergic | 非过敏性的 |
| whole blood | 全血 |
| finding | 临床发现 |
| disorder | 疾病 / 障碍 |
| procedure | 操作 / 医疗程序 |
| substance | 物质 |
| observable entity | 可观察实体 |
| specimen | 标本 |
| body structure | 身体结构 |
| venom | 毒液 |
| immunotherapy | 免疫治疗 |
| ambiguous | 有歧义的 |

---

## 常见使用场景

### 1. 构建医学知识库 (RAG)

```python
import pandas as pd

# 读取数据
df = pd.read_csv('SNOMED_ALL.csv')

# 筛选特定领域的概念
conditions = df[df['domain_id'] == 'Condition']

# 构建搜索索引
# 可以基于 concept_name 和 FSN 构建向量嵌入
```

### 2. 术语标准化/编码映射

```python
# 根据名称查找 SNOMED 编码
def find_snomed_code(term_name):
    matches = df[df['concept_name'].str.contains(term_name, case=False, na=False)]
    return matches[['concept_code', 'concept_name', 'FSN']]

# 示例：查找与 "hallucination" 相关的概念
results = find_snomed_code('hallucination')
```

### 3. 数据清洗与验证

```python
# 只使用标准概念
standard_concepts = df[df['standard_concept'] == 'S']

# 过滤掉已失效的概念
active_concepts = df[df['invalid_reason'].isna()]
```

---

## 注意事项

1. **编码版本**：SNOMED CT 定期更新，concept_code 相对稳定，但 concept_id 可能因系统而异
2. **许可证**：SNOMED CT 在部分国家/地区需要许可证，使用时请注意合规性
3. **数据完整性**：本文件可能只包含 SNOMED CT 的子集，不是所有概念
4. **多语言**：原始 SNOMED CT 支持多语言，本文件似乎是英文版本

---

## 相关资源

- [SNOMED CT 官方网站](https://www.snomed.org/)
- [SNOMED CT 浏览器](https://browser.ihtsdotools.org/)
- [OMOP CDM 文档](https://ohdsi.github.io/CommonDataModel/)
- [Athena 术语浏览器](https://athena.ohdsi.org/) - OHDSI 的医学术语查询工具

---

## 文件统计信息（可选）

如需了解文件的统计信息，可以运行以下 Python 代码：

```python
import pandas as pd

df = pd.read_csv('SNOMED_ALL.csv')

print(f"总记录数: {len(df)}")
print(f"\n按 domain_id 分布:")
print(df['domain_id'].value_counts())
print(f"\n按 concept_class_id 分布:")
print(df['concept_class_id'].value_counts())
print(f"\n标准概念数量: {df['standard_concept'].notna().sum()}")
```

---

*文档生成日期：2026-04-05*
