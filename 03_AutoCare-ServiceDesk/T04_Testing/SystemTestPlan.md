# System Test Plan

**AutoCare-ServiceDesk · Use case UC-3 Create Service Appointment · T04-B**

## 1. Purpose and scope

This system test plan checks the AutoCare-ServiceDesk subsystem as a whole for one use case: UC-3 Create Service Appointment. It is the same use case used for the activity diagram (T01-B) and the createBooking sequence diagram (T03-B). The test cases follow the paths and guards of that activity diagram and the internal messages and alt/opt fragments of the sequence diagram. The main requirement exercised is FR-SA-1 (Manage Bookings), supported by FR-SA-3 (customer communication, through the confirmation message), FR-SA-4 (slot availability and reservation through IScheduling) and FR-SA-5 (the advisor logs in before any protected operation).

Unit tests for the classes of BookingService are in the separate unit test plan. Here the tester uses the advisor-facing portal and the public interfaces as a normal user would, from login to the displayed result and the saved data. No other team's real system is required.

## 2. Test approach and environment

This is black-box scenario testing at system level. The tester never calls private methods. The system under test is the deployed build of ServiceDeskPortal, AccessService and BookingService running against a fresh test database.

The collaborators of UC-3 that the activity diagram touches only through interfaces are replaced by controllable local stubs: SchedulingService by an IScheduling stub (checkAvailability, getAvailability, reserveSlot, releaseSlot), CustomerCommunicationService by an ICustomerCommunication stub (sendBookingConfirmation, sendRescheduleNotice, sendCancellationNotice) and AutoCare-Owner by an IVehicleProfile stub (getVehicle, listVehicles). This makes slot, notification and vehicle outcomes deterministic for every test. SchedulingService and CustomerCommunicationService are still exercised for real on the BookingService side of those interfaces, through the SchedulingClient and CommunicationClient adapters. The residual risk at the stubs is covered by the unit tests of those two services and by integration testing when the AutoCare-Owner and AutoCare-Workshop teams deliver their interfaces.

The BookingValidator uses an injected Clock fixed at 2027-01-10T09:00. All test dates are after the date of this plan, 2026-12-26. Use synthetic test data only. IDs, email addresses and passwords are examples for the test database, not production data.

To decide whether a test passes, the visible result, the stub call log and the saved data must all match the path selected in the activity diagram and the guards in the sequence diagram. For failure paths, no booking record may be left behind and no slot may stay reserved.

## 3. Shared test data and preconditions

Advisor A1 has id 33333333-3333-4333-8333-333333333333, email advisor.one@example.test and password TestPass#123. The account is registered and can log in. Owner O1 has id 11111111-1111-4111-8111-111111111111. Vehicle V1 has id 22222222-2222-4222-8222-222222222222, registration TEST-001, make TestMake, model TestModel, year 2022 and belongs to O1. Vehicle V2 has id 44444444-4444-4444-8444-444444444444 and is not registered for O1 in the IVehicleProfile stub.

Valid request R1: advisorId=A1, ownerId=O1, vehicleId=V1, serviceType=OIL_CHANGE, date=2027-01-20, timeSlot TS1 = 10:00–11:00, notes="Oil and filter change". Alternative slot TS4 = 09:00–10:00 and TS2 = 11:00–12:00 on 2027-01-20.

Unless a test says otherwise, the IScheduling stub returns checkAvailability=true for TS1, reserveSlot="SLOT-2027-01-20-1000", getAvailability lists TS1, TS4 and TS2 as available, and releaseSlot=true. The ICustomerCommunication stub returns delivered=true. The IVehicleProfile stub returns V1 for (O1, V1) and NOT_FOUND for (O1, V2). The BookingRepository test database starts with zero bookings on 2027-01-20, and the stub call logs are cleared before every test.

## 4. System test cases

### ST-01  Service appointment created when details are valid and the slot is available

