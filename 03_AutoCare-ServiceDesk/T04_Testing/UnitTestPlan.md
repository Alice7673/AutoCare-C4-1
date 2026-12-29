# Unit Test Plan

**AutoCare-ServiceDesk · BookingService component · T04-A**

## 1. Scope and basis

This unit test plan covers the BookingService component, which is the component selected in `ClassDiagram.drawio` and `SequenceDiagram.drawio`. The classes, attributes, operations, interfaces and error codes below are taken from the class diagram. SchedulingService, CustomerCommunicationService and AutoCare-Owner are outside this component, so their interfaces are reached through the adapter clients (SchedulingClient, CommunicationClient, VehicleDirectoryClient), which are replaced by controlled fakes when BookingService is tested.

IBookingManagement is an interface and has no executable logic, so its contract is checked by reflection and its five operations are tested through BookingService. The plan follows the unit testing requirements in Week 11: every class, every stated operation and attribute, and the main normal, boundary and error conditions are covered.

## 2. Test approach and conventions

The tests are white-box unit tests: each test starts from a known fixture, performs one operation and checks the returned value, the observable state or the raised error. Private fields are read with a small reflection helper in the test code only for checking state.

Collaborators of BookingService are hand-written fakes or Mockito-style mocks. A fake repository keeps an in-memory map and can be told to throw on save; a fake SchedulingClient returns configured results for checkAvailability, reserveSlot and releaseSlot; a fake CommunicationClient returns true/false or throws. This isolates one unit at a time. JUnit 5 or a similar xUnit tool is enough. No real network or external subsystem is called.

Error convention used in this plan:

- `BookingService.createBooking` never throws for business failures. It returns `BookingResult.failure(code)` with one of INVALID_REQUEST, VEHICLE_NOT_FOUND, SLOT_UNAVAILABLE, RESERVATION_FAILED, INTERNAL_ERROR. A null or blank `slotReference`, or a SchedulingException, counts as a rejected reservation (RESERVATION_FAILED).
- `updateBooking` returns BOOKING_NOT_FOUND, BOOKING_NOT_CANCELLABLE, INVALID_REQUEST, SLOT_UNAVAILABLE, RESERVATION_FAILED or INTERNAL_ERROR. `cancelBooking` returns BOOKING_NOT_FOUND, BOOKING_NOT_CANCELLABLE or INTERNAL_ERROR.
- Notification failures (sendBookingConfirmation, sendRescheduleNotice, sendCancellationNotice returning false or throwing CommunicationException) are logged as warnings and never change a successful result.
- `BookingValidator` uses an injected `Clock`; tests fix "today" to 2027-01-10.
- `listBookings(null)` throws IllegalArgumentException with message INVALID_REQUEST. `findByStatus(null)` and `save(null)` in the repository throw IllegalArgumentException.

## 3. Common test fixtures

IDs: advisor A1 = 33333333-3333-4333-8333-333333333333; owner O1 = 11111111-1111-4111-8111-111111111111; vehicle V1 = 22222222-2222-4222-8222-222222222222; vehicle V2 = 44444444-4444-4444-8444-444444444444 (not registered); booking B1 = aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa. The slot reference is SLOT-2027-01-20-1000.

Valid request R1: advisorId=A1, ownerId=O1, vehicleId=V1, serviceType=OIL_CHANGE, date=2027-01-20, timeSlot=TS1 (10:00–11:00), notes="Oil and filter change". Vehicle fixture VS1: vehicleId=V1, ownerId=O1, registrationNumber="TEST-001", make="TestMake", model="TestModel", year=2022.

Time slots: TS1=10:00–11:00, TS2=11:00–12:00, TS3=10:30–11:30, TS4=09:00–10:00, TS5=11:00–11:00, TS6=11:00–10:00.

Booking fixture BK1: all 13 attributes from the class diagram; bookingId=B1, ownerId=O1, vehicleId=V1, registrationNumber="TEST-001", serviceType=OIL_CHANGE, date=2027-01-20, timeSlot=TS1, notes="Oil and filter change", status=CONFIRMED, slotReference=SLOT-2027-01-20-1000, cancellationReason=null, createdAt=updatedAt=2027-01-10T09:00. Variants change only the stated attribute. IDs are synthetic.

## 4. Test cases

