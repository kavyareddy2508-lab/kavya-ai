# Platform email sender (Amazon SES) – deployment and operations

| | |
|---|---|
| **Jira** | IDFMCP-191 (originally IDFMCP-137) – Set up SES for platform emails (verified domain and production access) |
| **Parent feature** | DARC-54 – End-User Onboarding and Self-Service Access |
| **Repository** | `idfmcp-platform` (PR #2) |
| **Construct** | `SesIdentityConstruct` from `idfmcp-commons` **0.3.2** – design in `idfmcp-commons/docs/ses-platform-email.md` |
| **Region** | `eu-central-1` |
| **Status** | Deployed; domain verified; production access granted (prod account) |

---

## 1. Summary

This repository enables the platform email sender in the Layer 1 foundation of each
environment. The construct and its design live in `idfmcp-commons`; this repository owns
the **per-environment configuration**, the **deployment**, and the **manual operational
steps** that cannot be expressed in CloudFormation: publishing DNS records and requesting
SES production access.

## 2. Deployment topology

```mermaid
flowchart TB
    subgraph DEV["Account 544341920388 – dev"]
        F1["idfmcp-foundation-dev<br/>no-reply@notifications.idfmcp-dev.vwapps.run"]
    end
    subgraph SP["Account 763054202357 – staging + prod"]
        F2["idfmcp-foundation-staging<br/>&lt;staging sender&gt;"]
        F3["idfmcp-foundation<br/>no-reply@notifications.idfmcp.vwapps.run"]
    end
    Z1[("Public zone<br/>notifications.idfmcp-dev.vwapps.run")]
    Z3[("Public zone<br/>notifications.idfmcp.vwapps.run")]
    F1 -. DKIM / MAIL FROM / DMARC .-> Z1
    F3 -. DKIM / MAIL FROM / DMARC .-> Z3
```

| Environment | Account | Foundation stack | Sender | Sending domain |
|---|---|---|---|---|
| dev | 544341920388 | `idfmcp-foundation-dev` | `no-reply@notifications.idfmcp-dev.vwapps.run` | `notifications.idfmcp-dev.vwapps.run` |
| staging | 763054202357 | `idfmcp-foundation-staging` | `<from staging.json>` | `<from staging.json>` |
| prod | 763054202357 | `idfmcp-foundation` | `no-reply@notifications.idfmcp.vwapps.run` | `notifications.idfmcp.vwapps.run` |

- Staging and prod share one account: SES production access and the account suppression list are
  shared; identities and configuration sets are separate (environment-suffixed names).
- Confirm stack names with `cdk ls -c environment=<env>`.

## 3. Configuration

Per environment in `config/environments/<environment>.json`:

```json
"notification_sender": "no-reply@<sending-domain>",
"notification_domain": "<sending-domain>"
```

Rules enforced by `platform_app/settings.py` (`EnvironmentSettings`):

| Rule | Result |
|---|---|
| Sender unset | No SES resources in that foundation |
| Domain set without sender | Rejected at load time |
| Sender not inside the domain | Rejected at load time |

MAIL FROM (`mail.<domain>`) and DMARC (`p=none`) come from the commons defaults and are not
configured here.

## 4. Code changes (PR #2)

| File | Change |
|---|---|
| `config/environments/dev.json`, `staging.json`, `prod.json` | `notification_sender`, `notification_domain` per environment; `notification_sender_todo` removed |
| `platform_app/settings.py` | Fields loaded and validated; docstrings describe the public domain identity |
| `app.py` | Passes both settings into `FoundationProps` |
| `pyproject.toml`, `poetry.lock` | `idfmcp-commons` (CDK and Lambda) pinned to `0.3.2` |
| `tests/test_app.py` | One parametrized test: each foundation has its domain identity, MAIL FROM, configuration set and both SSM parameters; invalid placeholder-override test removed |
| `tests/test_settings.py` | Every environment sends from its own domain |
| `tests/test_broker_app.py` | Counts only broker Lambdas/versions (`EXPECTED_HANDLERS`), because commons 0.3.2 adds `ServiceLogSettings` helper Lambdas |
| `README.md` | SES section for all environments |

## 5. Deployment runbook

### 5.1 First deployment of an environment

1. **Pre-checks**
   - The sending domain has a **public** hosted zone that resolves from the internet:
     ```bash
     curl -s "https://dns.google/resolve?name=<sending-domain>&type=NS"
     ```
     Expect `"Status":0` and `awsdns` name servers. A private zone of the same name may exist
     (split-horizon); it must **not** be used for SES records.
   - No console-created SES identity exists for the domain (otherwise CloudFormation fails with
     *already exists*). Delete it if present.
2. **Deploy the foundation**
   - dev: automatic on push to `main`
   - staging / prod: `CDK pipeline` workflow (`workflow_dispatch`, choose the environment)
   - locally: `cdk diff -c environment=<env>` then `cdk deploy -c environment=<env>`
3. **Publish DNS** – CloudFormation → foundation stack → *Outputs*; create in the **public** zone:

   | Output | Type | Name (relative to zone) | Value |
   |---|---|---|---|
   | `DkimRecord1-3` | CNAME | `<token>._domainkey` | `<token>.dkim.amazonses.com` |
   | `MailFromMxRecord` | MX | `mail` | `10 feedback-smtp.eu-central-1.amazonses.com` |
   | `MailFromSpfRecord` | TXT | `mail` | `"v=spf1 include:amazonses.com ~all"` |
   | `DmarcRecord` | TXT | `_dmarc` | `"v=DMARC1; p=none"` |

   CloudFormation ignores records it did not create, so later deployments do not remove them.
4. **Verify** – SES → Identities: domain **Verified**, DKIM **Successful**, MAIL FROM **Successful**
   (usually minutes, at most 72 h).
5. **Production access** – see section 6 (once per account).
6. **Smoke test** – section 7.

### 5.2 Subsequent deployments

No manual step, unless the identity is **replaced** (changed construct ID or domain). A replaced
identity gets new DKIM tokens: republish the CNAMEs from the new outputs and delete the old ones.

### 5.3 Changing the sender or domain

| Change | Impact |
|---|---|
| Different local part (e.g. `notifications@` → `no-reply@`) in the same domain | Config change only; SSM updated on deploy; consumers pick it up on next read |
| Different domain | New identity → new DNS records → re-verification; plan a window |

## 6. SES production access

Requested once per account in `eu-central-1` (SES → Account dashboard → *Request production
access*):

| Field | Value |
|---|---|
| Mail type | Transactional |
| Use case | Approval notifications and PAT rotation reminders to authenticated VW employees; low volume (< 500/day); no marketing; recipients from the corporate identity provider; bounces/complaints suppressed via configuration set and account suppression list; rates monitored in CloudWatch |

| Account | Status | Quota |
|---|---|---|
| 763054202357 (staging + prod) | **Granted** | 50,000 emails / 24 h, 14 emails / s |
| 544341920388 (dev) | `<sandbox / granted – fill in>` | `<quota>` |

In the sandbox, recipients must be verified identities and the quota is 200 emails / 24 h.

## 7. Verification and evidence

| Check | Method | Result |
|---|---|---|
| Synthesis and unit tests | `poetry run pytest` | Passed |
| Identity verified | SES console → Identities | Verified, DKIM + MAIL FROM successful (dev, prod) |
| Simulator scenarios | Send test email: success / bounce / complaint | Accepted; events visible in SES statistics |
| Delivery to a verified mailbox | Custom recipient (dev) | Delivered |
| Delivery to an **unverified** VW recipient | Prod account after production access | Delivered ("Production Sandbox Exit – Test Email") |
| Service-style send through the shared configuration | `ssm-ses.sh` (below) | Delivered ("AC4 test – Approval Service") |
| Authentication | Outlook → File → Properties → Internet headers | `dkim=pass`, `spf=pass`, `dmarc=pass` |

Service-style send (reads the SSM contract exactly as a consumer would):

```bash
#!/usr/bin/env bash
set -euo pipefail
REGION="eu-central-1"
ENV="dev"
RECIPIENT="<recipient>"

SENDER=$(aws ssm get-parameter --region "$REGION" \
  --name "/idfmcp/${ENV}/notifications/sender" --query Parameter.Value --output text)
IDENTITY_ARN=$(aws ssm get-parameter --region "$REGION" \
  --name "/idfmcp/${ENV}/notifications/identity-arn" --query Parameter.Value --output text)

aws sesv2 send-email --region "$REGION" \
  --from-email-address "$SENDER" \
  --from-email-address-identity-arn "$IDENTITY_ARN" \
  --destination "ToAddresses=${RECIPIENT}" \
  --content "{\"Simple\":{\"Subject\":{\"Data\":\"AC4 test - Approval Service\"},\"Body\":{\"Text\":{\"Data\":\"This email verifies that the Approval Service can send email using the shared SES configuration in the ${ENV} environment.\"}}}}"
```

## 8. Operations runbook

| Situation | Action |
|---|---|
| Identity shows *Pending* / *Failed* | Check the CNAMEs in the **public** zone with a public resolver; compare tokens with the current stack outputs |
| MAIL FROM *Failed* | Check the MX and TXT on `mail.<domain>`; sending continues with the default MAIL FROM meanwhile |
| Mail accepted but not received | SES statistics: *Delivery* → recipient-side filtering (check Junk / Microsoft 365 quarantine, request allow-listing); *Bounce* → inspect bounce reason; *Reject* → content or suppression |
| Recipient on suppression list | SES → Suppression list; remove only after the underlying cause is fixed |
| Bounce or complaint rate rising | Identify the sending service and recipients; SES reviews accounts above ~5 % bounce / ~0.1 % complaint |
| Account placed under review / sending paused | Respond in the AWS support case; pause the offending sender |
| Recipient question "who receives these emails?" | No fixed recipient: each notification goes to the person responsible for the request (capability owner for approvals, token owner for PAT reminders), resolved by the consuming service |

## 9. Security

- Sending is controlled by IAM only; no SMTP credentials exist.
- Consumers should restrict `ses:SendEmail` to the identity ARN with an `ses:FromAddress` condition.
- TLS is mandatory for delivery (configuration set policy `REQUIRE`).
- Published DNS records contain only public keys and policy text; they expose no internal service.
- Recipient addresses are personal data: services must not log message bodies or signed links.

## 10. Acceptance criteria traceability

| AC | Evidence | Status |
|---|---|---|
| SES construct in idfmcp-commons | `SesIdentityConstruct`, commons 0.3.2, PR #55 | Done |
| A verified sending domain or identity exists for dev and prod | Domain identities verified with DKIM and MAIL FROM | Done |
| SES is out of the sandbox and can send to real VW recipients | Production access granted (763054202357); delivery to an unverified VW recipient | Done |
| The approval service (IDFMCP-145) and the portal (IDFMCP-142) can send an email through the shared configuration | Shared configuration published via SSM / `Platform`; service-style send delivered | Capability proven; integration in IDFMCP-145 |

## 11. Risks and follow-ups

| Item | Type | Owner / ticket |
|---|---|---|
| Wire the approval email into the approval service | Follow-up | IDFMCP-145 |
| PAT rotation reminders (portal) | Follow-up | New ticket (IDFMCP-142 closed) |
| Dev production access status | Open | Platform team |
| Alarms on bounce / complaint rate and an event destination | Improvement | Commons backlog |
| DMARC `p=none` → `quarantine` after monitoring | Improvement | Platform team |
| Manual DNS step can be forgotten for a new environment | Risk | Runbook section 5.1; consider automating when the zone is in-account |
| Shared account for staging and prod shares reputation and suppression list | Risk | Accepted; separate accounts would isolate reputation |

## 12. Local development

The project resolves packages from two CodeArtifact domains; authenticate both before
`poetry lock` / `poetry install`:

```bash
# idfmcp-commons
export POETRY_HTTP_BASIC_IDFMCP_ARTIFACT_USERNAME=aws
export POETRY_HTTP_BASIC_IDFMCP_ARTIFACT_PASSWORD="$(aws codeartifact get-authorization-token \
  --domain idfmcp-python-domain --domain-owner 340752798947 --region eu-central-1 \
  --query authorizationToken --output text)"

# vws-cdk
export POETRY_HTTP_BASIC_VWG_COMMUNITY_USERNAME=aws
export POETRY_HTTP_BASIC_VWG_COMMUNITY_PASSWORD="$(aws codeartifact get-authorization-token \
  --domain vwg-community --domain-owner 565220512126 --region eu-west-1 \
  --query authorizationToken --output text)"

poetry lock
poetry install
poetry run ruff check .
poetry run mypy platform_app
poetry run pytest -q
cdk synth -c environment=dev
```