| Item | Details |
|---|---|
| Test case ID | ST-01 |
| Priority / type | High · Main success scenario |
| Traceability | Activity: Receive booking request from customer → BookingRequest → Validate customer and vehicle details → [details valid] → Check slot availability → [available] → Reserve slot → Reservation confirmed? → [reserved] → SlotReservation → Create service appointment → ServiceAppointment → Send booking confirmation → BookingConfirmation → Receive booking confirmation → Update daily service schedule → View confirmed appointment on schedule → success end. Sequence: createBooking success path m1–m12; opt [delivered = false] not taken. Requirements: FR-SA-1, FR-SA-3, FR-SA-4, FR-SA-5. |
| Objective | Check that a valid request for an available slot creates one confirmed appointment, sends the customer confirmation and appears on the daily schedule. |

**Test Data**

- Input: log in as A1; booking request R1 as specified in section 3.
- Stored data at start: advisor A1 exists; the IVehicleProfile stub returns V1 for O1; no booking exists for 2027-01-20.
- Stubs: IScheduling checkAvailability(OIL_CHANGE, 2027-01-20, TS1)=true; reserveSlot returns "SLOT-2027-01-20-1000"; ICustomerCommunication returns delivered=true.
- Expected output: a success BookingResult with a non-blank bookingId, ownerId O1, vehicleId V1, serviceType OIL_CHANGE, date 2027-01-20, timeSlot 10:00–11:00, status CONFIRMED, slotReference SLOT-2027-01-20-1000.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare a fresh test database with advisor A1, configure the stubs as above, clear the stub logs and record the booking count for 2027-01-20. | Setup succeeds. Booking count is 0 and the stub logs are empty. |
| 2 | Open the portal and log in as A1 with advisor.one@example.test / TestPass#123. | Login succeeds and the portal receives a session with advisorId A1, an accessToken and an expiry time. The advisor booking page opens. |
| 3 | Enter the details of R1 for owner O1, vehicle TEST-001, OIL_CHANGE, 2027-01-20, 10:00–11:00, notes "Oil and filter change", and submit. | The portal sends one createBooking request. No validation error is shown. |
| 4 | Read the stub call log. | validateCreate passed. getVehicle(O1, V1) is called once. checkAvailability(OIL_CHANGE, 2027-01-20, TS1) is called once and returns true. reserveSlot(V1, OIL_CHANGE, 2027-01-20, TS1) is called once and returns SLOT-2027-01-20-1000. No other reservation is made. |
| 5 | Wait for the result in the portal. | The booking is shown as confirmed: bookingId is not blank, and owner, vehicle, service type, date and time slot equal the request. Status is CONFIRMED. No error code is displayed. |
| 6 | Read the ICustomerCommunication stub log. | sendBookingConfirmation is called once with a BookingRecord whose values match the saved booking. The stub returns delivered=true. No reschedule or cancellation notice is sent. |
| 7 | Read the BookingRepository for 2027-01-20 and compare with the count before the test. | Exactly one new booking exists. All fields match R1, status is CONFIRMED, slotReference is SLOT-2027-01-20-1000, cancellationReason is null, and createdAt/updatedAt come from the fixed clock 2027-01-10T09:00. |
| 8 | Open the advisor daily schedule for 2027-01-20 (listBookings). | The new appointment is listed once with status CONFIRMED and the slot 10:00–11:00. The success final state is reached. |

### ST-02  Invalid booking details are corrected and the corrected request succeeds

| Item | Details |
|---|---|
| Test case ID | ST-02 |
| Priority / type | High · Activity loop for corrected details / sequence alt [request invalid] |
| Traceability | Activity: Receive booking request → BookingRequest → Validate customer and vehicle details → Details valid? → [details invalid] → Return validation error → ValidationError → Review error and correct booking details → [details corrected] → Validate customer and vehicle details (second pass) → [details valid] → the success path of ST-01 to the success end. Sequence: createBooking page 2 alt [request invalid] m2–m3 returns failure(INVALID_REQUEST); the corrected request then follows the page 1 success path. Requirements: FR-SA-1. |
| Objective | Check that invalid details are rejected with INVALID_REQUEST, create nothing, and that correcting the details lets the same booking succeed. |

**Test Data**

