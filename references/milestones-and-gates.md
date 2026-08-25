# 里程碑与门禁

对应主流程第 8~9 步，适用于里程碑或迭代版本划分。

## 里程碑划分

- 重新整理需求信息、需求分解、产品方案、技术方案。
- 结合产品设计阶段确认的关键路径，帮助用户分析，提供 1~5 个拆分方案推荐给用户选择（可按功能、阶段、风险隔离等维度拆分）。
- 从候选方案中确定最终 1~3 个里程碑或迭代版本。
- 每个阶段的工作量应控制在 10~20 个工作日内，超出时建议继续拆分或调整范围；该范围只用于拆分粒度判断，不写入输出文档的具体工时或日期。
- 每个阶段必须符合 SMART 原则，多轮确认「实现目标」和「需求范围」，直到与用户达成共识。

## 推荐组合

以下组合仅作为阶段拆分的通用参考，不替代用户确认。实际选择时要结合项目背景、MVP、关键路径、影响范围、风险和依赖进行调整。

### 组合 A：大范围从零开发、重构或重做

适合影响范围较大、需要先建立基础能力的场景：

- **M1：主流程（关键路径）开发与主框架搭建**
- **M2：丰富功能实现**
- **M3：优化**

选择该组合时，应确认 M1 能独立跑通 MVP 关键路径，M2 不改变已确认的主流程，M3 的优化目标和验收指标明确。

### 组合 B：需求变更

适合在已有系统或产品上进行较大需求变更的场景：

- **M1：主流程（关键路径）开发与主框架调整**
- **M2：丰富功能实现并进行优化**

选择该组合时，应先完成影响范围与风险确认，明确哪些既有能力需要保持兼容，哪些内容属于新增范围。

### 组合 C：影响范围较少的需求

适合边界清晰、依赖较少、关键路径不需要重新设计的场景：

- **M1：完整实现所有需求**

选择该组合时，仍需确认所有需求点、产品方案、门禁和验收标准，不能因为只有一个里程碑而跳过完整度确认。

### 组合选择规则

- 每个组合最终只能保留 1~3 个阶段。
- 每个阶段工作量控制在 10~20 个工作日内，仅作为拆分粒度参考，不写入方案文档的具体工时或日期。
- 每个阶段都必须符合 SMART，并有独立 `tests.md` 门禁。
- 组合方案必须经过用户选择和逐项确认后，才能写入最终计划。

### SMART 原则

每个里程碑目标都要满足：

- **S 明确性（Specific）**：目标清晰具体，没有歧义。
- **M 可衡量性（Measurable）**：有明确的验收指标，可判断是否达成。
- **A 可实现性（Achievable）**：在现有资源和约束下能够完成。
- **R 相关性（Relevant）**：与整体目标和需求范围一致。
- **T 时限性（Time-bound）**：有明确的完成时间或阶段边界。

确认方式：逐条检查里程碑是否满足以上五点，多轮与用户确认，直到无异议。

## 门禁设计

每个里程碑或阶段都必须设计独立门禁，写进该阶段自己的 `tests.md`；每个需求点都要有对应的门禁。阶段之间不能共用一份未区分范围的门禁。

### 技术开发门禁（仅技术开发场景）

需设计三类测试代码：

- 单元测试代码
- 功能测试代码
- 回归测试代码

### 前端门禁（仅前端开发场景）

- 前端开发必须同时增加烟测和 Agent 产品效果评分。
- 在设计烟测门禁前，与用户确认烟测范围、关键用户路径、框架（如 Playwright）、运行环境、测试数据、触发方式和失败证据。
- 还要与用户确认 Agent 评分对象、评分标准、评分命令和最低通过分。
- 将已确认的烟测用例、Agent 评分标准、运行命令和通过标准写入对应阶段的 `tests.md`。
- 烟测通过且 Agent 评分达到 80 分或以上，前端门禁才算通过。

示例：

```python
def test_load_adapter_required():
    with pytest.raises(ConfigError):
        configured_connector().load()         # 缺 adapter → ConfigError

def test_load_single_doc_returns_path_list(mocker):
    adapter = FakeAdapter(docs=[DataSourceAdapter.DocumentRef(url="https://example.com/a")])
    mocker.patch("zleap_parser.parser.Parser.parse", return_value="/tmp/a.octx")
    result = configured_connector().load(adapter=adapter)
    assert isinstance(result, list) and len(result) == 1   # 单文档 → 单元素路径列表
    assert result[0].endswith(".octx")

def test_load_multi_docs_returns_path_list(mocker):
    adapter = FakeAdapter(docs=[DataSourceAdapter.DocumentRef(url=u)
                                for u in ["https://a", "https://b"]])
    mocker.patch("zleap_parser.parser.Parser.parse", return_value="/tmp/x.octx")
    result = configured_connector().load(adapter=adapter)
    assert isinstance(result, list) and len(result) == 2   # 多文档 → 路径列表
```

### 产品效果门禁（产品/项目管理场景必需）

通过命令行启动子 Agent 打分，评分范围 1~100，低于 80 分判为失败：

```bash
opencode run --yolo "检查xxx阶段yy项评分，评分标准为zzzz"
```

```bash
codex exec --full-auto "检查xxx阶段yy项评分，评分标准为zzzz"
```

```bash
claude -p "检查xxx阶段yy项评分，评分标准为zzzz" --allowedTools "Read,Edit,Bash" --bare
```

执行前必须替换以下占位内容：

- `xxx`：实际阶段、里程碑或迭代版本。
- `yy`：具体需求点、页面、功能或用户路径。
- `zzzz`：可核验的评分标准、权重、扣分规则和最低通过分。

评分结果必须逐项包含：分项得分、扣分原因、当前不足、问题归类（计划问题/实施问题）、对应证据和改进建议，最后给出总分和通过/失败结论；总分低于 80 分时门禁失败，不得仅凭主观结论判定通过，也不得只输出总分而不解释扣分、不足和问题归类。

问题归类规则：

- **计划问题**：需求目标不清、范围遗漏、产品/技术方案缺失或矛盾、阶段目标不符合 SMART、门禁无法覆盖需求等。应回到方案完整度确认，补充并重新确认计划。
- **实施问题**：已确认的需求和方案明确，但代码、页面、配置、部署或测试实现未达到要求。应进入实施修复，不应擅自修改已确认计划。