### 4.1 IBookingManagement contract (interface)

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-IF-01 | Reflection contract check on IBookingManagement | Test classpath contains BookingService and IBookingManagement. | Check isAssignableFrom, list declared methods and compare names, parameter types and return types. | IBookingManagement.class.isAssignableFrom(BookingService.class) is true. The five operations are createBooking(BookingRequest): BookingResult, updateBooking(UUID, BookingUpdate): BookingResult, cancelBooking(UUID, String): BookingResult, getBooking(UUID): BookingResult and listBookings(LocalDate): List<BookingRecord>. |

### 4.2 BookingValidator

Inject Clock fixed at 2027-01-10. Start each case from R1 and change only the stated field.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-VAL-01 | validateCreate(request) - all valid | R1. | Call validateCreate(R1). Read isValid() and getMessage(). | isValid() is true and getMessage() is null. Request fields are not modified. |
| UT-VAL-02 | validateCreate - each required field null | Five runs: ownerId=null; vehicleId=null; serviceType=null; date=null; timeSlot=null. | For each run call validateCreate and read isValid(). | Each run returns isValid() false with a non-empty message naming the missing field. No NullPointerException escapes. |
| UT-VAL-03 | validateCreate - null request boundary | request=null. | Call validateCreate(null). | isValid() is false; message "request must not be null". |
| UT-VAL-04 | validateCreate - date before today boundary | date=2027-01-09 (yesterday). | Call validateCreate. | isValid() is false; message mentions date. |
| UT-VAL-05 | validateCreate - date today boundary | date=2027-01-10 (today). | Call validateCreate. | isValid() is true: same-day booking is allowed. |
| UT-VAL-06 | validateCreate - notes length 500 boundary | notes = 500 characters. | Call validateCreate. | isValid() is true. |
| UT-VAL-07 | validateCreate - notes length 501 boundary | notes = 501 characters. | Call validateCreate. | isValid() is false; message mentions notes length. |
| UT-VAL-08 | validateCreate - notes null boundary | notes=null. | Call validateCreate. | isValid() is true: notes are optional. |
| UT-VAL-09 | validateCreate - zero-length slot boundary | timeSlot=TS5. | Call validateCreate. | isValid() is false; message mentions slot duration. |
| UT-VAL-10 | validateCreate - negative-length slot | timeSlot=TS6. | Call validateCreate. | isValid() is false. |
| UT-VAL-11 | validateUpdate(booking, update) - valid | booking=BK1 (CONFIRMED); update={serviceType=null, notes="Customer asked for 9:00 drop-off", date=null, timeSlot=null}. | Call validateUpdate(BK1, update). | isValid() is true. |
| UT-VAL-12 | validateUpdate - booking not cancellable | booking variant with status=CANCELLED. | Call validateUpdate. | isValid() is false; getMessage()="BOOKING_NOT_CANCELLABLE". |
| UT-VAL-13 | validateUpdate - null booking / null update | Runs (null, valid update) and (BK1, null). | Call validateUpdate for each run. | Both runs return isValid() false with a non-empty message. No NullPointerException. |
| UT-VAL-14 | validateUpdate - empty update boundary | update with all four fields null. | Call validateUpdate(BK1, update). | isValid() is false; message "nothing to update". |
| UT-VAL-15 | validateUpdate - new date in the past | update={date=2027-01-09, all others null}. | Call validateUpdate. | isValid() is false. |
| UT-VAL-16 | validateCancel - confirmed booking | booking=BK1. | Call validateCancel(BK1). | isValid() is true. |
| UT-VAL-17 | validateCancel - pending booking boundary | booking variant with status=PENDING. | Call validateCancel. | isValid() is true. |
| UT-VAL-18 | validateCancel - cancelled booking | status=CANCELLED. | Call validateCancel. | isValid() is false; message "BOOKING_NOT_CANCELLABLE". |
| UT-VAL-19 | validateCancel - completed booking | status=COMPLETED. | Call validateCancel. | isValid() is false; message "BOOKING_NOT_CANCELLABLE". |
| UT-VAL-20 | validateCancel - null booking boundary | booking=null. | Call validateCancel(null). | isValid() is false. No NullPointerException. |

### 4.3 TimeSlot (value object)

