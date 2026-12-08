# Platform email sender (Amazon SES) – design and construct

| | |
|---|---|
| **Jira** | IDFMCP-191 (originally IDFMCP-137) – Set up SES for platform emails (verified domain and production access) |
| **Parent feature** | DARC-54 – End-User Onboarding and Self-Service Access |
| **Repository** | `idfmcp-commons` |
| **Artifact** | `idfmcp-commons[cdk]` **0.3.2** (PR #55) |
| **Code** | `src/idfmcp_commons/constructs/foundation/ses.py`, `stack.py`, `platform.py` |
| **Deployed by** | `idfmcp-platform` (see `docs/ses-platform-email.md` in that repository) |
| **Status** | Implemented, released, verified in dev and prod |

---

## 1. Summary

The IDF MCP platform needs a single, trusted way to send transactional email to Volkswagen
recipients, starting with the signed approval link of the OSB approval flow (IDFMCP-145) and
PAT rotation reminders for the portal. This repository provides that capability as a
reusable CDK construct, `SesIdentityConstruct`, which is wired into the account
`FoundationStack`. The foundation publishes the sender and identity ARN to Parameter Store
so that every service sends through the same authenticated identity without owning any SES
infrastructure itself.

## 2. Scope

**In scope**

- SES domain identity with DKIM, custom MAIL FROM and a DMARC record definition
- Configuration set with reputation metrics, bounce/complaint suppression and mandatory TLS
- Exposure of every DNS record as a stack output (DNS is published outside CDK)
- Foundation integration and the SSM contract consumed by services

**Out of scope**

- Writing DNS records (owned by the zone owner, see platform documentation)
- Leaving the SES sandbox (account-level request, see platform documentation)
- Composing and sending business emails (consumers, e.g. IDFMCP-145)
- Inbound email / reply handling

## 3. Architecture

```mermaid
flowchart LR
    subgraph Service account["Workload account (per environment)"]
        subgraph Foundation["FoundationStack (Layer 1)"]
            ID["SES domain identity<br/>Easy DKIM RSA-2048<br/>MAIL FROM mail.&lt;domain&gt;"]
            CS["Configuration set<br/>TLS REQUIRE · reputation metrics<br/>suppress bounces + complaints"]
            SSM[("SSM Parameter Store<br/>/&lt;prefix&gt;/&lt;env&gt;/notifications/sender<br/>/&lt;prefix&gt;/&lt;env&gt;/notifications/identity-arn")]
            OUT["Stack outputs<br/>DKIM ×3 · MAIL FROM MX/SPF · DMARC"]
            ID -- default set --> CS
            ID --> SSM
            ID --> OUT
        end
        SVC["Consuming service<br/>(e.g. approval service IDFMCP-145)"]
        CW["CloudWatch<br/>SES metrics"]
    end
    DNS["Public hosted zone<br/>(published manually)"]
    MX["Recipient mail server<br/>(VW Exchange)"]

    OUT -. copied by operator .-> DNS
    SVC -- reads sender / ARN --> SSM
    SVC -- sesv2:SendEmail --> ID
    CS --> CW
    ID -- TLS, DKIM-signed --> MX
    MX -- DKIM / SPF / DMARC lookup --> DNS
```

**Flow**

1. The foundation creates the identity and its configuration set and publishes the SSM contract.
2. An operator publishes the six DNS records from the stack outputs in the **public** zone; SES
   verifies DKIM and MAIL FROM over public DNS.
3. A service reads the sender from SSM and calls `SendEmail`; the identity's default
   configuration set is applied automatically.
4. SES signs the message (DKIM), sends it with envelope sender `mail.<domain>` over TLS; the
   recipient server validates DKIM, SPF and DMARC against public DNS.

## 4. Architecture decisions

| # | Decision | Alternatives considered | Rationale |
|---|---|---|---|
| D1 | **Domain identity** as the primary mode | Single email identity | Any address in the domain can send; DKIM signs with our own domain; SPF aligns through custom MAIL FROM, so DMARC passes at VW. An email identity signs with `amazonses.com` and fails DMARC alignment for domains with strict policies. |
| D2 | **Public DNS** for all SES records | Private (intranet) hosted zone | SES and every recipient server resolve DKIM/SPF/DMARC over public DNS. AWS: *"You can't verify a domain if the DNS records can't be resolved over public DNS."* The records expose no service – only public keys and policy text. |
| D3 | **CDK does not write DNS**; records are stack outputs | `Identity.publicHostedZone(zone)` with automatic records | Decouples the construct from zone ownership; works whether the zone is in the account, another account or managed by a DNS team. Trade-off: one manual step per environment, and recreating the identity rotates DKIM tokens. |
| D4 | **Custom MAIL FROM `mail.<domain>`** by default | amazonses.com MAIL FROM; reuse `gw` | Gives SPF alignment for DMARC. `gw` is the gateway host and already carries a record, so an MX cannot coexist there. `BehaviorOnMxFailure=USE_DEFAULT_VALUE` keeps sending if the MX is missing. |
| D5 | **One configuration set, set as the identity default** | Callers pass a set per request | Every message gets the same tracking, suppression and TLS policy even if a caller forgets it. |
| D6 | **TLS policy `REQUIRE`** | `OPTIONAL` (default) | Notifications carry signed links and user context; delivery over plaintext is not acceptable. VW mail servers support TLS, so there is no deliverability cost. |
| D7 | **DMARC `p=none`** initially | `quarantine` / `reject` | Monitoring mode while the sender is new; tightening is a follow-up once aggregate reports show clean alignment. |
| D8 | **SES** as the sending service | JSM mailbox; VW SMTP relay; Microsoft Graph | JSM can only send ticket-bound notifications and its domain cannot be verified in SES (DMARC would fail). Graph/SMTP need tenant consent, stored credentials and have low sending limits. SES is native, IAM-controlled and scales. |
| D9 | **SSM contract** for consumers | CloudFormation exports / cross-stack references | Services stay decoupled from the foundation's lifecycle and never import another stack's outputs. |

## 5. Construct API

### `SesIdentityProps`

| Property | Type | Default | Description |
|---|---|---|---|
| `sender` | `str` | required | From address, e.g. `no-reply@<domain>` |
| `configuration_set_name` | `str` | required | Name of the configuration set |
| `domain` | `str \| None` | `None` | Public domain to verify. `None` → email identity for `sender`. Empty string rejected. |
| `mail_from_subdomain` | `str \| None` | `"mail"` | MAIL FROM label (`mail.<domain>`); `None` keeps the amazonses.com default |
| `dmarc_policy` | `str` | `"v=DMARC1; p=none"` | DMARC TXT value for `_dmarc.<domain>` |

### `SesIdentityConstruct` attributes

`sender`, `configuration_set`, `identity`, `identity_arn`, `mail_from_domain`, `dkim_records`

### Resources

| Resource | Key properties |
|---|---|
| `AWS::SES::ConfigurationSet` | `ReputationOptions.ReputationMetricsEnabled=true`, `SuppressionOptions` = BOUNCE, COMPLAINT, `DeliveryOptions.TlsPolicy=REQUIRE` |
| `AWS::SES::EmailIdentity` | Domain mode: `DkimSigningAttributes.NextSigningKeyLength=RSA_2048_BIT`, `DkimAttributes.SigningEnabled=true`, `MailFromAttributes` (`mail.<domain>`, `USE_DEFAULT_VALUE`), default configuration set |

No `AWS::Route53::RecordSet` is created.

### Stack outputs (domain mode)

| Output | Record |
|---|---|
| `DkimRecord1` – `DkimRecord3` | `<token>._domainkey.<domain>` CNAME `<token>.dkim.amazonses.com` |
| `MailFromMxRecord` | `mail.<domain>` MX `10 feedback-smtp.<region>.amazonses.com` |
| `MailFromSpfRecord` | `mail.<domain>` TXT `"v=spf1 include:amazonses.com ~all"` |
| `DmarcRecord` | `_dmarc.<domain>` TXT `"v=DMARC1; p=none"` |

### Validation (fails at synth time)

| Rule | Error |
|---|---|
| `sender` is an email address | `sender is not an email address` |
| `configuration_set_name` not empty | `configuration_set_name must not be empty` |
| `domain` not an empty string | `domain must not be empty` |
| `sender` inside `domain` | `... is not in domain ...` |
| `mail_from_subdomain` is a lowercase DNS label | `mail_from_subdomain is not a DNS label` |
| `dmarc_policy` starts with `v=DMARC1` | `dmarc_policy must start with v=DMARC1` |

## 6. Foundation contract

| Item | Value |
|---|---|
| `FoundationProps` inputs | `notification_sender`, `notification_domain` (only these two are exposed) |
| Behaviour | Sender set → `SesIdentityConstruct` created with construct defaults (MAIL FROM `mail`, DMARC `p=none`). Domain without sender → synthesis fails. Neither → no SES resources. |
| SSM | `/<prefix>/<environment>/notifications/sender`, `/<prefix>/<environment>/notifications/identity-arn` |
| `Platform` accessors | `Platform.notification_sender`, `Platform.notification_identity_arn` |

## 7. Consumer guide

A service that sends email:

1. Reads the sender from `Platform.notification_sender` (CDK) or the SSM parameter (runtime).
2. Grants its execution role send permission on the identity – least privilege, pinned to the sender:

```python
from aws_cdk import aws_iam as iam

role.add_to_policy(iam.PolicyStatement(
    actions=["ses:SendEmail", "ses:SendRawEmail"],
    resources=[platform.notification_identity_arn],
    conditions={"StringEquals": {"ses:FromAddress": platform.notification_sender}},
))
```

3. Calls `sesv2:SendEmail` without a configuration set name – the identity default applies. If a
   caller names the set explicitly and IAM denies it, also allow the `configuration-set/<name>` ARN.
4. Never logs signed links or message bodies; uses the SES `MessageId` for correlation.

## 8. Security

| Concern | Control |
|---|---|
| Spoofing of the sender domain | DKIM (RSA-2048) + SPF via MAIL FROM + DMARC |
| Interception in transit | Configuration set TLS policy `REQUIRE` |
| Unauthorised sending | IAM only; recommended `ses:FromAddress` condition; no SMTP credentials are created |
| Secrets | None – the construct creates no keys or passwords; DNS records are public by design |
| Reputation abuse | Account suppression list for bounces and complaints; reputation metrics in CloudWatch |
| Information exposure via DNS | Records contain only public keys and policy; no internal hostnames |

## 9. Reliability and failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| DKIM records not published / wrong zone | Identity stays *Pending*, fails after 72 h; nothing can be sent | Publish outputs in the **public** zone; verify with a public resolver |
| MAIL FROM MX missing | Mail still sent with amazonses.com MAIL FROM; SPF not aligned | `USE_DEFAULT_VALUE`; publish `MailFromMxRecord` / `MailFromSpfRecord` |
| Account in sandbox | Only verified recipients; 200 mails/day | Production access per account and region |
| Recipient bounces / complaints | Address added to suppression list; further sends dropped | Expected; monitor rates, investigate spikes |
| High bounce/complaint rate | SES may place the account under review or pause sending | Reputation metrics + alarms (follow-up) |
| Identity recreated (e.g. logical ID change) | New DKIM tokens; old CNAMEs invalid | Keep construct IDs stable; republish records after any replacement |
| Recipient server without TLS | Message not delivered (`REQUIRE`) | Acceptable by design for VW recipients |

## 10. Observability

- SES sending statistics (sends, deliveries, bounces, complaints, rejects) per region.
- Reputation metrics on the configuration set (`Reputation.BounceRate`, `Reputation.ComplaintRate`).
- Recommended follow-up: CloudWatch alarms on bounce rate > 5 % and complaint rate > 0.1 %, and an
  event destination (SNS or EventBridge) for bounce/complaint/reject events.

## 11. Testing

File: `tests/infrastructure/test_foundation_constructs.py`

| Test | Verifies |
|---|---|
| `test_a_configured_domain_verifies_the_domain_through_the_foundation` | Foundation creates one domain identity (DKIM 2048, MAIL FROM), no Route 53 records, three DKIM outputs, both SSM parameters |
| `test_a_domain_identity_signs_with_2048_bit_dkim_and_exposes_its_records` | Identity attributes and **exact** values of the MX, SPF and DMARC outputs |
| `test_a_domain_identity_without_mail_from_outputs_only_dkim_and_dmarc` | `mail_from_subdomain=None` removes MAIL FROM; DKIM and DMARC still output |
| `test_an_email_identity_needs_no_domain` | Email mode: email identity, no outputs |
| `test_the_configuration_set_suppresses_bounces_and_complaints` | Configuration set options |
| `test_a_sender_ses_could_never_verify_is_refused` | All validation rules |

Exact string equality is used for DNS values (no substring assertions), which also satisfies CodeQL
rule `py/incomplete-url-substring-sanitization`.

Quality gates (CI and local):

```bash
poetry install --all-extras
poetry run ruff check .
poetry run autopep8 --recursive --diff --exit-code src examples scripts tests
poetry run mypy
poetry run pytest
git diff --check
```

## 12. Versioning and migration

**0.3.2** – domain identities set a custom MAIL FROM `mail.<domain>` by default and output the MX
and SPF records. After upgrading, publish `MailFromMxRecord` and `MailFromSpfRecord` in the public
zone. Until they exist, SES uses the amazonses.com MAIL FROM, so sending keeps working (without SPF
alignment).

## 13. Open items

| Item | Owner / ticket |
|---|---|
| Send the signed approval link from the approval service | IDFMCP-145 |
| PAT rotation reminders from the portal | New ticket (IDFMCP-142 is closed) |
| `Platform.grant_send_email(role)` helper to standardise the IAM grant | Commons backlog |
| Event destination + CloudWatch alarms for bounces/complaints | Commons backlog |
| Tighten DMARC to `quarantine` after monitoring | Platform team |
