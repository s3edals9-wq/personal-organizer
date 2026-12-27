# V9.1 QA

JavaScript syntax: passed (app and service worker).

Synthetic logic tests (not personal records):
- PASS: base balance
- PASS: food and planned deduction
- PASS: same-day archived food excluded
- PASS: future commitment reserved
- PASS: valid backup
- PASS: invalid amount rejected
- PASS: payday 28 pending
- PASS: month comparison

Not yet tested: live Safari/iPhone UI, encrypted backup round trip, actual storage across app relaunch, all translations, calendar import, full accessibility. No claim of final release readiness.

## V9.4 release candidate
- PASS: baseline
- PASS: first reset
- PASS: transfer
- PASS: same day blocked
- PASS: next day blocked
- PASS: same month blocked
- PASS: next month allowed
- PASS: next month transfer
- PASS: cancel no mutation
- PASS: missing income blocked
- PASS: negative balance blocked
Syntax checks passed. Browser/device, encryption and offline end-to-end tests remain outstanding.