- Input: first submission R1 with notes = 501 characters ("x" repeated 501 times). Second submission is the valid R1 (notes "Oil and filter change").
- Stored data at start: as ST-01; booking count for 2027-01-20 is 0.
- Stubs: as ST-01.
- Expected output: first attempt returns failure with errorCode INVALID_REQUEST and no booking. Second attempt returns a success BookingResult with status CONFIRMED.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and stubs as in ST-01. Clear the stub logs and record the booking count. | Setup ready. Count is 0. Stub logs are empty. |
| 2 | Log in as A1, open the create-booking page and enter R1 with the 501-character notes. Submit. | The portal sends the request. BookingValidator.validateCreate returns invalid because the notes exceed 500 characters. |
| 3 | Read the portal result. | An error message with INVALID_REQUEST is shown. No confirmation and no bookingId are displayed. |
| 4 | Read the stub logs and the booking repository. | getVehicle, checkAvailability, reserveSlot and sendBookingConfirmation were not called. The booking count is still 0. |
| 5 | The advisor edits the notes to "Oil and filter change" and submits again (activity loop [details corrected] back to validation). | A second createBooking request is sent with the corrected R1. Validation passes. |
| 6 | Read the stub call log after the second submission. | getVehicle, checkAvailability and reserveSlot are each called once for R1. reserveSlot returns SLOT-2027-01-20-1000. |
| 7 | Read the portal result and the booking repository. | A confirmation is shown. The repository holds exactly one booking for 2027-01-20 with notes "Oil and filter change" and status CONFIRMED. No record of the rejected attempt exists. The schedule shows the appointment once. |

### ST-03  Vehicle that does not belong to the owner is rejected and no booking is created

| Item | Details |
|---|---|
| Test case ID | ST-03 |
| Priority / type | Medium · Negative path from sequence diagram / "No booking created" failure end |
| Traceability | Activity: Receive booking request → BookingRequest → Validate customer and vehicle details → Details valid? → [details invalid] → Return validation error → ValidationError → Review error and correct booking details; the request cannot be corrected because the vehicle is not registered for the owner, so the flow ends at the "No booking created" failure end. The simplified activity diagram models only the corrected loop; the uncorrectable result is the same failure end. Sequence: createBooking page 2 alt [vehicle not found] m2–m4, getVehicle returns not found, return failure(VEHICLE_NOT_FOUND). Requirements: FR-SA-1. |
| Objective | Check that a structurally valid request for a vehicle that is not registered for the owner fails at the IVehicleProfile check, does not reserve a slot and does not store a booking. |

**Test Data**

- Input: R1 with vehicleId=V2 instead of V1. All other fields valid (TS1, 2027-01-20, OIL_CHANGE, notes "Oil and filter change"). Submitted through the portal after logging in as A1.
- Stored data at start: the IVehicleProfile stub has no vehicle V2 for O1 and returns NOT_FOUND; booking count for 2027-01-20 is 0.
- Stubs: IScheduling and ICustomerCommunication as ST-01 and available; they must not be called.
- Expected output: BookingResult with success=false and errorCode VEHICLE_NOT_FOUND. The portal shows the vehicle-not-found error. No slot is reserved and no booking exists.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare a fresh test database with advisor A1; configure the IVehicleProfile stub so (O1, V2) returns NOT_FOUND. Clear the stub logs and record the count. | Setup ready. Count is 0. Stub logs are empty. |
| 2 | Log in as A1 and submit the request with vehicleId V2. | validateCreate passes (the request structure is valid). The portal sends one createBooking request. |
| 3 | Read the IVehicleProfile stub log. | getVehicle(O1, V2) is called once. The stub returns NOT_FOUND. |
| 4 | Read the portal result. | The portal shows an error with errorCode VEHICLE_NOT_FOUND and no bookingId. No success message is displayed. |
| 5 | Read the IScheduling and ICustomerCommunication stub logs. | checkAvailability, reserveSlot, releaseSlot and sendBookingConfirmation were not called. No slot was held. |
| 6 | Read the booking repository and the daily schedule for 2027-01-20. | Count is still 0. The schedule is unchanged. The "No booking created" failure end is reached. |

### ST-04  Unavailable slot, customer accepts an alternative slot and the booking succeeds

