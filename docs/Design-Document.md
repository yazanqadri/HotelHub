# HotelHub - Design Document

**Course:** Advanced Software Engineering  
**Institution:** An-Najah National University  
**Project:** HotelHub - Nablus Grand Hotel  
**Implementation:** Java 17, framework-free domain, in-memory repositories  
**Version:** 1.0  
**Scope note:** Part D / Change Request is omitted because the team reports that the instructor cancelled it. The supplied assignment PDF itself contains the original Part D instructions; retain the instructor's cancellation notice with the submission if requested.

---

## 1. Part A - Legacy System Diagnosis

The analysis below refers to the unmodified files in `starter/legacy-hotel/`. File and line references refer to the supplied starter version.

```{=latex}
\newpage
\begin{landscape}
\small
```

| # | File / method | Problem | Principle or smell violated | Consequence |
|---:|---|---|---|---|
| 1 | HotelManager / bookRoom() / lines 27-94 | One method validates input, chooses rooms, calculates prices, writes persistence, sends email, and prints receipts. | SRP; God Method | A pricing change can affect persistence or notifications; the method is difficult to test in isolation. |
| 2 | HotelManager / bookRoom() / lines 34-59 | Uses instanceof MaintenanceRoom and a switch on room type. New room types require editing the manager. | OCP; type checking | Each new type increases branching and regression risk. |
| 3 | MaintenanceRoom / getPrice(), setPrice() / lines 8-16 | A subtype overrides inherited methods by throwing exceptions instead of honoring the base Room contract. | LSP | Code that expects a Room cannot safely use every subtype; callers must know the subtype first. |
| 4 | HotelService + HousekeepingStaff / lines 3-29 | The broad service interface requires housekeeping to implement booking, cancellation, reporting, and promotions; unsupported methods throw or do nothing. | ISP | Role-specific classes implement operations they do not support; clients see a misleading contract. |
| 5 | HotelManager / fields / lines 15-16 | HotelManager constructs MySqlDatabase and EmailSender directly. | DIP; hidden dependencies | Infrastructure cannot be replaced or mocked without changing the manager. |
| 6 | HotelManager / bookings, bookRoom() / lines 12-13, 75-78 | A booking is stored as a comma-separated String in Map<Integer,String>. | Primitive obsession; weak domain model | Data is parsed by index; field order changes are fragile and validation is scattered. |
| 7 | HotelManager / pricing, cancellation / lines 46-71, 105-113 | Money and totals are represented using double. | Floating-point money smell | Binary floating-point representation can create rounding errors in financial calculations. |
| 8 | HotelManager / pricing / line 61 | Calls LocalDate.now() directly and derives summer pricing from the machine's current month rather than the booking check-in date. | Hidden time dependency; testability defect | The same booking can be priced differently depending on when and where the program runs; historical/future scenarios are hard to reproduce. |
| 9 | HotelManager / VIP rules / lines 68-70, 108-109 | Membership is inferred from a VIP: prefix in the guest's name. | Primitive obsession; misplaced domain data | A person's name becomes a pricing and refund flag; renaming a guest changes business behavior. |
| 10 | HotelManager / cancelBooking() / lines 104-118 | Refunds are based on stay length and VIP prefix, not days until check-in; the percentages do not match the required rules. | Incorrect business logic; magic numbers | Refund amounts can be materially wrong and cannot represent the required 7-day / 2-6-day / under-2-day rules. |
| 11 | HotelManager / isBooked() / lines 155-159 | Booking records contain only room and number of nights, not check-in/check-out dates; a room is treated as booked indefinitely. | Missing domain concept; incomplete validation | The system cannot reject only overlapping date ranges or allow a new booking beginning on the prior check-out date. |
| 12 | Room / fields / lines 1-5 | number, type, price are protected and clean is public and mutable. | Encapsulation violation | Any caller can put a room into an invalid or inconsistent state. |
| 13 | MySqlDatabase / field, selectAll() / lines 6, 22-24 | A static mutable table is shared globally, and selectAll() returns the mutable backing list. | Global state; encapsulation | Tests and application instances can affect each other; callers can mutate repository data without control. |
| 14 | HotelManager / generateMonthlyReport() / lines 131-145 | Report ignores the requested month, booking state, occupancy, and refunds; it also manually closes FileWriter and swallows the cause of I/O errors. | SRP; incorrect reporting; poor error handling | The output is not a monthly occupancy/revenue report and file failures are difficult to diagnose. |
| 15 | HotelManager / constructor / lines 18-24 | Room inventory and prices are hard-coded in the manager. | OCP; magic numbers | A room inventory or rate update requires source changes and recompilation. |
| 16 | HotelManager / bookRoom() / lines 80-84 | HTML email content and SMTP sending are embedded in the booking method. | SRP; tight coupling | Notification formatting/transport changes force edits to booking logic. |

