# HotelHub - Build and Verification Report

## Environment

- Java source / bytecode target: Java 17 (`javac --release 17`).
- No external runtime libraries are required.
- All tests use injected fixed `Clock` values; the acceptance runner uses scenario year 2027 because the brief specifies dates without a year.

## Clean build

Command:

```bash
./build.sh
```

Result: **Build successful (Java 17 source compatibility).**

## Automated tests

Command:

```bash
./test.sh
```

Result: **34 PASS, 0 FAIL**.

- Appendix A: 24/24 PASS (`P1-P5`, `Y1-Y3`, `R1-R5`, `L1-L8`, `U1-U3`).
- Additional checks: 10/10 PASS (`X1-X10`), including monthly report export, cross-month occupancy, original payment-provider refund, pending-booking undo, and checkout undo refusal after cleaning.
- Detailed console output: `../acceptance-test-output.txt`.

## Console smoke checks

The three role menus were launched through `./run.sh` and exited cleanly after their respective menu actions:

- Receptionist: room inventory displayed, then returned to role selection.
- Housekeeping: task list displayed, then returned to role selection.
- Manager: monthly report generated and exported to `monthly-report-2027-03.txt`, then returned to role selection. The menu smoke test used an empty in-memory repository (0.00% occupancy and 0.00 revenue); paid revenue and export with an actual booking are separately checked in X7.

The top-level `Run acceptance scenarios` option was also invoked through the console and produced `34 PASS, 0 FAIL`. The captured console evidence is in `Console-Smoke-Test.txt`.

## Static checks

- No `instanceof` appears in the application source under `src/main/java/com/hotelhub`.
- The only `switch` statements in that application source are console menu dispatches on user menu selections. There are no switches on room type, booking status, or payment provider.
- Payment SDK source files in `src/main/java/com/thirdparty/` were compared with the copies under `starter/payment-sdk/`; their SHA-256 hashes match exactly.

## Scope and items requiring team input

- Part D is omitted on the team's report that the instructor cancelled the Change Request. The supplied assignment PDF itself still prints the original Part D; keep the instructor's cancellation message available if needed.
- Complete the contribution table with actual student names, work distribution, and real Git branch / pull-request review evidence. Those facts were not supplied and are intentionally not fabricated.
