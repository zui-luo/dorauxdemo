# 业务规则资产的字段与交互依据

核查日期：2026-12-08。范围是自然语言业务规则的详情、编辑及原文预览；Databricks 结论来自官方公开资料，未登录企业环境实测。

## 产品文档核对

[《【Dora】资产语义层》4.3](https://fanruan-x.feishu.cn/wiki/S3Zgwth3ci9Khlk8Sx4cg28jnjf#doxcnF3XrZONNYbiCSn3t2l1bWc)列出：

- 规则内容：标题、摘要、正文及来源依据。
- 适用范围：业务域、对象、人群、场景及关联资产。
- 版本与有效期：版本、生效时间和失效时间。
- **有可执行实现时补充**：规则类型、表达式、输入参数、依赖字段、输出结果、执行顺序与失败处理。

这些字段有文档依据，但最后一组有明确适用条件。文档尚需明确字段的必填性、默认展开范围，以及哪些内容由来源系统生成或需要人工维护。不能据此要求业务人员创建文字规则时配置完整执行引擎。

## Databricks 官方资料支持

| 观察问题 | 官方材料说明 | 对 Dora 的设计启发 |
|---|---|---|
| Q1：业务文字如何维护？ | [Provide instructions](https://docs.databricks.com/aws/en/genie-agents/tune-quality#-provide-instructions)说明在 Text Tab 写纯文本，可作为一个完整说明或按主题组织；通用文字说明应用于全局，特定问题的逻辑宜放入例题、函数或相关元数据 | 规则正文可以是易读的业务说明，应明确适用范围；不要求文字规则必有 SQL |
| Q2：可执行概念如何维护？ | [Define SQL expressions](https://docs.databricks.com/aws/en/genie-agents/tune-quality#define-sql-expressions)区分 Filters、Measures、Fields，配置名称、SQL、同义词及使用说明 | 执行实现应按具体能力提供结构化配置，与自然语言口径建立关联 |
| Q3：确认业务文字是否等于执行可信？ | [Trusted assets](https://docs.databricks.com/aws/en/genie-agents/tune-quality#trusted-assets)说明参数化示例查询与 SQL 函数的可信回答机制 | 人工认证业务规则，不应暗示计算实现已通过验证 |

以上材料不能证明 Databricks 存在与 Dora 完全对应的独立“业务规则资产”模块，也不能证明每项规则具有上述全部字段。

### 资料截图

Q1：打开官方文档的 Provide instructions 小节，记录 Text 说明与业务财年示例；这是官方资料截图。

![Databricks 纯文字业务说明](references/databricks-instructions.png)

Q2：通过文档页内目录进入 Define SQL expressions；截图中的官方产品示例按 Queries、Filters、Measures、Fields 和 Joins 分类，支持将结构化表达式独立呈现的判断。

![Databricks 表达式分类界面官方示例](references/databricks-expressions.png)

## 原型采用的方案

- 业务规则以标题、摘要、正文为主体，来源依据与适用信息辅助说明。
- 版本、日期放入可展开区；系统语义版本自动记录，规则的政策版本可选填写，二者含义不同。
- 默认规则示例是“有效订单判定口径”，不附带 SQL 执行配置；仅在确有执行实现时呈现相应来源属性。
- 正文提供独立阅读入口。知识文件正文在预览中只读；语义编辑维护摘要、关键词与适用范围。
- 关联资产使用选择器，关键词及适用人群用标签维护，日期用日期控件。

建议与产品经理明确：v0.1 是否只消费文字规则；若支持执行实现，谁负责绑定、验证、发布和失效处理。界面不通过一组自由文本属性隐含这些能力。
