# Master Admin & Access Governance
Status: Draft v0.1

## Authority
Project Owner is the final decision authority. ChatGPT supports planning, review, architecture, budget tracking and evidence-based audits; it does not own external accounts or independently authorize spending. Khushi is assigned user-facing application implementation only, subject to the Owner's direct delegation.

## Access model
- OWNER: all policy and financial approvals; account recovery and final deployment approval.
- MASTER_ADMIN: operational admin capabilities explicitly granted by Owner.
- MODERATOR: content review and user reports; no billing, secrets or role escalation.
- APP_DEVELOPER: UI and non-privileged application code; no production secrets, finance, user exports or privileged admin operations.
- AI_ACCOUNT: content generation only within its subject and policy scope; no independent policy changes.

## Required controls
- Two-person review for sensitive production changes where practical.
- Global AI publishing pause.
- Per-account publishing pause, daily post cap and allowed-topic list.
- Mandatory AI label and provenance metadata.
- Human approval for MVP publication.
- Audit trail for role, policy, publishing and financial changes.
- Secret rotation and no secrets in GitHub.
- No direct pushes to protected main; feature branches and PR review.
- No merge, release, deploy, or paid-service activation without explicit Owner approval.

## Admin console areas
Overview; users; AI accounts; publishing queue; moderation; policies; cost ledger; revenue (future); audit log; system health; settings.

## Khushi handoff boundary
Khushi may implement public user-facing screens, design system, responsive navigation, profile/feed/community/learning interfaces and API integration against approved contracts. Do not implement or access real production secrets, payment credentials, owner-only financial controls, role escalation or production publishing switches.
