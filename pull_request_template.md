<!--
HOW TO USE THIS TEMPLATE
1. GitHub fills this in automatically when you open a PR into Staging (or main).
2. Fill each section. Tick boxes with [x]. Delete sections that don't apply
   (e.g. "Access & payments safety" for a CSS-only change).
3. Comments like this one are hidden in the final PR; you don't need to remove them.
4. Never paste secrets, keys, tokens or .env values anywhere in the PR.
5. PR title format: type(scope): short summary
   e.g. feat(dashboard): exam countdown and progress panel
        fix(cart): owner check on remove_from_cart
-->

## Summary
<!--
What changed and why, in 2-4 lines. Mention the unit/branch (e.g. r17)
and link any issue or audit page.
-->

## Type of change
<!-- Tick one or more. -->
- [ ] Feature
- [ ] Bug fix
- [ ] Security fix
- [ ] Refactor / cleanup
- [ ] UI / styling only
- [ ] Docs / config

## Areas touched
<!-- Tick every area this PR changes, so the reviewer knows what to test. -->
- [ ] Student portal (templates / CSS)
- [ ] Public website
- [ ] Admin
- [ ] APIs used by the Flutter app
- [ ] Payments / cart / checkout
- [ ] Access & entitlements (CourseBatchPurchase)
- [ ] Test portal / exams / PYQ
- [ ] Auth / tokens / OTP

## Database & deploy
<!--
This section is the deploy checklist. Whoever deploys reads ONLY this,
so list every manual step. If a migration exists, name the file.
-->
- [ ] No migrations
- [ ] Has migrations (list them):
  - [ ] Additive and reversible
  - [ ] Safe on production data size
- [ ] New or changed env vars (names only, never values):
- [ ] Needs `collectstatic` (CSS/JS changed, cache-bust version bumped)
- [ ] Needs admin/data setup after deploy (describe):
- [ ] Celery restart needed

## Access & payments safety
<!--
Fill this in only if payments, cart, checkout or batch access are touched.
Otherwise delete this section.
-->
- [ ] Access is granted only from paid `CourseBatchPurchase` records
- [ ] Availability and eligibility are checked on the backend, not just hidden in the UI
- [ ] Failed / pending / duplicate payments grant nothing
- [ ] Existing purchases and student access are unaffected

## Mobile app impact
<!--
Does the Flutter app call anything this PR changes?
If an endpoint was removed or now needs login, the old app version may break:
pick "Breaking" and explain what the app needs.
-->
- [ ] No API changes
- [ ] API changed in a backward-compatible way
- [ ] Breaking change: the app must be updated first (explain):

## Testing
<!--
Paste the test command and the result line (e.g. "Ran 52 tests ... OK").
Run tests on a local/test DB, never against production.
-->
- [ ] Added/updated tests:
- [ ] `python manage.py test <apps>` passes (results):
- [ ] `python manage.py check` passes
- [ ] Tested manually on local/dev with a student account
- [ ] Checked desktop and mobile widths

## Screenshots
<!--
Required for any UI change. Drag images in here.
Use a simple before/after table:
| Before | After |
|---|---|
| img | img |
-->

## Security checklist
<!-- Tick all three before requesting review. -->
- [ ] No secrets, keys or tokens in code, logs or this PR
- [ ] New views have the right login/permission checks
- [ ] No open redirects or unsafe GET actions that change data

## Rollback plan
<!--
How to undo this quickly if it misbehaves after deploy, e.g.:
- revert the merge commit
- python manage.py migrate course 0010
- set FEATURE_FLAG=False in env
-->

## Notes for reviewer
<!-- Anything risky, unfinished, or worth a closer look. Known limitations go here. -->
