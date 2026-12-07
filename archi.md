# Architecture

Related: IDFMCP-130, IDFMCP-190 · [Documentation index](README.md)

This page explains how the OSB Service Board broker is built: which AWS resources this stack owns, which ones it reuses from other stacks, and how a booking moves from `PUT` to `succeeded` or `failed`.

---

## 1. At a glance

| Question | Answer |
|---|---|
| Who calls the broker? | Service Board, with SigV4-signed OSB API v2 requests |
| What does a booking do? | Stores the request as `in_progress` and asks the target owner for approval |
| Where does the approval happen? | In the existing portal approval workflow (not in this repo) |
| How does Service Board learn the result? | It polls `last_operation` until `succeeded` or `failed` |
| What does this stack own? | API Gateway, 3 Lambdas, 3 DynamoDB tables, 2 event buses, 2 rules, a DLQ, an SNS topic, alarms, the targets seed |
| What does it reuse? | Foundation VPC, KMS data key, API Gateway logging role and approval bus; the portal workflow |

---

## 2. Ownership

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}}}%%
flowchart LR
    SB["Service Board"]

    subgraph Broker["This stack (idfmcp-service-board)"]
        API["API Gateway + API Lambda"]
        T[("Targets table")]
        I[("Instances table")]
        BUS["Instances bus + rule"]
        RA["Request approval λ"]
        AD["Apply decision λ"]
        OPS["DLQ, alarms, SNS"]
    end

    subgraph Foundation["Foundation stack"]
        AB["Approval bus"]
        INF["VPC, KMS key, logging role"]
    end

    subgraph Portal["Portal stack"]
        WF["Approval workflow"]
    end

    SB --> API
    API --> T
    API --> I
    I --> BUS --> RA --> AB --> WF
    WF --> AB --> AD --> I
```

The broker never calls the portal directly. Both sides only talk through the foundation approval bus, so either side can be deployed independently.

---

## 3. Provisioning (synchronous part)

```mermaid
sequenceDiagram
    autonumber
    participant SB as Service Board
    participant GW as API Gateway (IAM auth)
    participant H as API Lambda
    participant T as Targets table
    participant I as Instances table

    SB->>GW: PUT /v2/service_instances/{id}?accepts_incomplete=true (SigV4)
    GW->>H: invoke (only allowed principals)
    H->>T: GetItem plan_id
    H->>H: validate plan, alert_email, tools, originating identity
    H->>I: TransactWriteItems: guard row + instance row (in_progress)
    H-->>SB: 202 {"operation": "<uuid>"}
```

- The PUT does no approval work, so it returns in well under 1 s (AC4).
- The **guard row** (`project_id = "#INSTANCE"`) is written in the same transaction with `attribute_not_exists`. It stores the target project and a request fingerprint:
  - same request again → same `operation` (202)
  - different request with the same `instance_id` → 409
  - two parallel PUTs → only one wins, the other gets the existing operation
- The instance row stores the plan and target data, the requested tools, the subscriber email, the KUMS `UserId`, the SigV4 caller ARN and account, and the timestamps (audit trail).

---

## 4. Approval (asynchronous part)

```mermaid
sequenceDiagram
    autonumber
    participant I as Instances table
    participant S as Stream processor + instances bus
    participant R as Request approval λ
    participant B as Foundation approval bus
    participant P as Portal workflow
    participant D as Apply decision λ
    participant SB as Service Board

    I-->>S: NEW_IMAGE (guard rows filtered out)
    S-->>R: Instance Created
    alt approval_required = false
        R->>I: in_progress → active / succeeded (auto-approved)
    else approval required
        R->>I: set approval_requested_at (only once)
        R->>B: Approval Requested
        B-->>P: start workflow, ask the owner
        P->>B: Approval Decided
        B-->>D: Decision rule
        D->>I: in_progress → active/succeeded or failed/failed
    end
    SB->>I: GET last_operation (via API Lambda)
    Note over SB: in progress → succeeded | failed
