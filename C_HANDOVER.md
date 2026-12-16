# C 交付说明（Tax deadline + 架构 + 最终文档）

## 1. 文件放哪里

| 文件 | 放到 repo 的位置 | 说明 |
|---|---|---|
| `auditflow/app/services/tax.py` | `app/services/tax.py` | PLAN §8.6 的全部函数，外加 `create_deadline`、`can_complete`、`update_rule`、`list_later`、`list_completed`、`deadline_state` |
| `auditflow/app/tax/routes.py` | `app/tax/routes.py` | 6 个 endpoint（PLAN §9），名称没改 |
| `auditflow/app/templates/tax/*.html` | `app/templates/tax/` | index、new、detail、rules、edit_rule、_macros |
| `auditflow/tests/test_tax.py` | `tests/test_tax.py` | 14 个测试，覆盖 T08、T09、T10，全部通过 |
| `docs/Section4_Architecture_C.docx` | 共用文档的第 4 章 | Times New Roman 12、1.5 行距、APA 7 |
| `docs/architecture_diagram.png / .svg / .dot` | 文档、demo 投影片 | `.dot` 是源文件，改完执行 `dot -Tpng -Gdpi=200 architecture.dot -o architecture_diagram.png` |
| `screenshots/*.png` | 交给 A 放进附录 A | 用合成数据截的图，里面没有密码 |

提交：`git checkout feat/tax` → 复制文件 → `git commit -m "[tax] tax deadline register, rules editor, tests"` → 晚上 11 点前开 PR。

## 2. 要在群里请 A 确认的事（代码里都标了 `# ASSUMPTION`）

1. `db` 是从 `app.models` import 的。如果 A 把它放在别的地方，只要改 `tax.py` 和 `routes.py` 最上面那一行。
2. `routes.py` 里的 blueprint 变量叫 `bp`（`url_prefix="/tax"`），A 的 `create_app` 要 `from app.tax.routes import bp`。
3. `base.html` 用的是 `{% block content %}` 和 `{% block title %}`。
4. 测试需要 `create_app(test_config=None)` 能接收一个 dict 来覆盖 config（加两行就好）。
5. 需要的 relationship：`TaxDeadline.client / rule / responsible`（PLAN 已列），另外还用到 **`TaxDeadline.engagement`** 和 **`TaxDeadline.completed_by`**（PLAN 没列，请 A 加上）：
   ```python
   engagement   = db.relationship("Engagement")
   completed_by = db.relationship("User", foreign_keys=[completed_by_id])
   ```
6. `Client` 的 `commencement_date` 和 `fye_month` 要能在 A 的新增和编辑 lead 表单里填写，否则规则算不出日期（页面会提示"Cannot calculate"）。

## 3. 给 A 的 seed 数据（PLAN §12，复制进 seed.py）

```python
from app.models import TaxRule, TaxDeadline
rules = [
    ("COMMENCEMENT_NOTICE", "Notify commencement of operations", "commencement_date", 3, 0),
    ("CP204_NEW_COMPANY", "First CP204 estimate (new company)", "commencement_date", 3, 0),
    ("CP204_ANNUAL", "CP204 annual tax estimate", "basis_period_start", 0, -30),
    ("CP204A_REVISION_6", "CP204A revision (6th month)", "basis_period_start", 6, -1),
]
r = {}
for code, name, base, m, d in rules:
    r[code] = TaxRule(code=code, name=name, base_date_type=base, offset_months=m,
                      offset_days=d, description="Simulated rule – unverified", is_active=True)
db.session.add_all(r.values()); db.session.flush()
t = today()   # common.today()
db.session.add_all([
    TaxDeadline(client_id=c1.id, rule_id=r["CP204_ANNUAL"].id, title="CP204 annual estimate",
                due_date=t - timedelta(days=10), responsible_user_id=ahmad.id, status="pending"),
    TaxDeadline(client_id=c2.id, rule_id=r["CP204A_REVISION_6"].id, title="CP204A revision (6th month)",
                due_date=t + timedelta(days=14), responsible_user_id=wong.id, status="pending"),
    TaxDeadline(client_id=c1.id, rule_id=r["COMMENCEMENT_NOTICE"].id, title="Commencement notice",
                due_date=date(2019, 6, 1), responsible_user_id=ahmad.id, status="completed",
                completed_at=datetime.now(), completed_by_id=ahmad.id,
                evidence_note="Acknowledgement ref SIM-0001 (synthetic)"),
])
```
（`c1`、`c2`、`ahmad`、`wong` 换成 A 在 seed 里用的变量名。）

## 4. Demo 第 5 步和第 11 步（C 讲）

- **第 5 步（10 秒）**：在 Meranti 的 client 页点 "Add tax deadline"，Rule 选 `CP204_NEW_COMPANY`，点 **Calculate due date**，日期自动填为 **01 Jan 2027**（commencement 1 Oct 2026 + 3 个月），负责人选 Lee，点 Save。
  讲稿："Client data is reused, not retyped. The due date comes from a configurable rule, clearly labelled as unverified."
- **第 11 步（8 秒）**：展示 `architecture_diagram.png`。
  讲稿："Mac mini A keeps n8n and LiteLLM untouched. Mac mini B runs AuditFlow and its database, reachable only from the LAN or VPN, with encrypted backups stored off the machine."

## 5. 最终 PDF 检查清单（16–17 Dec）

- [ ] 全部正文：Times New Roman 12、1.5 行距（表格内容可以单倍行距，但不要小于 10 pt）
- [ ] 正文约 10 页（不含截图和附录）；第 4 章正文约 1.5 页，图和表另算。超出时，可以把 Table 2 移到附录
- [ ] 每张图和表都按 APA 7 格式：上方粗体编号 + 斜体标题，下方 *Note.*
- [ ] 文中每个引用 (作者, 年份) 都在 References 里有对应条目，反过来也一样；References 按字母排序，使用悬挂缩进
- [ ] 截图里没有密码、API key、真实公司名或域名
- [ ] 第 4 章和第 6 章（D）的数字一致：01:00 备份、14 份每日备份、8 份每周备份、RPO 24h、RTO 4 个工作小时
- [ ] 附录 A 截图、附录 B test table、附录 C contribution records 都已放入
- [ ] 文件名 `BTIS2033_2026C_project_<ID>_<ID>...`，确认 PLAN §19 问题 2 的答案后再定
- [ ] 18 Dec **中午前**提交，并确认截止日期（brief 写 "Wed"，但 18 Dec 是星期五）

## 6. Individual contribution record（草稿，请改成实际情况）

- 姓名 / 学号：Dinie Ong Jia Cheng / B250106A
- 角色：C – Tax-deadline register, architecture and final documentation
- 负责的模块和文件：`app/services/tax.py`、`app/tax/routes.py`、`app/templates/tax/*`、`tests/test_tax.py`
- 负责的文档章节：Section 4 Architecture and technical proposal；合并 References；最终 PDF 的格式检查和提交
- 大约花了几小时：____
- 证据：PR 链接 ____
- 遇到的问题和解决方法：Jinja 导入的 macro 读不到 context processor 提供的 helper，加上 `with context` 后解决；测试中验证了不填 evidence 时服务器会拒绝（T09），即使直接 POST 也一样。
