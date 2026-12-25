# System Test Plan

**AutoCare-Owner · Use case U: Book Service Appointment · T04-B**

## 1. Purpose and scope

This system test plan checks the AutoCare-Owner subsystem as a whole for one use case: Book Service Appointment. It is the same use case U used for the activity diagram (T01-B). The test cases follow the paths in that activity diagram and the internal messages and guards in the sequence diagram for AppointmentService (T03-B). The main requirement exercised is FR-VO-3: the owner can request available service types, dates and times and book a service appointment.

Unit tests for the individual classes are in the separate unit test plan. Here the tester uses the public owner interface as a normal user would, from login and vehicle selection through to the displayed result. External AutoCare-ServiceDesk is replaced by a controllable stub. No other team's real system is required.

## 2. Test approach and environment

This is black-box scenario testing at system level. The tester does not call private methods. The test does need control of the stored data and of the external scheduling provider, so the test environment contains a fresh test database and a local ServiceDesk stub. The stub can return booking options, a confirmed reservation, a rejected reservation or a service error.

Run the OwnerClient build under test against the test instances of AccountService, VehicleService and AppointmentService, with the local ServiceDesk stub. Use synthetic test data only. The test date 2027-01-15 is after the date of this plan. Dates, IDs, email addresses and passwords are examples for the test database, not production data.

To decide whether a test passes, the visible result and the saved data must both match the path selected in the activity diagram and the guards in the sequence diagram. For error cases, no appointment record may be left behind.

## 3. Shared test data and preconditions

Owner O1 has id 11111111-1111-4111-8111-111111111111, name Test Owner, email owner.one@example.test and password TestPass#123. The account is registered and can log in. O2 with id 44444444-4444-4444-8444-444444444444 is a second owner used only to prepare another person's data if needed.

Vehicle V1 has id 22222222-2222-4222-8222-222222222222, registration TEST-001, make TestMake, model TestModel, year 2022 and belongs to O1. At the start of each test the appointment repository has the stated baseline number of records, normally zero for V1.

Unless a test says otherwise the ServiceDesk stub offers serviceTypes ["Oil change", "Brake inspection"], dates [2027-01-15, 2027-01-16] and times [09:00, 10:00, 11:00]. The chosen valid appointment is serviceType "Oil change", date 2027-01-15, time 10:00 for O1 and V1.

## 4. System test cases

### ST-01  Successful booking when the selected slot is available

| Item | Details |
|---|---|
| Test case ID | ST-01 |
| Priority / type | High · Main success scenario |
| Traceability | Activity: Request appointment booking → Display service types, dates and times → Select service type, date and time → Validate request and check slot availability → [slot available] → Reserve selected slot and create appointment → View appointment confirmation → success end. Sequence: getBookingOptions path then opt taken, validate true, reserveSlot result confirmed, create Appointment, confirm, save, toConfirmation, return confirmation. |
| Objective | Check that a valid owner request for an available slot creates one confirmed appointment and shows the confirmation to the owner. |

**Test Data**

- Input: log in as O1, vehicle V1. Chosen serviceType="Oil change", date=2027-01-15, time=10:00. No missing fields.
- Stored data at start: O1 account exists and is active; V1 belongs to O1; no appointment exists for V1 at 2027-01-15 10:00.
- ServiceDesk stub: options response contains the fixture values above; reserveSlot response is reservationReference="RES-9001", status="CONFIRMED", errorCode=null.
- Expected output: a non-empty option list, then a confirmation with a non-null appointmentId, serviceType Oil change, date 2027-01-15, time 10:00, status CONFIRMED.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare a fresh database with O1 and V1, configure the stub responses above and record the appointment count. | Setup succeeds. Appointment count for O1 is 0. |
| 2 | Open OwnerClient, log in as O1 and open Book Service Appointment for V1. | The booking page is shown for V1. No error message. |
| 3 | Ask the system to display booking options. | Service types Oil change and Brake inspection, dates 2027-01-15 and 2027-01-16, and times 09:00, 10:00, 11:00 are displayed. The list matches the stub, with no extra or missing entries. |
| 4 | Select service type Oil change, date 2027-01-15 and time 10:00, then submit. | The client sends one appointment request with O1, V1 and the chosen values. Validation passes. No INVALID_APPOINTMENT_REQUEST message. |
| 5 | Let the system check and reserve the slot. Check the stub log. | reserveSlot is called once with the chosen service and slot. The provider returns CONFIRMED with reference RES-9001. |
| 6 | Wait for the result page. | The page shows a confirmation. appointmentId is not blank, status is CONFIRMED and the service type, date and time are the same as selected. The success final state is reached. |
| 7 | Read the appointment repository and compare with the count before the test. | Exactly one new appointment exists for O1/V1. Its ownerId, vehicleId, serviceType, date, time, status and reservationReference match the inputs and RES-9001. No second record is created and no error is shown. |