Expected rule: a slot is the half-open interval [startTime, endTime); overlaps(other) is true only when startTime < other.endTime and other.startTime < endTime; touching boundaries do not overlap.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-TS-01 | overlaps - identical slots | TS1.overlaps(TS1). | Call overlaps. | true. |
| UT-TS-02 | overlaps - partial overlap | TS1.overlaps(TS3) and TS3.overlaps(TS1). | Call both directions. | true in both directions (symmetric). |
| UT-TS-03 | overlaps - adjacent boundary | TS1.overlaps(TS2) and TS4.overlaps(TS1). | Call both. | false in both cases: touching at 11:00 and 10:00 is not an overlap. |
| UT-TS-04 | overlaps - one slot inside another | TS3 inside slot 10:00–12:00. | Call overlaps both directions. | true in both directions. |
| UT-TS-05 | overlaps - disjoint slots | TS4.overlaps(TS2). | Call overlaps. | false. |
| UT-TS-06 | overlaps - null argument | TS1.overlaps(null). | Call overlaps(null), catch exception. | Throws IllegalArgumentException. |
| UT-TS-07 | durationMinutes - normal | TS1. | Call durationMinutes(). | 60. |
| UT-TS-08 | durationMinutes - zero length boundary | TS5. | Call durationMinutes(). | 0. |
| UT-TS-09 | durationMinutes - end before start | TS6. | Call durationMinutes(). | -60 (negative, so the validator rejects it). |

### 4.4 Booking (entity)

Private attributes are read with reflection only for checking. Fixture BK1 gives the expected starting values.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-BK-01 | Initial state (all 13 attributes) | Construct Booking with BK1 values. | Read all 13 private fields. | Every field equals the fixture value. status is CONFIRMED and updatedAt equals createdAt. |
| UT-BK-02 | confirm(slotReference) - from PENDING | Variant with status=PENDING and slotReference=null. | Call confirm("SLOT-2027-01-20-1000"). Read status, slotReference, updatedAt. | status=CONFIRMED, slotReference="SLOT-2027-01-20-1000", updatedAt is after the fixture createdAt. Other fields unchanged. |
| UT-BK-03 | confirm - already CONFIRMED boundary | BK1. | Call confirm("SLOT-OTHER"). | status stays CONFIRMED and slotReference is not replaced. No exception. |
| UT-BK-04 | confirm - blank reference | Variant PENDING. | Call confirm("   "), catch exception. | Throws IllegalArgumentException; status stays PENDING. |
| UT-BK-05 | updateDetails(update) - serviceType and notes | BK1. update={serviceType=MOT_TEST, notes="New notes", date=null, timeSlot=null}. | Call updateDetails(update). Read serviceType, notes, date, timeSlot, status. | serviceType=MOT_TEST, notes="New notes". date, timeSlot and status are unchanged. updatedAt is refreshed. |
| UT-BK-06 | updateDetails - null fields are ignored | BK1. update with only notes="Only notes". | Call updateDetails. | Only notes change. serviceType, date and timeSlot keep BK1 values. |
| UT-BK-07 | reschedule(date, timeSlot, slotRef) | BK1. new date=2027-01-21, timeSlot=TS2, slotReference="SLOT-2027-01-21-1100". | Call reschedule. Read date, timeSlot, slotReference, status, updatedAt. | date=2027-01-21, timeSlot=TS2, slotReference="SLOT-2027-01-21-1100", status=CONFIRMED, updatedAt refreshed. Other fields unchanged. |
| UT-BK-08 | reschedule - cancelled booking | Variant with status=CANCELLED. | Call reschedule(...), catch exception. | Throws IllegalStateException; no field changes. |
| UT-BK-09 | cancel(reason) - from CONFIRMED | BK1. | Call cancel("Customer request"). Read status, cancellationReason, updatedAt. | status=CANCELLED, cancellationReason="Customer request", updatedAt refreshed. Other fields unchanged. |
| UT-BK-10 | cancel - already CANCELLED boundary | Variant CANCELLED with reason "first". | Call cancel("second"). | status stays CANCELLED and cancellationReason stays "first". No exception. |
| UT-BK-11 | cancel - blank reason | BK1. | Call cancel("  "), catch exception. | Throws IllegalArgumentException; status stays CONFIRMED. |
| UT-BK-12 | isCancellable() - each status | Four variants: PENDING, CONFIRMED, CANCELLED, COMPLETED. | Call isCancellable() for each. | PENDING: true. CONFIRMED: true. CANCELLED: false. COMPLETED: false. |