| Item | Details |
|---|---|
| Test case ID | ST-04 |
| Priority / type | High · Activity alternative-slot loop / sequence alt [slot unavailable] then success |
| Traceability | Activity: [details valid] → Check slot availability → [not available] → Show alternative slots → AvailableSlots → Offer alternative slots to customer → [accepted] → Select alternative slot → [alternative selected] loop back to Check slot availability → [available] → Reserve slot → [reserved] → the success path of ST-01 to the success end. Sequence: createBooking page 2 alt [slot unavailable] m2–m5 returns failure(SLOT_UNAVAILABLE); the portal then shows alternatives from IScheduling.getAvailability; the second createBooking for TS4 follows the page 1 success path. Requirements: FR-SA-1, FR-SA-3, FR-SA-4. |
| Objective | Check that an unavailable requested slot creates no booking, that the portal offers the available slots, and that an accepted alternative slot is checked, reserved and booked successfully. |

**Test Data**

- Input: first submission is R1 (TS1). After the customer accepts the alternative, the second submission is R1 with timeSlot TS4 (09:00–10:00). All other fields unchanged.
- Stored data at start: no booking for 2027-01-20.
- Stubs: IScheduling checkAvailability(..., TS1)=false; checkAvailability(..., TS4)=true; getAvailability(OIL_CHANGE, 2027-01-20) returns TS4 09:00–10:00 available, TS1 10:00–11:00 unavailable, TS2 11:00–12:00 available; reserveSlot for TS4 returns "SLOT-2027-01-20-0900"; reserveSlot must not be called for TS1. ICustomerCommunication returns delivered=true.
- Expected output: first attempt fails with SLOT_UNAVAILABLE. The portal displays the alternatives. The second attempt with TS4 succeeds and stores one CONFIRMED booking for 09:00–10:00.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and configure the IScheduling stub as above. Clear the stub logs and record the count. | Setup ready. Count is 0. |
| 2 | Log in as A1 and submit R1. | checkAvailability(OIL_CHANGE, 2027-01-20, TS1) is called and returns false. reserveSlot is not called. |
| 3 | Read the portal result. | An error with errorCode SLOT_UNAVAILABLE is shown. No bookingId, no success message and no confirmation. Repository count is still 0. |
| 4 | Read the portal's alternative-slot list (from getAvailability). | The list matches the stub: TS4 09:00–10:00 and TS2 11:00–12:00 are offered; TS1 is shown as unavailable and cannot be selected. |
| 5 | The customer accepts TS4. The advisor selects TS4 and submits the request again with the same fields. | The portal sends a new createBooking request with timeSlot TS4 (activity [alternative selected] loop). |
| 6 | Read the stub call log. | checkAvailability is called again for TS4 and returns true. reserveSlot(V1, OIL_CHANGE, 2027-01-20, TS4) is called once and returns SLOT-2027-01-20-0900. reserveSlot was never called with TS1. |
| 7 | Read the portal result and the booking repository. | The booking is confirmed with timeSlot 09:00–10:00. The repository holds exactly one booking for 2027-01-20: R1 with TS4, status CONFIRMED, slotReference SLOT-2027-01-20-0900. |
| 8 | Read the ICustomerCommunication stub log and the daily schedule. | sendBookingConfirmation is called once with the alternative slot 09:00–10:00. The schedule lists one CONFIRMED appointment at 09:00–10:00. The success final state is reached. |

### ST-05  Unavailable slot and the customer declines the alternative slots

| Item | Details |
|---|---|
| Test case ID | ST-05 |
| Priority / type | Medium · Activity failure path / "No booking created" failure end |
| Traceability | Activity: [details valid] → Check slot availability → [not available] → Show alternative slots → AvailableSlots → Offer alternative slots to customer → [declined] → "No booking created" → failure end. Sequence: createBooking page 2 alt [slot unavailable] m2–m5 returns failure(SLOT_UNAVAILABLE); no further createBooking call is made. Requirements: FR-SA-1, FR-SA-4. |
| Objective | Check that when the requested slot is unavailable and the customer declines the alternatives, no booking, no reservation and no confirmation message are produced. |