```{=latex}
\end{landscape}
\normalsize
\newpage
```

### Three legacy snippets and their replacement

**Example 1 - room type checking (`HotelManager.java`, lines 34-59):**

```java
if (r instanceof MaintenanceRoom) continue;
if (r.getType().equals(roomType) && !isBooked(r.getNumber())) { ... }
switch (roomType) {
    case "DOUBLE": total = total + 10 * nights; break;
    case "SUITE": total = total + 30 * nights + 25; break;
}
```

The rebuilt design uses `Room` subclasses for their own charge behavior and a `RoomFactory` registry injected into `RoomLoader`. The loader does not contain a room-type switch; a new type is added by registering another factory.

**Example 2 - stringly typed booking storage (`HotelManager.java`, lines 12-13 and 75-78):**

```java
Map<Integer, String> bookings = new HashMap<>();
String row = guestName + "," + guestEmail + "," + room.getNumber() + "," + nights + "," + total;
bookings.put(id, row);
```

The rebuilt design has a `Booking` domain object with typed `Guest`, `Room`, `DateRange`, `Money`, extras, captured pricing policy, payment provider, refund, and state. Repositories persist `Booking` references in an in-memory map behind an interface.

**Example 3 - incorrect monetary refund logic (`HotelManager.java`, lines 105-113):**

```java
double total = Double.parseDouble(parts[4]);
if (parts[0].startsWith("VIP:")) refund = total;
else if (nights >= 7) refund = total * 0.5;
else refund = total * 0.8;
```

The rebuilt design uses `Money` backed by `BigDecimal`, a `RefundStrategy`, injected `Clock`, and the exact number-of-days-before-check-in rules. The refund is sent through the payment adapter originally used for the charge.

---

## 2. Part B - Domain and Class Diagram

The final class model is documented in:

- `HotelHub-overview.puml` - all implementation packages, class/interface/enum names and relationships.
- `HotelHub-domain.puml` - domain fields, methods, visibility, state classes and multiplicities.
- `HotelHub-patterns.puml` - all pattern participants and their relationships.
- `HotelHub-repositories-ui.puml` - repositories, application service, report, UI and composition root.

Rendered UML-style diagrams are provided as PNG and SVG files: `HotelHub-architecture`, `HotelHub-domain-detail`, `HotelHub-application-detail`, and `HotelHub-patterns`. The corresponding hand-authored PlantUML sources are the `.puml` files in this folder.

The code uses Java namespace classes (`Domain`, `Pricing`, `RoomLoading`, `Payments`, `Notifications`, `Repositories`, and `Commands`) with public static nested model/pattern types. The UML labels these nested types by their actual qualified names. Class relationships and method signatures are represented in the detailed diagrams; all diagrams are authored to correspond to the committed source.

![HotelHub package and dependency overview](HotelHub-architecture.png)

![Domain model detail](HotelHub-domain-detail.png)

![Application services, repositories, and command detail](HotelHub-application-detail.png)

![Required pattern participants](HotelHub-patterns.png)

### Core multiplicities

- Every `Booking` has exactly one `Guest`, one `Room`, one `DateRange`, and one final `Money` total.
- A `Booking` has zero or one original `PaymentGateway` reference until successfully paid.
- The in-memory booking repository holds zero or more bookings; the room repository holds one or more configured rooms.
- An `EventBus` has zero or more `BookingObserver` listeners.
- A `CommandHistory` maintains zero or more undo and redo commands.
- An `InMemoryHousekeepingRepository` holds zero or more housekeeping tasks.

### Main state and room rules

A booking starts in `PendingState`, becomes `ConfirmedState` only after a successful charge, then `CheckedInState`, and finally `CheckedOutState`. It can enter `CancelledState` from pending or confirmed, or `NoShowState` from confirmed on/after its check-in date. Each state determines both whether an action is allowed and the next state; cancellation state retains the state from which it was entered so a permitted no-refund undo can restore the correct state. Room status is modeled separately from booking state. A room under maintenance cannot be booked; a DIRTY room can be reserved for future dates but cannot be checked into until housekeeping marks it AVAILABLE.

---

## 3. Part C - Implementation and SOLID