### 4.5 BookingService

Inject fresh fakes. Default fake behaviour: validator valid is not assumed (a real BookingValidator with fixed Clock is used); VehicleDirectoryClient returns VS1; SchedulingClient checkAvailability=true, reserveSlot="SLOT-2027-01-20-1000", releaseSlot=true; CommunicationClient returns true; repository starts with BK1 where the case needs it and records every call.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-SVC-01 | createBooking - success | R1; empty repository. | Call createBooking(R1). Check result, fakes and the saved Booking (read with reflection). | result.success true, result.errorCode null, record has the R1 values and status CONFIRMED. Calls in order: validateCreate (real validator), getVehicle(O1,V1), getAvailability check, reserveSlot, save, sendBookingConfirmation. Saved Booking is CONFIRMED with slotReference SLOT-2027-01-20-1000 and a non-null bookingId. |
| UT-SVC-02 | createBooking - invalid request | R1 with serviceType=null. | Call createBooking. Check fakes. | failure INVALID_REQUEST. getVehicle, checkAvailability, reserveSlot, save and notification are never called. Repository unchanged. |
| UT-SVC-03 | createBooking - vehicle not found | R1; VehicleDirectoryClient returns null. | Call createBooking. | failure VEHICLE_NOT_FOUND. checkAvailability, reserveSlot and save are not called. |
| UT-SVC-04 | createBooking - slot unavailable | R1; checkAvailability=false. | Call createBooking. | failure SLOT_UNAVAILABLE. reserveSlot and save are not called. |
| UT-SVC-05 | createBooking - reservation rejected (blank reference) | R1; reserveSlot returns null (second run: "  "). | Call createBooking for both runs. | failure RESERVATION_FAILED in both runs. save is never called. |
| UT-SVC-06 | createBooking - reservation exception | R1; reserveSlot throws SchedulingException. | Call createBooking. | failure RESERVATION_FAILED; save is never called. |
| UT-SVC-07 | createBooking - persistence failure compensation | R1; repository set to throw on save. | Call createBooking. Check the scheduling fake call log. | failure INTERNAL_ERROR. reserveSlot was called once and releaseSlot(slotReference) was called once with the same reference. No booking returned. |
| UT-SVC-08 | createBooking - notification returns false | R1; CommunicationClient returns false. | Call createBooking. | result.success true with status CONFIRMED; notification was called once with the new record; a warning is logged; no exception. |
| UT-SVC-09 | createBooking - notification exception | R1; CommunicationClient throws CommunicationException. | Call createBooking. | result.success true with status CONFIRMED; warning logged. Booking is already saved and not rolled back. |
| UT-SVC-10 | createBooking - bookingId uniqueness boundary | R1; call createBooking twice with everything else identical. | Compare bookingId of both results. | Both succeed; the two bookingIds are non-null and different. |
| UT-SVC-11 | updateBooking - not found | Repository empty; any valid BookingUpdate. | Call updateBooking(B1, update). | failure BOOKING_NOT_FOUND. validateUpdate, save and scheduling/notification calls never happen. |
| UT-SVC-12 | updateBooking - booking not cancellable | Repository with BK1 variant status=CANCELLED. | Call updateBooking(B1, update with notes). | failure BOOKING_NOT_CANCELLABLE. No save and no scheduling call. |
| UT-SVC-13 | updateBooking - invalid update | Repository with BK1; update with all fields null. | Call updateBooking(B1, update). | failure INVALID_REQUEST. No save. |
| UT-SVC-14 | updateBooking - no slot change | BK1; update={serviceType=MOT_TEST, notes="changed", date=null, timeSlot=null}. | Call updateBooking. | success true; record has MOT_TEST and "changed" notes; save called once; checkAvailability and reserveSlot and releaseSlot never called; sendRescheduleNotice called once; stored booking status still CONFIRMED. |
| UT-SVC-15 | updateBooking - new slot reserved (happy) | BK1; update={date=2027-01-21, timeSlot=TS2, serviceType=OIL_CHANGE, notes=null}; checkAvailability=true; reserveSlot="SLOT-2027-01-21-1100". | Call updateBooking. Check call order and saved booking. | success true; record date=2027-01-21, timeSlot=TS2, slotReference="SLOT-2027-01-21-1100". Order: validateUpdate, checkAvailability(new), reserveSlot(new), reschedule, save, releaseSlot(SLOT-2027-01-20-1000), sendRescheduleNotice. |
| UT-SVC-16 | updateBooking - new slot unavailable | BK1; update moves slot to 2027-01-21/TS2; checkAvailability=false. | Call updateBooking. | failure SLOT_UNAVAILABLE. reserveSlot, save and releaseSlot not called. Stored BK1 keeps old date, slot and reference. |
| UT-SVC-17 | updateBooking - new reservation rejected | Same as UT-SVC-16 but checkAvailability=true and reserveSlot returns null. | Call updateBooking. | failure RESERVATION_FAILED. No save; stored booking unchanged; old slot not released. |
| UT-SVC-18 | updateBooking - persistence failure compensation | As UT-SVC-15 but repository throws on save. | Call updateBooking. Check call log. | failure INTERNAL_ERROR; releaseSlot called for the NEW reference (compensation); notification not called. Stored booking still has the old slot. |
| UT-SVC-19 | updateBooking - old slot release fails | As UT-SVC-15 but releaseSlot returns false (second run: throws). | Call updateBooking for both runs. | success true in both runs; warning logged; record shows the new slot; notification still sent. |
| UT-SVC-20 | updateBooking - reschedule notice fails | As UT-SVC-14 but sendRescheduleNotice returns false. | Call updateBooking. | success true; warning logged; booking saved. |
| UT-SVC-21 | cancelBooking - success | Repository with BK1; releaseSlot=true; notification=true. | Call cancelBooking(B1, "Customer request"). | success true; record status CANCELLED; stored booking has cancellationReason "Customer request"; order: validateCancel, cancel, save, releaseSlot(SLOT-2027-01-20-1000), sendCancellationNotice(record,"Customer request"). |
| UT-SVC-22 | cancelBooking - not found | Repository empty. | Call cancelBooking(B1, "reason"). | failure BOOKING_NOT_FOUND. No save, scheduling or notification call. |
| UT-SVC-23 | cancelBooking - already cancelled | Repository with CANCELLED booking. | Call cancelBooking. | failure BOOKING_NOT_CANCELLABLE. No save and no releaseSlot call. |
| UT-SVC-24 | cancelBooking - releaseSlot fails | As UT-SVC-21 but releaseSlot returns false. | Call cancelBooking. | success true; warning logged; booking still CANCELLED; notification still sent. |
| UT-SVC-25 | cancelBooking - notification fails | As UT-SVC-21 but sendCancellationNotice throws CommunicationException. | Call cancelBooking. | success true; warning logged; booking still CANCELLED. |
| UT-SVC-26 | getBooking - found | Repository with BK1. | Call getBooking(B1). | success true; booking record has bookingId B1, ownerId O1, vehicleId V1, registrationNumber "TEST-001", serviceType OIL_CHANGE, date 2027-01-20, timeSlot TS1, notes, status CONFIRMED, slotReference SLOT-2027-01-20-1000 and updatedAt 2027-01-10T09:00. |
| UT-SVC-27 | getBooking - not found | Repository with BK1 only; call with unknown UUID. | Call getBooking(unknown). | failure BOOKING_NOT_FOUND; result.booking is null. |
| UT-SVC-28 | listBookings - several records for one date | Repository contains BK1 (2027-01-20), BK2 (2027-01-20, CANCELLED) and BK3 (2027-01-21). | Call listBookings(2027-01-20). | Returns exactly two BookingRecord objects with ids B1 and B2. BK3 is not included. |
| UT-SVC-29 | listBookings - empty day boundary | Repository with BK1 only; call with 2027-02-01. | Call listBookings. | Returns an empty list, not null. |
| UT-SVC-30 | listBookings - null date boundary | Repository with BK1. | Call listBookings(null), catch exception. | Throws IllegalArgumentException with message INVALID_REQUEST. Repository unchanged. |

