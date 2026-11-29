# System algorithms
1. Load records and last ID counter.
2. Display menu and accept choice.
3. Choice 1: submit; 2: update; 3: summarise; 4: save and exit; otherwise display error.
4. Repeat until choice 4.

## Submission
Read community, location, type, quantity, severity and date. Validate; display all errors and repeat until valid. Determine priority, generate unique ID, set Pending, store and display confirmation.

## Validation
Check nonblank community, location and type; numeric positive quantity; integer severity 1–3; valid date not in future. Return validity and errors.

## Priority
Return High for 3, Medium for 2, Low for 1; otherwise invalid severity.

## Report management
Increment counter and format WR plus at least three digits. Search for candidate; repeat if found. Save counter and return unique ID. Store report with Pending status and save. Search sequentially and return matching reference or NOT_FOUND.

## Status update
Check authorisation; reject if denied. Search requested ID; reject if absent. Accept only Pending to In Progress or In Progress to Completed. Save valid change; otherwise display error.

## Summary
Initialise counters and quantity to zero. If empty, display message and return. For each record increment total, quantity, priority and status counts. Calculate completed / total × 100 and display results.