### ST-02  Slot becomes unavailable when the owner submits the appointment

| Item | Details |
|---|---|
| Test case ID | ST-02 |
| Priority / type | High · Activity failure path / sequence alt slot unavailable |
| Traceability | Activity: same path up to Validate request and check slot availability → [slot unavailable] → Build rejection: SLOT_UNAVAILABLE → object failure BookingResult → View unavailable-slot message → failure end. Sequence: opt taken, validate true, reserveSlot returns rejected ReservationResult, nested alt [slot unavailable], return error SLOT_UNAVAILABLE. |
| Objective | Check that an unavailable slot does not create or save a confirmed appointment and that the owner sees the proper unavailable-slot result. |

**Test Data**

- Input: same login and same selected serviceType Oil change, date 2027-01-15, time 10:00 as ST-01. All request fields valid.
- Stored data at start: O1 and V1 exist; V1 has no appointment for this slot. Options may show the slot as available when first displayed. Before the reserve call the stub is set to return reservationReference=null, status="REJECTED", errorCode="SLOT_UNAVAILABLE".
- Expected output: booking is not confirmed. The client shows the unavailable-slot message with error SLOT_UNAVAILABLE. No confirmation number is displayed as a success.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare fresh database for O1 and V1. Configure options response as in ST-01 and reserveSlot response rejected with SLOT_UNAVAILABLE. Record appointment count. | Setup succeeds. Baseline count for O1 is 0. |
| 2 | Log in as O1, select V1 and request booking options. | Options are displayed correctly. The system has not yet created an appointment. |
| 3 | Select Oil change, 2027-01-15, 10:00 and submit the valid request. | The request passes validation and is sent to reserveSlot once. No local validation error is shown. |
| 4 | Wait for the provider result and the system response. | The system receives REJECTED with errorCode SLOT_UNAVAILABLE. It returns error SLOT_UNAVAILABLE rather than an AppointmentConfirmation. |
| 5 | Check the screen contents. | The unavailable-slot message is visible. The page does not show a confirmed appointment or a success reference. The failure final state is reached. |
| 6 | Read repository count and records for V1. Check that no appointment was stored and no success receipt exists. | Count is still 0. No Appointment with status CONFIRMED exists for this request. |

### ST-03  Invalid appointment request is rejected before slot reservation

| Item | Details |
|---|---|
| Test case ID | ST-03 |
| Priority / type | High · Negative path from sequence diagram |
| Traceability | Sequence: opt taken, bookAppointment(request) → AppointmentRequest.validate() returns false → alt [request is invalid] → return error INVALID_APPOINTMENT_REQUEST. Reservation and appointment creation are skipped. This branch is an internal design behaviour; it is not one of the two end paths of the simplified activity diagram. |
| Objective | Check that the subsystem rejects malformed input at validation and does not call ServiceDesk or save an appointment. |

**Test Data**

- Input: ownerId O1, vehicleId V1, date 2027-01-15, time 10:00, but serviceType="   " (blank). The test sends the AppointmentRequest through the public IBooking.bookAppointment operation rather than relying on browser form validation.
- Stored data at start: O1 and V1 exist and belong together. No appointment for V1 at this slot. Stub is running and would confirm if called.
- Expected output: error INVALID_APPOINTMENT_REQUEST is returned or shown to the client. No confirmation. No reservation call.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare fresh database for O1 and V1. Configure the stub to the successful reservation response. Record appointment count and clear the stub call log. | Setup ready. Count is 0. Stub log is empty. |
| 2 | Log in as O1 and open a valid session. Send the malformed AppointmentRequest above through the public booking operation. | Request reaches AppointmentService. AppointmentRequest.validate() runs and returns false. |
| 3 | Observe the system response. | System returns or displays INVALID_APPOINTMENT_REQUEST. It does not return an AppointmentConfirmation with status CONFIRMED. |
| 4 | Inspect the ServiceDesk stub log. | reserveSlot was not called. No slot was held. |
| 5 | Inspect the appointment repository and the UI. | Repository count remains 0. No appointment record is created. UI shows an invalid-request error, not a success page. |

