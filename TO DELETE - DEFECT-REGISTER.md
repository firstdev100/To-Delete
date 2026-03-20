

**Technology Stack**: ASP.NET Core 10 / React 18 / SQL Server / Identity Framework
**Last Updated**: 2026-03-19
**Total Defects Logged**: 20

---

## HOW TO USE THIS DOCUMENT

This register is the single source of truth for all defects found in the EventXcel platform. It is not just a bug list — it is a forensic record. Every entry explains:

- What the defect is and where it lives in the codebase
- How it was introduced (oversight, cascading from another fix, design gap, etc.)
- What damage it could cause in a live SaaS environment
- How it was fixed, with the exact code or SQL change
- What rule or standard was created to prevent recurrence

This document should be read by any developer joining the project, any QA engineer testing the system, and any architect reviewing the security posture of the platform.

---

## SEVERITY GRADING SYSTEM

Every defect is graded on two axes: **Severity** (impact if exploited or triggered) and **Likelihood** (how easily it can be triggered in normal use). The combined score determines the **Risk Rating**.

### Severity Scale

| Grade | Label | Definition |
|-------|-------|------------|
| S1 | Critical | Data breach, cross-tenant data leak, authentication bypass, financial data corruption. Can cause irreversible damage. |
| S2 | High | Feature completely broken for a user or tenant, security control bypassed, financial calculation wrong. |
| S3 | Medium | Feature partially broken, incorrect data displayed, UX misleads user into wrong action. |
| S4 | Low | Minor display issue, cosmetic error, non-critical field wrong. No data integrity impact. |

### Likelihood Scale

| Grade | Label | Definition |
|-------|-------|------------|
| L1 | Certain | Triggered on every use of the affected feature. |
| L2 | Probable | Triggered in common usage scenarios. Most users will hit it. |
| L3 | Possible | Triggered in specific but realistic scenarios (e.g. edge case data, specific role). |
| L4 | Unlikely | Requires unusual conditions or deliberate probing to trigger. |

### Risk Rating Matrix

```
             L1-Certain   L2-Probable   L3-Possible   L4-Unlikely
S1-Critical  CRITICAL     CRITICAL      HIGH          HIGH
S2-High      CRITICAL     HIGH          HIGH          MEDIUM
S3-Medium    HIGH         MEDIUM        MEDIUM        LOW
S4-Low       MEDIUM       LOW           LOW           LOW
```

### Risk Rating Definitions

| Rating | Action Required |
|--------|----------------|
| CRITICAL | Fix immediately. Do not deploy. Block all related features until resolved. |
| HIGH | Fix before next release. Escalate to architect review. |
| MEDIUM | Fix in current sprint. Document workaround if needed. |
| LOW | Fix in next available sprint. No urgency. |

---

## DEFECT CATEGORY CODES

| Code | Category |
|------|----------|
| AUTH | Authentication & session management |
| SEC | Security — access control, tenant isolation, data exposure |
| BUG | Functional defect — wrong behaviour, wrong data |
| FE | Frontend — UI/UX defect |
| MODEL | Data model defect — wrong schema, missing field |
| DEPT | Department/HR module defect |
| ROLE | Role management defect |
| CLAIMS | JWT claims defect |
| DB | Database schema or data defect |

---

## DEFECT STATUS CODES

| Status | Meaning |
|--------|---------|
| OPEN | Identified, not yet fixed |
| IN PROGRESS | Fix being developed |
| FIXED | Fix implemented and verified |
| DEFERRED | Acknowledged, fix scheduled for later |
| WONT FIX | Accepted risk, no fix planned |

---

## QUICK REFERENCE INDEX

| ID | Category | Title | Severity | Risk | Status |
|----|----------|-------|----------|------|--------|
| DEF-001 | AUTH | Silent fallback to "Business Owner" role on login | S1 | CRITICAL | FIXED |
| DEF-002 | AUTH | Internal exception message leaked in 500 response | S2 | HIGH | OPEN |
| DEF-003 | AUTH | SwitchBranch permanently mutates user's BranchId in database | S2 | HIGH | OPEN |
| DEF-004 | ROLE | SwitchRole does not reissue JWT — role change has no effect | S2 | HIGH | OPEN |
| DEF-005 | BUG | Race condition in invoice and proposal number generation | S2 | HIGH | OPEN |
| DEF-006 | SEC | AssociatePaymentTemplate BranchId not tenant-verified | S1 | CRITICAL | OPEN |
| DEF-007 | SEC | ImprestController missing TenantId filter on all queries | S1 | CRITICAL | OPEN |
| DEF-008 | BUG | Contact soft-delete does not cascade to related activities | S3 | MEDIUM | OPEN |
| DEF-009 | BUG | Proposal line item total not recalculated on quantity change | S3 | MEDIUM | OPEN |
| DEF-010 | BUG | Invoice status not updated when all schedules are paid | S2 | HIGH | OPEN |
| DEF-011 | BUG | StaffReimbursement allows submission without BranchId | S2 | HIGH | OPEN |
| DEF-012 | BUG | AmountType and DueDateBasis stored as strings not LookupIds | S2 | HIGH | OPEN |
| DEF-013 | DEPT | DepartmentController returns departments across all tenants | S1 | CRITICAL | OPEN |
| DEF-014 | DEPT | DepartmentController accepts TenantId from request body | S1 | CRITICAL | OPEN |
| DEF-015 | ROLE | GetAvailableRoles missing IsDeleted filter on AppRole | S2 | HIGH | OPEN |
| DEF-016 | CLAIMS | ClaimsPrincipalExtensions uses wrong claim key for UserId | S2 | HIGH | OPEN |
| DEF-017 | FE | EstimatePrintView has hardcoded company name and address | S3 | MEDIUM | OPEN |
| DEF-018 | FE | EstimatePrintView GST hardcoded at 18% | S2 | HIGH | OPEN |
| DEF-019 | MODEL | PaymentSchedule model missing audit fields | S2 | HIGH | FIXED |
| DEF-020 | DB | Sales.Proposal used NVARCHAR for Status and PricingType | S2 | HIGH | FIXED |

---

