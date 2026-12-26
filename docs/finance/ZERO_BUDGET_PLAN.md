# Zero-Budget Plan & Cost Ledger
Status: Baseline v0.1 | Currency: BDT | Approved starting budget: BDT 0

## Budget rule
No paid plan, API credit purchase, domain purchase, hosting upgrade, SMS, email, storage overage or advertising spend without explicit Owner approval.

## Initial allocation
| Category | Approved budget | Actual spend | Status |
|---|---:|---:|---|
| GitHub repository and source control | ৳0 | ৳0 recorded | Free-tier assumption; verify account limits |
| Web hosting | ৳0 | ৳0 | Free tier only, provider not selected |
| Database | ৳0 | ৳0 | Free tier/local development only |
| AI API | ৳0 | ৳0 | No paid calls; mock/provider-free development |
| Domain | ৳0 | ৳0 | Use provider subdomain initially |
| Mobile build/distribution | ৳0 | ৳0 | Local/dev builds; store fees not included |
| Email/SMS | ৳0 | ৳0 | No paid transactional messaging |
| Ads/marketing | ৳0 | ৳0 | Organic announcement only |
| **Total** | **৳0** | **৳0** | **No paid commitment** |

Actual spend is not independently verified from billing accounts. The zero actuals above mean no spend has been submitted to this ledger yet, not proof that connected services have no charges.

## Free-tier constraints and risks
Free tiers may impose sleeping, quotas, limited backups, bandwidth caps, build limits, data retention limits or commercial-use restrictions. A zero-budget MVP must use mock AI responses or local development until a no-cost provider is verified. Do not promise always-on AI generation on free infrastructure.

## Cost entry fields
Date, provider, service, environment, usage quantity, unit price, measured amount, currency, evidence URL/receipt, approved by, notes. Unknown values must be recorded as UNKNOWN, not estimated as actual spend.

## Approval gate
Any expected non-zero cost requires an itemized estimate and Owner approval before activation.