**Test Data**

- Input: R1 (TS1); the customer declines every alternative offered; the advisor does not submit another request and closes the create-booking page.
- Stored data at start: no booking for 2027-01-20.
- Stubs: as ST-04 (TS1 unavailable; TS4 and TS2 available); reserveSlot must not be called.
- Expected output: errorCode SLOT_UNAVAILABLE is shown, then the alternatives are shown, and the flow ends with no booking.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and stubs as in ST-04. Clear the stub logs and record the count. | Setup ready. Count is 0. |
| 2 | Log in as A1 and submit R1. | checkAvailability returns false for TS1. reserveSlot is not called. The portal shows error SLOT_UNAVAILABLE. |
| 3 | Read the alternative-slot list shown by the portal. | The alternatives TS4 09:00–10:00 and TS2 11:00–12:00 are offered, matching getAvailability. |
| 4 | The customer declines the alternatives. The advisor ends the conversation and closes the page without submitting another request. | The flow takes the [declined] branch to the "No booking created" failure end. The portal shows no confirmation. |
| 5 | Read the stub logs. | reserveSlot, releaseSlot and sendBookingConfirmation were never called. |
| 6 | Read the booking repository and the daily schedule for 2027-01-20. | Count is still 0. The schedule is unchanged. |
| 7 | Log in again / open a new create-booking page as A1. | The session is still valid and the portal is ready for a new request. No error or partial state was left behind. |

### ST-06  Reservation is rejected and the retry on an alternative slot succeeds

| Item | Details |
|---|---|
| Test case ID | ST-06 |
| Priority / type | Medium · Activity reservation-rejected path / sequence alt [reservation rejected] |
| Traceability | Activity: [details valid] → Check slot availability → [available] → Reserve slot → Reservation confirmed? → [reservation rejected] → Show alternative slots → AvailableSlots → Offer alternative slots to customer → [accepted] → Select alternative slot → [alternative selected] loop → [available] → Reserve slot → [reserved] → the success path of ST-01 to the success end. Sequence: createBooking page 2 alt [reservation rejected] m2–m6, reserveSlot returns a rejected reference, return failure(RESERVATION_FAILED); the retry with TS4 follows the page 1 success path. Requirements: FR-SA-1, FR-SA-3, FR-SA-4. |
| Objective | Check that a rejected reservation leaves no booking and no held slot, returns RESERVATION_FAILED, and that a retry on a different available slot succeeds when the reservation is confirmed. |

**Test Data**

- Input: first submission R1 (TS1); after alternatives are offered and accepted, the second submission is R1 with timeSlot TS4 (09:00–10:00).
- Stored data at start: no booking for 2027-01-20.
- Stubs: IScheduling checkAvailability(..., TS1)=true; reserveSlot(..., TS1) returns a rejected reservation (empty slotReference); getAvailability lists TS1, TS4 and TS2 as available; reserveSlot(..., TS4) returns "SLOT-2027-01-20-0900"; ICustomerCommunication returns delivered=true.
- Expected output: first attempt fails with RESERVATION_FAILED and no booking. The second attempt stores one CONFIRMED booking for TS4 with slotReference SLOT-2027-01-20-0900.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and configure the IScheduling stub as above. Clear the stub logs and record the count. | Setup ready. Count is 0. |
| 2 | Log in as A1 and submit R1. | checkAvailability is called for TS1 and returns true. reserveSlot(V1, OIL_CHANGE, 2027-01-20, TS1) is called once and returns the rejected reference. |
| 3 | Read the portal result. | An error with errorCode RESERVATION_FAILED is shown. No confirmation, no bookingId. The booking count is still 0, and no slot was recorded as reserved by the rejected call. |
| 4 | Read the alternative-slot list from getAvailability. | TS4 09:00–10:00, TS1 10:00–11:00 and TS2 11:00–12:00 are listed as available, matching the stub; the rejected reservation did not block TS1. |
| 5 | The customer accepts TS4. The advisor selects TS4 and submits the request again with the same fields. | A second createBooking request is sent with timeSlot TS4. |
| 6 | Read the stub call log after the second submission. | checkAvailability(TS4) returns true. reserveSlot(..., TS4) is called once and returns SLOT-2027-01-20-0900. The stub log contains exactly one confirmed reservation, for TS4. |
| 7 | Read the portal result and the booking repository. | The booking is confirmed at 09:00–10:00. Exactly one booking for 2027-01-20 exists: R1 with TS4, status CONFIRMED, slotReference SLOT-2027-01-20-0900. |
| 8 | Read the ICustomerCommunication stub log and the daily schedule. | sendBookingConfirmation is called once with the 09:00–10:00 slot. The schedule lists one CONFIRMED appointment. The success final state is reached. |

