# Dora UX Demo

交互原型集合，用于设计评审。每个原型为自包含的单 HTML 文件，双击即可在浏览器打开，无需任何构建环境。

**在线预览：** https://zui-luo.github.io/dorauxdemo/

---

## 原型列表

| 原型 | 描述 | 文件 |
|------|------|------|
| Dora · 资产语义编辑 | 查看各层级的语义、属性与血缘，体验逐项编辑和智能优化 | [在线打开](https://zui-luo.github.io/dorauxdemo/asset-semantics/prototype.html) · [交互说明](asset-semantics/interaction-spec.md) |
| FineReport · 制作小助手 | 会话与文件、FVS 组件、行内引用、文件切换、数据库查询与任务动效 | [在线打开](https://zui-luo.github.io/dorauxdemo/finereport-assistant/prototype.html) · [交互说明](finereport-assistant/interaction-spec.md) |
| BI 目录 · 数据分析小助手 | 目录助手与当前仪表板的专属助手共用侧栏，对比「A 手动进入」「B 随页恢复」「C 侧栏内进入」 | [打开原型](bi-directory-assistant/prototype.html) · [交互说明](bi-directory-assistant/interaction-spec.md) |
| Dora 企业资产 | 资产总览对话、资产问题检测、业务域目录、BI 同步与 AI 分组方案审核 | [在线打开](https://zui-luo.github.io/dorauxdemo/enterprise-assets/) · `enterprise-assets/prototype.html` |
| UX Demo 工作流说明 | 解释基于代码库、AGENTS 与 Skill 的原型协作工作流 | `workflow-explainer.html` |
| Dora 新架构设计 · 跳转方案 | 前后台通过页面覆盖切换 | `dora-new-architecture-design/dora-new-architecture-design-overlay.html` |
| Dora 自定义技能专项 | 只验证自定义技能的前台生成、Agent 内隔离、当前会话挂载与后台“我的”沉淀 | `dora-custom-skills/prototype.html` |
| Dora 新架构设计 · 新 Tab 方案 | 前后台通过模拟浏览器 Tab 切换 | `dora-new-architecture-design/dora-new-architecture-design-new-tab.html` |
| ChatBI 迁移工具 | 独立迁移小工具，5 步线性流程 | `chatbi-migration/prototype.html` |
| ChatBI → Dora 迁移工具 Demo | 三段式迁移工作台，覆盖预检扫描、目标 Agent 确认、执行报告与旧服务收尾 | `chatbi-dora-migration-tool/prototype.html` |
| 添加数据目录 | 后台配置页中通过向导添加数据目录 | `add-data-catalog/prototype.html` |
| 通用管理 · 权限管理 Tab | 复刻后台通用管理页面框架，新增一个空白权限管理 Tab | `permission-management-tab/prototype.html` |
| Dora 移动端新 UX 原型 | 移动端 Dora、专家团、资料库与会话文件链路原型 | `dora-mobile-newux/prototype.html` |

---

## 目录结构

```
uxdemo/
├── AGENTS.md                        # AI Agent 执行规则（本目录生效）
├── index.html                       # 原型导航主页
├── workflow-explainer.html          # 工作流说明页
├── CLAUDE.md                        # AI 协作工作区指南
├── README.md                        # 本文件
├── templates/
│   ├── variant-bar.html             # 切换栏模板
│   └── interaction-spec-template.md # 交互文档模板
├── dora-new-architecture-design/
│   ├── dora-new-architecture-design-overlay.html         # 跳转方案原型
│   ├── dora-new-architecture-design-new-tab.html         # 新 Tab 方案原型
│   └── dora-new-architecture-design-interaction-spec.md  # 交互逻辑文档
├── dora-custom-skills/
│   ├── prototype.html               # Dora 自定义技能专项原型
│   └── interaction-spec.md          # 交互逻辑文档
├── permission-management-tab/
│   ├── prototype.html               # 通用管理 · 权限管理 Tab
│   └── interaction-spec.md          # 交互逻辑文档
├── chatbi-migration/
│   ├── prototype.html               # 迁移工具原型
│   └── interaction-spec.md          # 交互逻辑文档
├── chatbi-dora-migration-tool/
│   ├── prototype.html               # ChatBI → Dora 迁移工具 Demo 原型
│   └── interaction-spec.md          # 交互逻辑文档
├── add-data-catalog/
│   ├── prototype.html               # 添加数据目录原型
│   └── interaction-spec.md          # 交互逻辑文档
└── dora-mobile-newux/
    ├── prototype.html               # Dora 移动端新 UX 原型
    ├── interaction-spec.md          # 交互逻辑文档
    ├── design.md                    # 设计说明
    └── assets/icons/                # 移动端图标资源
```

---

## 本地查看

企业资产原型：[标准演示](https://zui-luo.github.io/dorauxdemo/enterprise-assets/) · [新增业务域与分组场景](https://zui-luo.github.io/dorauxdemo/enterprise-assets/?demo=additions)。

原型中的 BI、AI 和权限采用本地模拟，编辑结果保存在各自浏览器中。交互说明见 `enterprise-assets/interaction-spec.md`。

企业资产类型与内部层级：[打开完整类型示例](https://zui-luo.github.io/dorauxdemo/enterprise-assets/prototype.html?demo=asset-types)。财务首组包含八类资产，模板组件、仪表板页签、模型指标/维度及 Excel 工作表/字段均在详情内逐层查看。

直接双击任意 `.html` 文件，或用浏览器打开：

```bash
open uxdemo/index.html
```

---

## 部署到 GitHub Pages

仓库地址：`git@github.com:zui-luo/dorauxdemo.git`

```bash
# 首次设置（已完成，无需重复）
git init
git remote add origin git@github.com:zui-luo/dorauxdemo.git

# 日常推送
git add .
git commit -m "描述本次变更"
git push
```

GitHub Pages 从 `main` 分支根目录部署，推送后约 1–2 分钟生效。

启用方式：仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main / (root)`。

---

## 新增原型

1. 在 `uxdemo/` 下新建文件夹，命名规则：`feature-name`（小写连字符）
2. 在文件夹内创建 `prototype.html` 和 `interaction-spec.md`
3. **同步更新 `index.html`**，在 `#protoList` 中追加对应的卡片条目
4. **同步更新 `README.md`**，补充原型列表或目录结构
5. 推送到 GitHub

AI 修改规则见 `AGENTS.md`，完整工作流说明见 `CLAUDE.md`。