### C1 - Technical constraints

- Java 17 source compatibility; no framework is used in the domain.
- No `instanceof` checks appear in application source.
- Booking actions are resolved by state classes and a state factory registry, not a switch/if chain over booking status.
- Room creation uses injected factories; pricing charge behavior uses room polymorphism. There is no room-type switch.
- Payment provider selection uses a `GatewayRegistry`; the booking remembers the exact adapter that accepted its payment.
- Services receive repositories, clock, observers, registries and pricing/refund strategies through constructors.
- `Main` is the composition root that creates the in-memory repositories, payment SDK adapters, observers, room factory registry and service wiring.
- `Money`, `Email`, `DateRange`, `Guest`, booking draft and report types are immutable records/value objects where appropriate. Mutable state remains private and is exposed through controlled methods.
- Final monetary amounts use `BigDecimal` and scale 2 with `HALF_UP`. Intermediate pricing operations use `BigDecimal` without rounding until the final amount is created.
- `Clock` is injected and all date-based behavior reads from it.
- Collections are returned as immutable snapshots/copies.
- Repositories are interfaces with in-memory implementations.
- Invalid operations use named domain exceptions such as RoomNotAvailableException, InvalidStateTransitionException, InvalidDateRangeException, and InvalidEmailException.

### C2/C4 - Required design pattern justifications

**1. Factory Method - room creation**  
Problem solved: room creation should vary by room type without changing the text-file parser. Roles: `RoomFactory` is the creator interface; `SingleRoomFactory`, `DoubleRoomFactory`, and `SuiteRoomFactory` are concrete creators; `RoomLoader` uses an injected factory registry. Without the pattern, the loader would switch on TYPE and instantiate concrete rooms itself. Trade-off: the composition root must register each new factory.

`RoomLoader -> RoomFactory <- {SingleRoomFactory, DoubleRoomFactory, SuiteRoomFactory}`

**2. Builder - booking creation**  
Problem solved: a booking has four required facts and several optional extras. Roles: `BookingBuilder` accumulates choices and `build()` validates required values/dates to produce `BookingDraft`; `HotelService` creates the final `Booking`. Without the pattern, callers need a long constructor or mutable partially initialized booking. Trade-off: one additional builder/draft type is maintained.

`BookingBuilder --build()--> BookingDraft --> HotelService --> Booking`

**3. Strategy - pricing and refunds**  
Problem solved: pricing behavior must change at runtime without embedding a policy decision chain in the service. Roles: `PricingStrategy` with `StandardPricing` and `RamadanPricing`; `RefundStrategy` with `StandardRefundStrategy`. The manager selects a pricing strategy for future bookings. The booking stores the calculated total and policy name, so later changes do not reprice it. Without Strategy, seasonal, stay-length, membership, and Ramadan conditions would be mixed into booking service methods. Trade-off: adding a policy requires another strategy implementation and registration/selection.

`HotelService --> PricingStrategy <- StandardPricing / RamadanPricing`

**4. Decorator - booking extras**  
Problem solved: optional extras must be combinable in any order. Roles: `PriceCalculator` is the component; `RoomPrice` is the base; `ExtraDecorator` is the abstract decorator; extra-bed, pickup, and late-checkout decorators add charges. Without Decorator, the calculator would contain multiple booleans and repeated nested conditionals. Trade-off: the calculation is represented by a nested chain, which takes practice to debug.

`RoomPrice -> ExtraBedDecorator -> AirportPickupDecorator -> LateCheckoutDecorator`

**5. Adapter - payment providers**  
Problem solved: PayFast accepts integer cents and returns an error code, while GlobalPay accepts `BigDecimal` and throws SDK exceptions. Roles: `PaymentGateway` is the target interface; `PayFastAdapter` and `GlobalPayAdapter` adapt each SDK. SDK exception types do not escape the adapter boundary. Refund uses the adapter stored at original payment time. Without Adapter, the service would depend on both SDK APIs and provider-specific errors. Trade-off: wrappers must be maintained if a third-party SDK changes.

`HotelService --> PaymentGateway <- PayFastAdapter -> PayFastClient; GlobalPayAdapter -> GlobalPayGateway`

**6. State - booking lifecycle**  
Problem solved: action availability changes with the booking lifecycle. Roles: `BookingState` and the six concrete state classes. Each state implements allowed actions, reservation participation and reporting participation. Without State, service methods would contain repeated status conditionals and transition rules would be scattered. Trade-off: each distinct lifecycle state requires a separate class and transition tests.