### ST-04  Owner views options and leaves without booking

| Item | Details |
|---|---|
| Test case ID | ST-04 |
| Priority / type | Medium · Optional path (opt not taken) |
| Traceability | Sequence: getBookingOptions path completes and returns options to owner. The opt frame [owner selects a service type, date and time] is not entered, so no bookAppointment message is sent. Activity ends from the user's side after checking availability; no booking is attempted. |
| Objective | Check that simply viewing options does not reserve a slot or change stored data. |

**Test Data**

- Input: log in as O1, choose V1, request booking options, read the displayed values, then close the booking page or choose Back without submitting.
- Stored data at start: O1 and V1 exist; appointment count 0. Stub returns full options list.
- Expected output: option lists are displayed. No reservation request and no appointment confirmation.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare fresh database for O1 and V1. Configure options stub to full fixture. Clear stub call log and record appointment count. | Setup ready. Count is 0. |
| 2 | Log in as O1, choose V1 and request booking options. | The service types, dates and times from the stub are shown. This read does not create an appointment. |
| 3 | Do not select and submit. Close the booking page or press Back. | The system returns to the previous page without an error or success confirmation. |
| 4 | Inspect stub log for reserveSlot and inspect the appointment repository. | reserveSlot was never called. Appointment count is still 0 and no new record exists. The opt frame was skipped correctly. |

### ST-05  Scheduling provider is unavailable when options are requested

| Item | Details |
|---|---|
| Test case ID | ST-05 |
| Priority / type | Medium · Supplementary robustness error from T02 interface specification |
| Traceability | T02 InterfaceSpecification for IBooking.getBookingOptions lists failure SCHEDULING_SERVICE_UNAVAILABLE. This is an external failure case beyond the two end paths of the activity diagram; it protects the same booking entry step. ScheduleGateway.getBookingOptions does not return options and bookAppointment is not called. |
| Objective | Check that an outage of the external scheduling provider is reported clearly and does not leave saved booking data. |

**Test Data**

- Input: log in as O1, choose V1 and request booking options while AutoCare-ServiceDesk stub is unavailable (HTTP 503 or timeout).
- Stored data at start: O1 and V1 exist; appointment count 0. No valid options response is available.
- Expected output: readable error message saying booking options are unavailable now, mapped to SCHEDULING_SERVICE_UNAVAILABLE. No option list, no slot reservation and no appointment.

**Test Process**

| Step | Tester action | Expected output and check |
|---|---|---|
| 1 | Prepare fresh database for O1 and V1. Start with the ServiceDesk stub disabled or returning HTTP 503. Record appointment count. | Setup ready. Provider unavailable. Count is 0. |
| 2 | Log in as O1, choose V1 and ask for booking options. | The system catches the provider failure. It does not show a fake or partial list of options. |
| 3 | Inspect the user-visible error and API response. | The error code is SCHEDULING_SERVICE_UNAVAILABLE and a readable temporary-unavailability message is shown. No success path is entered. |
| 4 | Check stub reservation log and repository. | No reserveSlot call was made. Appointment count remains 0. The user can return to the previous page. |

## 5. Coverage of the use case and design behaviour

Every terminal path in the activity diagram is covered: ST-01 reaches the success final node, ST-02 reaches the failure final node. The object flow of BookingOptions and BookingResult is checked through the displayed values and error message. The request and confirmation data in ST-01 match the activity object nodes.

The sequence diagram guards are also covered. ST-04 covers the opt fragment not being entered. ST-03 covers [request is invalid]. ST-01 covers [request is valid] and [slot available]. ST-02 covers [slot unavailable]. ST-05 adds the documented interface failure SCHEDULING_SERVICE_UNAVAILABLE so the owner is not left with an unclear result when the external service is down.

## 6. Entry and exit criteria

Entry criteria: the Owner subsystem build is deployed in the test environment, O1/V1 can be prepared, the local ServiceDesk stub can be configured and all stub call logs and appointment counts can be read. The database is reset to the stated baseline before every test case.

Exit criteria: ST-01 to ST-05 have all been executed. Every expected UI output and stored-data check in the test process has been recorded. All high priority cases must pass before the use case is accepted. Any failure is logged with the test ID, step number, environment data, actual result and screenshot or log. The team should also rerun the failed case after the fix and keep both results.

For the execution record, the tester fills in Actual result, Pass/Fail and evidence for every step. A partial pass is not a pass: for example, a green confirmation on screen with a missing database record fails ST-01.