### ST-07  Confirmation delivery failure does not cancel the confirmed booking

| Item | Details |
|---|---|
| Test case ID | ST-07 |
| Priority / type | Medium · Sequence opt fragment [delivered = false] |
| Traceability | Activity: the success path through Send booking confirmation (ICustomerCommunication); the simplified activity diagram does not model delivery failure. Sequence: createBooking page 1 m10 sendBookingConfirmation returns delivered=false; opt [delivered = false] m11 log.warn(bookingId, delivery failure); m12 return success BookingResult. Requirements: FR-SA-1, FR-SA-3. |
| Objective | Check that a notification that is not delivered is logged as a warning and that the booking stays CONFIRMED, saved and visible on the schedule, with no cancellation and no second notification attempt. |

**Test Data**

- Input: log in as A1; booking request R1.
- Stored data at start: no booking for 2027-01-20.
- Stubs: IScheduling as ST-01 (slot available, reserveSlot returns SLOT-2027-01-20-1000); ICustomerCommunication sendBookingConfirmation returns delivered=false. The application log of BookingService is captured during the test.
- Expected output: success BookingResult with status CONFIRMED; one warning entry in the log containing the bookingId; no error shown to the advisor; one stored booking.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and stubs; set the ICustomerCommunication stub to return delivered=false. Clear the logs and record the count. | Setup ready. Count is 0. |
| 2 | Log in as A1 and submit R1. | validateCreate passes; getVehicle, checkAvailability and reserveSlot run as in ST-01. The booking is created and saved before the notification is attempted. |
| 3 | Read the ICustomerCommunication stub log. | sendBookingConfirmation is called exactly once with the BookingRecord. The stub returns delivered=false. |
| 4 | Read the application log. | One warning entry is written for the bookingId stating that the confirmation was not delivered. No exception reaches the portal, and no error is returned in the BookingResult. |
| 5 | Read the portal result. | The booking is displayed as confirmed with status CONFIRMED and its bookingId. There is no error page and no "booking failed" message. |
| 6 | Read the booking repository for 2027-01-20. | Exactly one booking exists, status CONFIRMED, slotReference SLOT-2027-01-20-1000, cancellationReason null. |
| 7 | Read the stub logs again and open the daily schedule. | No sendCancellationNotice and no second sendBookingConfirmation were called. The schedule lists the confirmed appointment. The success final state is reached. |

### ST-08  Persistence failure after reservation releases the slot and creates no booking

| Item | Details |
|---|---|
| Test case ID | ST-08 |
| Priority / type | High · Sequence alt [persistence failure] with compensating releaseSlot |
| Traceability | Activity: the success path reaches Create service appointment after [reserved] → SlotReservation; persistence failure is an internal design behaviour and is not a branch of the simplified activity diagram. Sequence: createBooking page 2 alt [persistence failure] m2–m9: save(booking) throws PersistenceException, m8 releaseSlot(slotReference) [best effort], m9 return failure(INTERNAL_ERROR). Requirements: FR-SA-1, FR-SA-4. |
| Objective | Check that when the booking cannot be saved after a slot was reserved, BookingService releases the reserved slot, returns INTERNAL_ERROR, sends no confirmation and stores no booking; and that the released slot can be booked afterwards. |

**Test Data**