### 4.6 BookingRepositoryImpl

Fresh repository per test. Records R1=B1 (O1, 2027-01-20, CONFIRMED), R2=B2 (O1, 2027-01-20, CANCELLED), R3=B3 (O2, 2027-01-21, CONFIRMED) where needed.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-REP-01 | save(booking) - new record | Empty repository; BK1. | Call save(BK1); check return; call findById(B1). | Returns BK1. findById(B1) returns Optional containing BK1. |
| UT-REP-02 | save - existing id is replaced | Repository contains BK1; BK1b has the same id but notes="updated" and status=CANCELLED. | Call save(BK1b); read stored value. | findById(B1) returns BK1b; stored size stays 1. |
| UT-REP-03 | save - null argument | booking=null. | Call save(null), catch exception. | Throws IllegalArgumentException; repository still empty. |
| UT-REP-04 | findById - existing id | Repository preloaded with BK1 and BK2. | Call findById(B1). | Optional containing BK1. |
| UT-REP-05 | findById - missing id and null id boundary | Repository with BK1. | Call findById(unknown UUID) and findById(null). | Optional.empty() for both; no exception and no change. |
| UT-REP-06 | findByOwner - filter | Repository with B1 (O1), B2 (O1), B3 (O2). | Call findByOwner(O1). | Exactly B1 and B2; list size 2. |
| UT-REP-07 | findByOwner - owner with no records boundary | Repository with B1 only (O1). | Call findByOwner(O2). | Empty list, not null. |
| UT-REP-08 | findByDate - filter | Repository with B1, B2 (2027-01-20) and B3 (2027-01-21). | Call findByDate(2027-01-20). | Exactly B1 and B2. |
| UT-REP-09 | findByDate - no records boundary | Repository with B1 only. | Call findByDate(2027-03-01). | Empty list, not null. |
| UT-REP-10 | findByStatus - filter | Repository with B1 (CONFIRMED), B2 (CANCELLED), B3 (CONFIRMED). | Call findByStatus(CONFIRMED). | Exactly B1 and B3. |
| UT-REP-11 | findByStatus - null boundary | Repository with B1. | Call findByStatus(null), catch exception. | Throws IllegalArgumentException; repository unchanged. |

