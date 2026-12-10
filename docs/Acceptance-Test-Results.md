# Acceptance Test Record

Command: `./test.sh`  
Java compiler target: `--release 17`  
Scenario year: 2027, using injected `Clock.fixed` values.

## Appendix A (24 required)

| ID | Expected result | Observed result |
|---|---|---|
| P1 | 174.00 | PASS |
| P2 | 231.42 | PASS |
| P3 | 1702.56 | PASS |
| P4 | 266.22 | PASS |
| P5 | Existing P2 remains 231.42 after policy switch | PASS |
| Y1 | PayFast succeeds; CONFIRMED | PASS |
| Y2 | GlobalPay declines 3784.50; remains PENDING | PASS |
| Y3 | PayFast retry succeeds; CONFIRMED | PASS |
| R1 | 174.00 refund | PASS |
| R2 | 87.00 refund | PASS |
| R3 | 0.00 refund | PASS |
| R4 | GOLD refund 1702.56 | PASS |
| R5 | PENDING cancelled without refund | PASS |
| L1 | Overlapping room booking rejected | PASS |
| L2 | Same-day previous checkout/new check-in accepted | PASS |
| L3 | Maintenance room rejected | PASS |
| L4 | PENDING check-in rejected | PASS |
| L5 | Full flow, DIRTY room, task, notifications, audit | PASS |
| L6 | Room AVAILABLE and task COMPLETED | PASS |
| L7 | Email sent, no SMS without phone | PASS |
| L8 | Invalid email rejected | PASS |
| U1 | Undo checkout restores CHECKED_IN/OCCUPIED; task removed | PASS |
| U2 | Redo restores CHECKED_OUT/DIRTY; task created | PASS |
| U3 | Undo after paid refund refused and explained | PASS |

## Additional checks (10)

| ID | Expected result | Observed result |
|---|---|---|
| X1 | NO_SHOW on/after check-in date, no refund | PASS |
| X2 | DIRTY room cannot be checked into | PASS |
| X3 | Month-boundary booking counts only nights within selected month | PASS |
| X4 | Refund is sent using original GlobalPay adapter after active provider changes | PASS |
| X5 | NO_SHOW before check-in date rejected | PASS |
| X6 | Undo of pending booking creation removes booking from repository | PASS |
| X7 | Monthly paid revenue is 174.00 and text export contains the amount | PASS |
| X8 | Undo of checkout is refused after housekeeping has cleaned the room | PASS |
| X9 | Undo of check-in restores CONFIRMED / AVAILABLE | PASS |
| X10 | Undo of unpaid PENDING cancellation restores PENDING | PASS |

**Recorded total: 34 PASS, 0 FAIL.** The full test output is saved in `acceptance-test-output.txt`. Re-run `./test.sh` to independently repeat the tests.
