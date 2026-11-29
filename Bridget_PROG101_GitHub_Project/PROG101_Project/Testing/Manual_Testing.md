# Manual testing (not executed software)
| ID | Quantity kg | Severity | Status |
|---|---:|---:|---|
| WR001 | 25.5 | 3 | Pending |
| WR002 | 40 | 2 | In Progress |
| WR003 | 15 | 1 | Completed |
| WR004 | 80 | 3 | Completed |
| WR005 | 35 | 2 | Pending |
| WR006 | 50 | 3 | In Progress |

Expected: 6 reports, 245.5 kg, High 3, Medium 2, Low 1, each status 2, completion 33.33%.

| Test | Expected |
|---|---|
| Menu 1,2,3,4 | Submit, update, summary, exit respectively |
| Menu 0 or 5 | Invalid option |
| Blank or whitespace mandatory text | Reject |
| Quantity -0.01, 0, ABC | Reject |
| Quantity 0.01 | Accept |
| Severity 0,4,2.5 | Reject |
| Severity 1,2,3 | Low, Medium, High |
| Invalid or future date | Reject |
| Existing ID | Skip candidate |
| Unknown ID | NOT_FOUND |
| Unauthorised update | Access denied |
| Pending to In Progress | Accept |
| In Progress to Completed | Accept |
| Pending to Completed or reverse | Reject |
| Empty list | No waste reports available |

Trace cumulative quantities: 25.5, 65.5, 80.5, 160.5, 195.5, 245.5. Duplicate ID trace: counter 2, candidates WR003 and WR004 already exist, WR005 returned. Search WR004: four comparisons. These are manual expected results, not actual runtime evidence.