### 4.7 SchedulingClient (adapter to IScheduling)

The underlying IScheduling provider is a local stub object that records requests.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-SCL-01 | checkAvailability - forwards parameters | Stub configured to reply true (second run: false). | Call checkAvailability(OIL_CHANGE, 2027-01-20, TS1). Check stub log. | Returns true (then false). Stub saw one call with exactly OIL_CHANGE, 2027-01-20, TS1. |
| UT-SCL-02 | reserveSlot - confirmed | Stub replies with slotReference "SLOT-2027-01-20-1000". | Call reserveSlot(V1, OIL_CHANGE, 2027-01-20, TS1). | Returns "SLOT-2027-01-20-1000". Stub saw one reserve call with the same four arguments. |
| UT-SCL-03 | reserveSlot - rejected | Stub replies SLOT_UNAVAILABLE (or blank reference). | Call reserveSlot. | Returns null (no reference). No exception. |
| UT-SCL-04 | releaseSlot - true/false and error | Stub replies true, then false; then throws on transport failure. | Call releaseSlot(ref) in each run. | Returns true, then false. Transport failure is wrapped in SchedulingException with the original cause. |

### 4.8 CommunicationClient (adapter to ICustomerCommunication)

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-CCL-01 | sendBookingConfirmation - delivered | Stub records the BookingRecord argument and returns true. | Call with the BK1 record. | Returns true; stub received record with bookingId B1, serviceType OIL_CHANGE, date 2027-01-20 and timeSlot TS1. |
| UT-CCL-02 | sendRescheduleNotice / sendCancellationNotice - mapping | Stub returns true for both. | Call each with the BK1 record (reason "Customer request"). | Both return true; cancellation stub received the same reason string; no exception. |
| UT-CCL-03 | Any send - provider failure | Stub throws CommunicationException (second run: returns false). | Call sendBookingConfirmation. | First run: CommunicationException is passed to the caller. Second run: returns false. |

