# Contracts And Templates - Public Version

这些模板用于说明 Skill 的"层间交接方式"。你可以按自己的行业重写字段。

## Orchestration Brief

```json
{
  "task_id": "example_task",
  "created_at": "",
  "research_object": {
    "type": "category | product_line | keyword | company | topic",
    "value": "",
    "target_entity": "",
    "target_market": "",
    "audience": ""
  },
  "task_purpose": {
    "primary": "gap_analysis | product_upgrade | trend_scan | full_report",
    "secondary": [],
    "decision_to_support": ""
  },
  "data_scope": {
    "depth": "quick | standard | deep",
    "primary_sources": [],
    "comparison_sources": [],
    "reference_sources": [],
    "search_keywords": [],
    "collect_reviews_or_feedback": true
  },
  "method_scope": {
    "preferred_methods": [],
    "excluded_methods": [],
    "confidence_requirement": "directional | decision_grade"
  },
  "output_scope": {
    "formats": ["html", "md", "xlsx"],
    "targets": ["local_file"],
    "include_matrix": true,
    "include_recommendations": true,
    "style": {
      "language": "zh_cn | en | bilingual",
      "tone": "professional | direct | executive",
      "document_type": "proposal | review | decision_doc"
    }
  }
}
```

## Data Pack

```json
{
  "task_id": "example_task",
  "summary": {
    "total_items": 0,
    "total_feedback": 0,
    "sources_completed": 0,
    "sources_failed": 0,
    "overall_quality_score": 0.0
  },
  "entities": {
    "items": [],
    "feedback": [],
    "rankings": [],
    "categories": []
  },
  "lineage": {
    "sources": [],
    "failures": [],
    "fallbacks": []
  },
  "quality": {
    "data_gaps": [],
    "warnings": []
  }
}
```

## Analysis Results

```json
{
  "task_id": "example_task",
  "analysis_plan": {
    "purpose": "",
    "method_chain": [],
    "why_this_chain": ""
  },
  "module_results": {
    "tagging": {},
    "statistics": {},
    "gap_analysis": {},
    "feedback_insights": {},
    "trend_scan": {},
    "recommendations": {}
  },
  "data_gaps": [],
  "overall_confidence": "high | medium | low",
  "limitations": []
}
```

## 通用报告结构

```text
一、调研概要
  - 任务背景
  - 调研范围
  - 数据采集概况
  - 核心发现

二、目标对象现状
  - 数量、类型、价格、评分、标签分布

三、对比对象分析
  - 对比矩阵
  - 差异化亮点
  - 覆盖度差异

四、趋势或反馈洞察
  - 趋势信号
  - 评论/反馈主题
  - 正面卖点和负面痛点

五、机会/缺口分析
  - 缺口清单
  - 优先级排序
  - 证据链

六、建议清单
  - 建议内容
  - 推荐理由
  - 参考证据
  - 置信度

七、附录
  - 数据来源
  - 方法链
  - 数据缺口
  - 局限性
```

## 证据标注规则

- 来自网页、表格、报告、评论的事实：必须保留来源。
- 来自模型判断的结论：标注为 AI 分析或 AI 推断。
- 混合型结论：事实部分给来源，判断部分给推理说明。
- 没有来源也没有推理链的句子：不要出现在最终报告中。