- Input: first submission R1 while the booking insert is rejected; after restoring the table, the second submission is the same R1.
- Stored data at start: no booking for 2027-01-20. The test database is set to reject inserts into the booking table for the first attempt (a temporary CHECK constraint is added and later removed); all other tables are normal.
- Stubs: IScheduling as ST-01: checkAvailability(TS1)=true, reserveSlot returns SLOT-2027-01-20-1000, releaseSlot returns true and remembers the released reference; ICustomerCommunication returns delivered=true and must not be called on the first attempt.
- Expected output: first attempt returns failure with errorCode INTERNAL_ERROR; releaseSlot("SLOT-2027-01-20-1000") is called once; count stays 0; no confirmation is sent. The second attempt succeeds with one CONFIRMED booking.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare the test database and stubs; add the temporary constraint that rejects booking inserts. Clear the stub logs and record the count. | Setup ready. Count is 0. Stub logs are empty. |
| 2 | Log in as A1 and submit R1. | validateCreate passes; getVehicle and checkAvailability (true) run; reserveSlot(V1, OIL_CHANGE, 2027-01-20, TS1) is called once and returns SLOT-2027-01-20-1000. The booking is created in memory with status CONFIRMED. |
| 3 | Wait for the save attempt and the portal result. | save(booking) throws a persistence exception. BookingService calls releaseSlot("SLOT-2027-01-20-1000") once and returns failure with errorCode INTERNAL_ERROR. The portal shows an internal error, not a confirmation. |
| 4 | Read the IScheduling stub log. | reserveSlot was called once and releaseSlot was called once with exactly SLOT-2027-01-20-1000. The stub now records the slot as free again. |
| 5 | Read the ICustomerCommunication stub log. | sendBookingConfirmation was not called. |
| 6 | Read the booking repository and the daily schedule for 2027-01-20. | Booking count is still 0. No booking was stored and the schedule is unchanged. |
| 7 | Remove the temporary constraint and submit R1 again from the portal. | The same flow now completes: reserveSlot returns SLOT-2027-01-20-1000, the booking is saved as CONFIRMED, one confirmation is sent, and the repository holds exactly one booking for 2027-01-20. This shows the slot from step 3 was really released. |

## 5. Traceability summary

| Test case | Activity path / decision | Sequence fragment | Main requirement |
|---|---|---|---|
| ST-01 | All success decisions: [details valid], [available], [reserved] → success end | createBooking m1–m12, opt not taken | FR-SA-1, FR-SA-3, FR-SA-4, FR-SA-5 |
| ST-02 | [details invalid] → validation error → [details corrected] loop → success end | page 2 [request invalid]; page 1 success path | FR-SA-1 |
| ST-03 | [details invalid] not correctable → "No booking created" end | page 2 [vehicle not found] | FR-SA-1 |
| ST-04 | [not available] → alternatives → [accepted] → alternative loop → success end | page 2 [slot unavailable]; page 1 success path | FR-SA-1, FR-SA-3, FR-SA-4 |
| ST-05 | [not available] → alternatives → [declined] → "No booking created" end | page 2 [slot unavailable] | FR-SA-1, FR-SA-4 |
| ST-06 | [available] → [reservation rejected] → alternatives → [accepted] → alternative loop → success end | page 2 [reservation rejected]; page 1 success path | FR-SA-1, FR-SA-3, FR-SA-4 |
| ST-07 | Success path, notification step | page 1 opt [delivered = false] m11, m12 | FR-SA-1, FR-SA-3 |
| ST-08 | Success path up to Create service appointment | page 2 [persistence failure] m7–m9 | FR-SA-1, FR-SA-4 |

## Notes

- All tests use synthetic data and a fresh test database; no production data is touched.
- Unit-level coverage of BookingValidator, TimeSlot, Booking, BookingService, BookingRepository, SchedulingClient, CommunicationClient, VehicleDirectoryClient and the DTOs is in UnitTestPlan.md. This plan does not repeat those white-box checks.
- The stubs for IScheduling, ICustomerCommunication and IVehicleProfile must be swapped for the real SchedulingService, CustomerCommunicationService and AutoCare-Owner interfaces in integration testing; the test steps and expected outputs in this plan stay the same.
- The internal error code names follow the ErrorCode enumeration of the class diagram (T03-A).