### 4.9 VehicleDirectoryClient (adapter to IVehicleProfile)

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-VCL-01 | getVehicle - found and mapped | Stub returns VehicleDetails VS1 for (O1, V1). | Call getVehicle(O1, V1). | Returns VehicleSummary with vehicleId V1, ownerId O1, registrationNumber "TEST-001", make "TestMake", model "TestModel", year 2022. |
| UT-VCL-02 | getVehicle - not found | Stub returns NOT_FOUND or a vehicle owned by another owner. | Call getVehicle(O1, V2). | Returns null. No exception. |
| UT-VCL-03 | getVehicle - fallback to listVehicles | Stub supports only listVehicles(O1) returning [VS1, VS-other]. | Call getVehicle(O1, V1). | Returns the mapped summary for V1 taken from the list; VS-other is ignored. |

### 4.10 DTOs and enumerations

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-DTO-01 | BookingUpdate.isEmpty() | All four fields null; then one field set per run (date, timeSlot, serviceType, notes). | Call isEmpty() for each run. | true when all four are null; false in each of the four single-field runs. |
| UT-DTO-02 | BookingUpdate.changesSlot() | Runs: date only; timeSlot only; serviceType only; notes only; serviceType+notes; all null. | Call changesSlot() for each run. | true when date or timeSlot is set; false for serviceType only, notes only, both, and all null. |
| UT-DTO-03 | BookingResult.success(record) | Record from BK1. | Call BookingResult.success(record). | success=true, errorCode=null, booking is the same record object. |
| UT-DTO-04 | BookingResult.failure(code) | errorCode=SLOT_UNAVAILABLE. | Call BookingResult.failure(SLOT_UNAVAILABLE). | success=false, booking=null, errorCode=SLOT_UNAVAILABLE. |
| UT-ENUM-05 | Enumeration literals | No special setup. | Check values() length and names; call valueOf for each literal; call valueOf("UNKNOWN"). | BookingStatus has PENDING, CONFIRMED, CANCELLED, COMPLETED in that order. ServiceType has GENERAL_SERVICE, MOT_TEST, OIL_CHANGE, BRAKE_REPAIR, DIAGNOSTICS. ErrorCode has INVALID_REQUEST, VEHICLE_NOT_FOUND, SLOT_UNAVAILABLE, RESERVATION_FAILED, BOOKING_NOT_FOUND, BOOKING_NOT_CANCELLABLE, INTERNAL_ERROR. valueOf("UNKNOWN") throws IllegalArgumentException. |
| UT-DTO-06 | BookingRecord and VehicleSummary attribute state | Build record with the 11 BookingRecord fields and summary with the 6 VehicleSummary fields from the fixtures. | Read back the fields. | All field values equal the fixtures; no conversion or rounding. |

## 5. Coverage summary

| Class in the class diagram | Test IDs | Main conditions covered |
|---|---|---|
| IBookingManagement (interface) | UT-IF-01 | Contract and five operation signatures |
| BookingValidator | UT-VAL-01 to UT-VAL-20 | validateCreate, validateUpdate, validateCancel; null, boundary and past-date cases |
| TimeSlot | UT-TS-01 to UT-TS-09 | overlaps boundaries, duration |
| Booking | UT-BK-01 to UT-BK-12 | All 13 attributes; confirm, updateDetails, reschedule, cancel, isCancellable |
| BookingService | UT-SVC-01 to UT-SVC-30 | Five operations; success, each error code, compensation, notification tolerance, call order |
| BookingRepositoryImpl | UT-REP-01 to UT-REP-11 | save, findById, findByOwner, findByDate, findByStatus; null and empty boundaries |
| SchedulingClient | UT-SCL-01 to UT-SCL-04 | Adapter mapping and exception wrapping |
| CommunicationClient | UT-CCL-01 to UT-CCL-03 | Message mapping and failure propagation |
| VehicleDirectoryClient | UT-VCL-01 to UT-VCL-03 | Mapping, not-found null, listVehicles fallback |
| BookingRequest, BookingUpdate, BookingRecord, BookingResult, VehicleSummary, ValidationResult | UT-DTO-01 to UT-DTO-04, UT-ENUM-05 and UT-DTO-06 | isEmpty, changesSlot, factory methods, attribute state |
| BookingStatus, ServiceType, ErrorCode | UT-ENUM-05 | Literals and invalid valueOf |

All operations listed in the class diagram for the BookingService component have at least one normal case, and each error code of the ErrorCode enumeration is produced and checked by at least one test. The sequence diagram paths (m1 to m12, the opt frame, and the alt and loop frames) are covered by UT-SVC-01 to UT-SVC-30 and the validator and entity tests.