`Booking *-- BookingState <- PendingState / ConfirmedState / CheckedInState / CheckedOutState / CancelledState / NoShowState`

**7. Observer - notifications and audit**  
Problem solved: a booking transition must notify several independent consumers without coupling the booking to email, SMS, housekeeping or audit implementations. Roles: `EventBus` is the subject; `BookingObserver` is the observer interface; email, SMS, housekeeping and audit observers listen to `BookingEvent`. SMS listener sends only when `Guest.phone` exists. Without Observer, service code would directly call every integration on every state change. Trade-off: event order and listener failures need deliberate handling.

`EventBus o-- BookingObserver <- EmailObserver / SmsObserver / HousekeepingObserver / AuditObserver`

**8. Command - receptionist undo/redo**  
Problem solved: receptionist actions must be reversible where business rules permit. Roles: `Command` interface; create/check-in/check-out/cancel command classes; `CommandHistory` as invoker. Undoing checkout restores CHECKED_IN, OCCUPIED, and removes the pending housekeeping task. A cancellation after a refund has been paid refuses undo and records the refusal in the audit log. Without Command, menu handlers would execute actions directly and could not maintain a reliable history. Trade-off: each action needs reversible-state data and explicit refusal rules.

`CommandHistory o-- Command`

`Command <- CreateBookingCommand / CheckInCommand`

`Command <- CheckOutCommand / CancelBookingCommand`

---

## 4. Console Roles and Reports

The console has three role menus:

- **Receptionist:** list rooms, create bookings, pay, check in, check out, cancel, mark no-show, list bookings, undo and redo.
- **Housekeeping:** list tasks and mark a room cleaned. Cleaning changes the room to AVAILABLE and marks the task COMPLETED.
- **Manager:** switch Standard/Ramadan pricing, switch PayFast/GlobalPay provider, generate/export a monthly report, and view the audit log.

The monthly report clips stay dates to the requested month for room-night occupancy. Revenue includes the totals of bookings in CONFIRMED, CHECKED_IN, or CHECKED_OUT states whose check-in month is the report month, less recorded refunds for that check-in month. This booking-month convention is used because the specification does not state a separate revenue-recognition date.

---

## 5. Acceptance Test Results

The automated acceptance runner exercises the real application services, adapters, repositories, observers, command history and report logic. It prints each expected result beside the actual observed amount, status, room/task state, notification counts, or rejection exception. All date-dependent scenarios use an injected fixed `Clock` and the scenario year 2027 so results are deterministic.

| Group | Scenario IDs | Result |
|---|---|---:|
| Pricing | P1-P5 | 5 / 5 PASS |
| Payments | Y1-Y3 | 3 / 3 PASS |
| Refunds | R1-R5 | 5 / 5 PASS |
| Room lifecycle / notifications / housekeeping | L1-L8 | 8 / 8 PASS |
| Undo / redo | U1-U3 | 3 / 3 PASS |
| Additional rule checks | X1-X10 | 10 / 10 PASS |
| **Total** | **34 executed checks** | **34 PASS, 0 FAIL** |

Run `./test.sh` to repeat the checks. The full actual output is stored in `acceptance-test-output.txt`. The top-level console also offers **Run acceptance scenarios**.

---

## 6. Part D Status

Part D is intentionally not implemented in this build because the team reports that the instructor cancelled the Change Request requirement. The cancellation is an instruction relayed by the team and is not printed in the supplied PDF. No fictional change request, impact report, `v1.1` tag, or post-change diff is fabricated.

---

## 7. Contribution Statement (complete with actual team details)

| Team member | Actual work completed | Branches / commits / review evidence |
|---|---|---|
| [Student 1 - name] | [Fill in actual contribution] | [Fill in actual Git evidence] |
| [Student 2 - name] | [Fill in actual contribution] | [Fill in actual Git evidence] |
| [Student 3 - name, if applicable] | [Fill in actual contribution] | [Fill in actual Git evidence] |

Do not leave placeholders in the submitted copy. Replace them only with the real team names, work, and Git evidence.

## 8. AI Usage Statement

Generative AI assistance (ChatGPT) was used to help interpret the assignment brief, propose/refine the object-oriented design, write and debug parts of the Java implementation, prepare UML source, prepare documentation, and create/run acceptance checks. The team must review the complete source code, verify the behavior, understand the design, and accurately disclose this assistance under the course's academic-integrity rules. No team member contributions, pull requests, reviews, or instructor feedback have been fabricated in this document.
