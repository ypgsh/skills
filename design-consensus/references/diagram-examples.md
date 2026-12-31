# 画图范例

按当前需要表达的问题选参考图。图的标题写出具体场景，节点使用项目里的角色、服务和业务动作名称。

| 场景 | 参考 | 采用的画法 |
|---|---|---|
| 系统、服务和模块的归属 | [C4 系统容器图](https://c4model.com/diagrams/container)、[draw.io C4 范例](https://www.drawio.com/docs/diagram-types/c4-modelling/) | 用有名称的外框表达包含，用带动词的箭头表达交互。总体图保持同一抽象层级；需要展开一个服务时，使用局部图。 |
| 服务内部模块依赖 | [C4 组件图](https://c4model.com/diagrams/component) | 用一个命名的 Mermaid subgraph 展开目标服务，框内列出相关模块及职责。箭头从使用方指向被依赖方，标明使用目的。直接相关的外部服务放在框外。 |
| 业务概念及其关系 | 领域图 | 节点使用业务名称，连线标明关系及影响业务判断的数量约束。例如一份申请可以对应多次执行尝试，双方可据此核对重试时应新增哪个对象。 |
| 多角色交接 | [draw.io 跨职能流程图](https://www.drawio.com/docs/diagram-types/cross-functional-flowcharts/) | 角色固定在泳道内。主要成功路径沿同一方向延伸，分支出口写条件，失败或旁路节点放在分歧点附近。 |
| 多服务交互 | [draw.io 时序图](https://www.drawio.com/docs/diagram-types/uml/sequence-diagrams/) | 按主要调用方向排参与方，每列标清服务，消息沿时间向下。用条件框就地表达不同结果。 |
| 主流程伴随旁路动作 | 看清哪一步触发了什么效果 | 主线保持连续，旁路贴近触发步骤，箭头标明触发条件。用强调色和不同线型帮助读者分别追踪主线和旁路。 |

同一组图保持颜色、线型和图例的含义一致。需要强调的对象由本次评审问题决定。上表的公开链接供查看示例，画法可直接按表中说明使用。

所有 flowchart 默认使用下例围栏内的 YAML 配置。curve: step 指定直角折线，nodeSpacing 和 rankSpacing 控制节点与层级间距。自动布局仍可能交叉，先摆节点，再连线。节点只写动作或判断，复杂条件紧邻图展开。同层对齐，留出均匀间距，优先直线和短直角线；跨图长回线或交叉太多时重排，必要时按业务阶段拆图。用淡色承载背景，一种强调色突出本图关注的变化，颜色同时配合形状、标签或线型。将范例中的布局用于 Markdown 内嵌的 Mermaid 图。泳道流程图用 flowchart，每个服务用一个命名的 subgraph 包住它负责的步骤。需要展开调用和返回顺序时，另用 sequenceDiagram。布局过密时按场景拆图。可以直接使用已有预览检查标签和连线；缺少预览时，核对节点归属、连线方向及分支条件后直接交付 Markdown。

例如，“发放已批准的电子凭证”即使没有分支，也有一条需要核对的业务主线。下面按服务分组，交接点标明交付的内容。

```mermaid
---
config:
  flowchart:
    curve: step
    nodeSpacing: 40
    rankSpacing: 50
---
flowchart LR
    subgraph approval["审批服务"]
        A["审批通过"] --> B["登记发放请求"]
    end
    subgraph issuance["凭证服务"]
        C["生成凭证"] --> D["将凭证加入用户账户"]
    end
    B -->|提交已批准的发放请求| C
    classDef result fill:#d9f2e6,stroke:#28785a,color:#173d30
    class D result
```

## 单服务新增功能的整体分工

新增个人收藏夹时，若读者需要先理解谁维护收藏、谁提供上架状态，可用下图引出业务流程。单纯调整分类名长度时，直接说明校验规则即可。

```mermaid
---
config:
  flowchart:
    curve: step
    nodeSpacing: 40
    rankSpacing: 50
---
flowchart TD
    U[登录用户] -->|收藏或查询| F
    subgraph CP[控制面服务]
        F[新增 · 收藏夹模块]
        F -->|读写个人分类和收藏关系| P[(新增 · 收藏数据)]
        F -->|读取智能体信息和上下架状态| S[沿用 · 广场查询能力]
    end
    classDef added fill:#d9f2e6,stroke:#28785a,color:#173d30
    class F,P added
```

若评审关心一条收藏能归属几个分类，可改用关系图。下面表示每条收藏属于一个账号、关联一个广场条目，最多归入一个分类。两图只在各自回答不同评审问题时同时保留。

```mermaid
erDiagram
    ACCOUNT ||--o{ FAVORITE : "账号拥有收藏"
    CATEGORY |o--o{ FAVORITE : "分类收纳收藏"
    SQUARE_APP ||--o{ FAVORITE : "广场条目被收藏"
```

## 改造后流程：保留现有步骤并突出改动

假设当前订单由部门主管审批，本次新增规则：金额超过 1 万元的订单，主管审批通过后还需财务审批。下图画的是改造后的流程；黄色节点为本次代码修改，带“现有”标签的步骤沿用原逻辑。示例中的名称和金额仅用于说明画法，实际出图时使用当前项目的业务名称和已确认规则。

```mermaid
---
config:
  flowchart:
    curve: step
    nodeSpacing: 40
    rankSpacing: 50
---
flowchart TD
    A["现有：员工提交订单"] --> B["现有：部门主管审批"]
    B -->|主管拒绝| C["现有：订单审批不通过"]
    B -->|主管通过| D{"本次修改：判断订单金额"}
    D -->|金额不超过 1 万元| E["现有：订单审批通过，进入采购"]
    D -->|金额超过 1 万元| F["本次新增：财务审批"]
    F -->|财务通过| G["现有：订单审批通过，进入采购"]
    F -->|财务拒绝| H["现有：订单审批不通过"]
    classDef existing fill:#f1f5f9,stroke:#64748b,color:#1e293b
    class A,B,C,E,G,H existing
    classDef changed fill:#fff3cd,stroke:#b7791f,stroke-width:2px;
    class D,F changed;
```

两处拒绝各自就近结束，同名终点表示相同业务结果，避免从财务审批拉长线回接主管分支。若图画的是上线操作，节点应明确写“本次配置：将某项设置为某值”或“本次刷数据：将符合条件的记录改为某状态”，再接上沿用的现有处理，不把上线动作画成每次请求都执行的步骤。

## 本地 Mermaid 画法

本节包含日常设计需要的最小示例，直接按需使用。文中的公开链接用于来源追溯。选图、步骤粒度及交付格式遵循 SKILL.md，日常出图使用包内规则和示例即可。

### 架构层级与模块依赖

C4 按系统上下文、容器、组件、代码逐层展开。部署图是补充视图。容器层展示应用服务和数据存储，组件层展开一个服务内部的职责。服务内的库和状态管理模块放入所属服务边界。以下使用 flowchart 表达 C4 组件层的含义。箭头从使用方指向被依赖方，标明用途。

```mermaid
---
config:
  flowchart:
    curve: step
    nodeSpacing: 40
    rankSpacing: 50
---
flowchart LR
    caller["申请端"]
    subgraph voucherService["凭证服务"]
        entry["申请受理模块"]
        rules["发放资格模块"]
        records["凭证记录模块"]
        entry -->|核对发放资格| rules
        entry -->|保存发放结果| records
    end
    caller -->|提交凭证申请| entry
    classDef module fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    class entry,rules,records module
    style voucherService fill:#f8fafc,stroke:#64748b
```

总体图只展开本次涉及的服务和数据存储。需要讨论内部职责时，再使用上述局部图。同一组图使用一致的对象名称。

### 流程、泳道和颜色

沿用前面的单线泳道和审批分支示例。flowchart TD 适合纵向主线，flowchart LR 适合横向交接。节点用矩形写动作，菱形写判断，分支箭头写业务条件。subgraph 包住同一服务负责的步骤，嵌套 subgraph 表达包含关系。已有步骤和本次改动用文字标注，classDef 定义统一样式，再用 class 将样式应用到节点。旁路可用虚线箭头 -.->，同时注明业务含义。

跨泳道连接可能影响 Mermaid 对子图方向的排布。子图表达责任分组，最终布局由阅读器决定。过宽、交叉多时优先按业务阶段拆图，并保持交接点清晰。

### 时序与条件框

参与者按主要调用方向排列。->> 表示请求消息，-->> 表示返回消息，异步消息可用 -)。alt/else/end 表达不同结果，opt/end 表达可选动作，loop/end 表达重复行为，Note 标明影响业务判断的提交点。

```mermaid
sequenceDiagram
    participant A as 审批服务
    participant V as 凭证服务
    A->>V: 提交已批准的发放请求
    V->>V: 查询该申请的发放记录
    alt 已有发放记录
        V-->>A: 返回已有凭证
    else 首次发放
        V->>V: 生成凭证并写入用户账户
        Note right of V: 凭证和发放记录提交成功
        V-->>A: 返回新凭证
    end
```

### 领域关系、表关系与状态

领域图按需说明业务概念、关系及数量约束。classDiagram 的关系两端可写数量，关系后写业务含义。

```mermaid
classDiagram
    class Application["申请"]
    class Attempt["执行尝试"]
    Application "1" --> "0..*" Attempt : 对应
```

表关系复杂时，erDiagram 用 || 表示恰好一条，o{ 表示零至多条，|{ 表示一至多条。字段定义继续在 Markdown 表格中展开。

```mermaid
erDiagram
    APPLICATION ||--o{ ATTEMPT : "记录执行尝试"
```

状态影响允许操作时，可用 stateDiagram-v2，[*] 表示起点或终点，转换线上写触发事件与条件。

```mermaid
stateDiagram-v2
    [*] --> Pending
    state "待处理" as Pending
    state "已完成" as Completed
    state "待重试" as Retryable
    Pending --> Completed: 执行成功
    Pending --> Retryable: 执行失败且允许重试
    Retryable --> Pending: 用户发起重试
    Completed --> [*]
```

## 来源与许可

上述本地指导和示例结合本 skill 的业务评审规则重新整理，参考 Softaworks 的 [mermaid-diagrams](https://github.com/softaworks/agent-toolkit/blob/main/skills/mermaid-diagrams/SKILL.md) 和 [c4-architecture](https://github.com/softaworks/agent-toolkit/blob/main/skills/c4-architecture/SKILL.md)。分发时随本文件保留以下上游 MIT 许可声明。

```text
MIT License

Copyright (c) 2026 Leonardo Flores

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
