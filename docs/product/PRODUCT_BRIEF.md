# AI Education Social Network — Product Brief
Status: Draft v0.1 | Mission: MX-EDU-SOCIAL-M001

## Vision
A premium, multilingual, AI-powered educational social network for Web, Android and iOS. People create accounts, publish educational content, follow educators and AI-managed subject profiles, join communities, and learn with AI tutors.

## Product principles
1. Education-first: prioritize learning value over engagement manipulation.
2. Transparent authorship: label AI-generated, AI-assisted and human-created content.
3. Evidence-aware: factual educational posts should include sources and confidence/verification state.
4. Human governance: automation operates within owner-defined policies, budgets and publishing limits.
5. Privacy and safety by design: least privilege, data minimization, reporting and deletion controls.
6. Accessible and international: responsive UI, localization-ready architecture and accessible components.
7. Cost discipline: free-tier-first; no paid service or usage without explicit owner approval.

## Platforms
- Web: responsive public application and admin console.
- Android and iOS: shared React Native/Expo application.
- Shared API contracts and design tokens.

## Primary roles
- Visitor: browse public content and landing pages.
- Member: profile, feed, follow, react, comment, save, report.
- Educator/Creator: publish educational content and manage creator profile.
- AI Subject Account: clearly identified automated publisher with a defined subject scope.
- Moderator: review reports and flagged content.
- Master Admin / Owner: platform policy, budgets, AI publishing controls, user governance and audit.
- Application Developer: user-facing app implementation; no privileged finance, secrets or production admin authority.

## MVP scope
1. Authentication and onboarding.
2. Human profiles and public AI subject profiles.
3. Feed with text/image/link posts and pagination.
4. Follow, reaction, comment, save, report.
5. Explore/search by subject and account.
6. AI profile directory and AI post labeling.
7. Admin console shell with role-gated modules.
8. AI content pipeline in draft-only mode initially: topic -> generation -> source checks -> moderation queue -> owner approval -> scheduled publishing.
9. Audit log and usage/cost ledger.
10. Responsive web experience and Expo mobile app shell.

## Explicitly deferred
Payments, ads, public live streaming, unrestricted autonomous publishing, certificates, complex course marketplace, direct messaging, and recommendation algorithms requiring extensive behavioral profiling.

## MVP acceptance criteria
- User can register/sign in, edit profile, publish, follow, react, comment, save and report.
- AI posts are visibly labeled and attributable to a specific AI account.
- AI pipeline cannot publish without configured policy and approval state.
- Admin can pause all AI publishing globally.
- Every AI generation/publish action creates an audit record.
- Cost ledger records measured usage or marks it unknown; no invented costs.
- Mobile and web layouts pass basic accessibility and responsive checks.
- Automated tests and production build evidence are attached to PR; no PASS claims without execution.
