Project:  Project Sentinel v2 - Medical Aid Claims Audit
Client:  Ubuntu Medical Aid Scheme (Pty) Ltd
Period:  January 2025
Source:  Raw_Claims (25 records)
Prepared by:  Thoriso M
Refresh:  Manual, as a [2026-12-16]
Scope:  All paid claims in January 2025
Assumptions:  (1) Amounts in ZAR, inclusive of VAT. (2) Duplicate = same MemeberId + ServiceDate + ProcedureCode + SchemePaid. (3) Valid date = parseable and in 2025. (4) Round number = SchemePaid divisible by 1000. (5) Benford test is a screen, not proof; n=25 has low power. (6) Emergency procedures allowed on weekends: CPT005, CPT011.
Limitations:  (1) Single Month - no seasonality. (2) No bank reconciliation data. (3) Provider registration dates not available. (4) No clinical notes to confirm medical necessity.
