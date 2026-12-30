# Agent 接口草案 v0.1

以下是目标契约，不是可执行命令。CLI 的 `--json`、MCP 的结构化结果和 HTTP 的 JSON 返回相同字段。

| MCP | CLI（前缀 choicefolio） | HTTP | 用途 |
|---|---|---|---|
| `search` | `search <term>` | `GET /v1/search` | 找主体候选，重名不自动合并 |
| `brief` | `brief <id>` | `GET /v1/subjects/{id}/brief` | 关键事件、本人表达、反例与未知 |
| `evidence` | `evidence <id>` | `GET /v1/claims/{id}/evidence` | 查来源、定位和修订 |
| `query` | `query --stdin` | `POST /v1/query` | 按技术、参与方式、事件日期和已知时点组合查询 |
| `preview` | `contribute --dry-run --stdin` | `POST /v1/contributions/preview` | 只读预检 |
| `contribute` | `contribute --stdin` | `POST /v1/contributions` | 按授权提交 |
| `correct` | `correct --stdin` | `POST /v1/corrections` | 指定原记录和版本，补充反例或申请更正 |

## 一条最小贡献（虚构）

```json
{
  "schema": "observation.v1",
  "subject_id": "acct_demo_7",
  "source": {"url": "https://example.org/demo/changes/17", "version": "r2", "locator": "change-17:author"},
  "occurred_at": "2026-02-01T09:00:00Z",
  "observed_at": "2026-04-01T09:00:00Z",
  "claim": {"predicate": "submitted", "object": "change_17"},
  "visibility": "team"
}
```

提交者不能指定核实等级或操作者。预检返回 `preview_id`、有效期、内容摘要及分类计数；正式提交携带相同内容、预检 ID 与 `idempotency_key`。预检只保留短期校验信息，不创建业务记录。内容修改、授权变化或过期时重新预检。相同用户在同团队重试相同键和内容返回原回执；同键异内容返回 `409 key_conflict`。不同成员提交同一材料按业务唯一键去重。

## 读取约定

按 `occurred_from`、`occurred_until` 查询事件半开区间，按 `known_at` 限定服务器当时已有的版本。查询只允许声明过的字段和操作，不接受 SQL。返回 `items, coverage, next_cursor, as_of`。游标绑定调用者、过滤条件和读取版本，翻页重新鉴权。空结果要区分无匹配、未覆盖和来源受限。

```json
{
  "items": [{"id":"episode_17","action":"提交缓存方案","claim_ids":["claim_17"],"initiative":"unknown"}],
  "coverage":{"state":"partial","gaps":["未核对方案起因"]},
  "next_cursor":null,
  "as_of":"2026-05-01T00:00:00Z"
}
```

`403 forbidden` 停止写入；`409 stale_revision` 重新读取后人工解决；`422 invalid_evidence` 返回字段及原因；`429 limited` 返回可重试时间和已完成范围，不自动换身份重试。请求超时先用原幂等键查回执或重放，不能换键盲写。
