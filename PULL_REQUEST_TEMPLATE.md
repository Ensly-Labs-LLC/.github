## Summary

<!-- What does this change do, and why? One or two sentences. -->

Closes #

## Type of change

- [ ] Bug fix
- [ ] Feature
- [ ] Refactor / chore (no behaviour change)
- [ ] Docs
- [ ] Contract change (`ensly-contracts`: semver bump and CHANGELOG entry required)
- [ ] Infrastructure (`ensly-infra`: attach or link the `terraform plan`)

## How was this tested?

<!-- Commands you ran, new tests added, screenshots for UI changes. -->

## Safety and Guard impact

- [ ] This change does **not** touch actuation, write paths, approvals, policy limits, or audit logging
- [ ] **or** it does, and I have described the impact below and added or updated evals and tests

<!-- If it touches actuation/approvals/audit, explain what could go wrong and how it is prevented. -->

## Checklist

- [ ] No secrets, keys, credentials, or customer data are committed
- [ ] Only uses other packages through `ensly-contracts` (no imports of another repo's internals)
- [ ] `CHANGELOG.md` updated (if user-visible)
- [ ] Docs / README updated (if behaviour or setup changed)
