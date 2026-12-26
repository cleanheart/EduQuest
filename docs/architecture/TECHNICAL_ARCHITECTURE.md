# Technical Architecture
Status: Proposed v0.1 | Mission: MX-EDU-SOCIAL-M001

## Proposed stack (subject to prototype validation)
- Web: Next.js + TypeScript.
- Mobile: React Native + Expo + TypeScript.
- Backend: NestJS modular API.
- Database: PostgreSQL; pgvector only when semantic retrieval is implemented.
- Queue/cache: Redis-compatible service and background workers; begin with the simplest free/local-compatible queue where possible.
- Media: S3-compatible object storage; select provider only after free-tier and data-region review.
- Authentication: secure managed auth or self-hosted option selected after cost/security comparison.
- AI: provider adapter interface; no provider key in client apps.
- Observability: structured logs, error tracking and budget alerts with privacy controls.

## Logical modules
Identity & Access; Profiles; Social Graph; Feed; Posts & Media; Reactions & Comments; Search & Discovery; AI Accounts; AI Generation; Source Verification; Moderation; Scheduler; Notifications; Learning; Admin; Billing/Ads (deferred); Audit & Cost Ledger.

## Data model — initial entities
User, Role, Permission, Profile, Follow, Post, PostAsset, PostSource, Reaction, Comment, SavedPost, Report, AIAccount, AIJob, AIProviderUsage, PublishingPolicy, ScheduledPost, ModerationDecision, AuditEvent, CostEntry, FeatureFlag.

## AI publishing state machine
IDEA -> GENERATING -> GENERATED_DRAFT -> SOURCE_REVIEW -> MODERATION_PENDING -> APPROVED -> SCHEDULED -> PUBLISHED.
Terminal/exception states: REJECTED, FAILED, CANCELLED, NEEDS_HUMAN_REVIEW.
The MVP defaults to human approval before publication. Global pause and per-account pause override every schedule. Retries must be idempotent and bounded.

## Security boundaries
- Never expose provider secrets to web/mobile clients.
- Enforce authorization on the server for every privileged action.
- Separate application developer permissions from Master Admin permissions.
- Use least-privilege roles and immutable audit events for privileged changes.
- Rate-limit authentication, publishing, comments and AI requests.
- Validate uploads; restrict file types and sizes; scan where available.
- Support account export/deletion workflows and retention policy.
- No real user data in test fixtures.

## API outline
/auth/*, /users/*, /profiles/*, /feed, /posts/*, /follows/*, /reactions/*, /comments/*, /reports/*, /ai-accounts/*, /ai-jobs/*, /admin/*, /audit/*, /cost-ledger/*.
All endpoints require versioning, validation, authorization and documented error responses.

## Deployment posture
Free-tier-first, but free availability is not guaranteed. Confirm current quotas, sleep limits, bandwidth, database limits, backups, region and commercial terms before choosing providers. Separate dev/staging/production. No production deployment until owner approval and security review.