```

| Step | Detail |
|---|---|
| Stream | `NEW_IMAGE`, batch size 10, 3 retries; rows with `project_id = "#INSTANCE"` are filtered out |
| Instance Created rule | Source `idfmcp.instances`, detail type `Instance Created` |
| Request approval | Publishes source `idfmcp.service-board`, detail type `Approval Requested` with `instance_id`, `project_id`, `plan_id`, `target_id`, `target_owner_email`, `subscriber_email`, `requested_tools` |
| Duplicate protection | `approval_requested_at` is set conditionally, so a replayed event does not ask the owner twice. If publishing fails, the marker is removed and the Lambda fails, so EventBridge retries |
| Decision rule | On the approval bus, source `idfmcp.portal.approvals`, detail type `Approval Decided` |
| Apply decision | Uses the `approved` flag to choose success or failure; stores `approval_id`, `decision_outcome`, `approved_tools`, `decided_at`. Only updates instances still `in_progress`, so replays are ignored |

---

## 5. Failure handling and monitoring

```mermaid
flowchart LR
    ICR["Instance Created rule"] -->|"3 retries"| RA["Request approval λ"]
    DR["Decision rule"] -->|"3 retries"| AD["Apply decision λ"]
    ICR -. "delivery failed" .-> Q[("Approval DLQ<br/>KMS, 14 days")]
    DR -. "delivery failed" .-> Q
    CW["CloudWatch alarms"] --> SNS["SNS alarm topic<br/>KMS, email"]
```

| Alarm | Watches |
|---|---|
| API errors, throttles, p99 duration | API Lambda (OSIL thresholds) |
| Approval Lambda errors | `request_approval`, `apply_decision` |
| DLQ depth | Any message in the approval DLQ |

The DLQ only receives events that EventBridge could not deliver to the Lambda after 3 retries. An error inside the Lambda is visible in its logs and in the error alarm.

---

## 6. Data model

| Table | Primary key | Global secondary indexes | Stream |
|---|---|---|---|
| Targets | `plan_id` | `ByService`: `service_id` | none |
| Instances | `instance_id` + `project_id` | `ByProject`: `project_id` + `created_at`; `ByGatewayTarget`: `plan_id` + `created_at` | `NEW_IMAGE` |
| Bindings | `instance_id` + `binding_id` | `ByAgentClient`: `client_id` | `NEW_IMAGE` |

- **Targets** is the catalog. It is seeded during `cdk deploy` from `config/targets.<env>.json` by a custom resource (`putItem`). Placeholder values fail at synth; removing a plan from the file does not delete its row.
- **Instances** holds one guard row and one instance row per booking.
- **Bindings** and its stream and bus exist for the binding story; nothing writes to them yet.

---

## 7. Security

| Control | How |
|---|---|
| Authentication | API Gateway IAM auth (SigV4); unsigned requests get 401 |
| Authorisation | Resource policy allows only the Service Board account and the dev test principals |
| Identity | `X-Broker-API-Originating-Identity` KUMS `UserId` stored with the caller ARN for audit |
| Encryption | Tables, DLQ, SNS topic and log groups use the foundation data key |
| Network | Lambdas run in the foundation VPC |
| Least privilege | Each Lambda gets only the table actions it needs |

---

## 8. Runtime settings

| Setting | Value |
|---|---|
| Naming | `idfmcp-<resource>-<env>`; no suffix in prod (shared `resource_name`) |
| API Lambda | Python 3.14, 512 MB, 10 s timeout |
| Approval Lambdas | Python 3.14, 256 MB, 30 s timeout |
| Logs | Data key, 1-year retention, `RETAIN` on stack delete |
| API stage | Tracing on, data tracing off, foundation API Gateway logging role |
| Prod | Stack termination protection on |

Source: [stack](../infrastructure/service_board_stack.py), [configuration](../infrastructure/config.py), [API handler](../lambda/handler.py), [request approval](../lambda/request_approval.py), [apply decision](../lambda/apply_decision.py), [stack tests](../tests/unit/test_stack.py).
