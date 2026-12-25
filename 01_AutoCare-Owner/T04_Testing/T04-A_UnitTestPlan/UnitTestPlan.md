# Unit Test Plan

**AutoCare-Owner · AppointmentService (component C) · T04-A**

## 1. Scope and basis

This unit test plan covers the AppointmentService microservice, which is component C in the AutoCare-Owner subsystem architecture. The classes and operations below are taken from ClassDiagram.drawio. The external ServiceDesk scheduling provider is outside our component, so it is replaced by a controlled stub when ScheduleGateway is tested.

The plan follows the unit testing requirements in Week 11 and the marking scheme for T04-A. Every class, every stated operation, every attribute and the main normal, boundary and error conditions are covered. IBooking is an interface and has no executable logic of its own, so its contract is checked and its two operations are tested through AppointmentService.

## 2. Test approach and conventions

The tests are white-box unit tests because they check the fields and state changes inside one class. Each test starts from a known fixture, performs one operation and checks the returned value, the observable state or the raised error. Private fields with no public getter are checked with a small reflection helper in the test code. This is only for checking state; it is not part of the production design.

AppointmentRepository, ScheduleGateway and the other collaborators of AppointmentService are replaced by hand-written fakes or Mockito-style mocks. This keeps each test focused on one unit. JUnit 5 or a similar xUnit tool is enough. For ScheduleGateway, a local stub HTTP server at the configured serviceDeskUrl plays the role of AutoCare-ServiceDesk. No real external service is called.

Error convention used in this plan: bookAppointment throws IllegalArgumentException with message INVALID_APPOINTMENT_REQUEST when the request is null or validate() returns false. If ReservationResult is not confirmed, it throws IllegalStateException with message SLOT_UNAVAILABLE and does not save anything. ScheduleGateway.getBookingOptions throws IllegalStateException with the error code VEHICLE_NOT_FOUND or SCHEDULING_SERVICE_UNAVAILABLE when the provider reports that error. A successful ReservationResult has status CONFIRMED and a non-blank reservationReference. A rejected result has status REJECTED, errorCode SLOT_UNAVAILABLE and a null reservationReference.

## 3. Common test fixtures

Owner O1 = 11111111-1111-4111-8111-111111111111; owner O2 = 44444444-4444-4444-8444-444444444444. Vehicle V1 = 22222222-2222-4222-8222-222222222222; vehicle V2 = 33333333-3333-4333-8333-333333333333. A valid AppointmentRequest uses O1, V1, serviceType = "Oil change", date = 2027-01-15 and time = 10:00. Its validate() result is true.

The full BookingOptions fixture has serviceTypes = ["Oil change", "Brake inspection"], dates = [2027-01-15, 2027-01-16] and times = [09:00, 10:00, 11:00]. The empty options fixture has three empty lists. The successful ReservationResult fixture is {reservationReference = "RES-9001", status = "CONFIRMED", errorCode = null}. The rejected fixture is {reservationReference = null, status = "REJECTED", errorCode = "SLOT_UNAVAILABLE"}.

An Appointment is created by the fixture builder with the eight attributes shown in the class diagram. Unless a test says otherwise, its initial status is CANCELLED, meaning that it has not been confirmed yet. IDs are synthetic and do not refer to real people or vehicles.

### 4.1 IBooking contract (interface)

IBooking has no method body. The contract test checks that AppointmentService implements the interface and keeps the two operation signatures from the class diagram.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-IF-01 | Reflection contract check on IBooking | Test class AppointmentService; IBooking.class in classpath. | Use reflection to check isAssignableFrom and list the methods declared by IBooking. Compare names, parameter types and return types. | IBooking.class.isAssignableFrom(AppointmentService.class) is true. The two operations are getBookingOptions(UUID, UUID): BookingOptions and bookAppointment(AppointmentRequest): AppointmentConfirmation. |

### 4.2 AppointmentService

Inject fake AppointmentRepository and ScheduleGateway objects. The real Appointment and the simple data objects may be used because they have no external I/O.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-SVC-01 | getBookingOptions(...)<br>normal | ownerId=O1, vehicleId=V1. Gateway stub returns the full BookingOptions fixture. Repository fake starts empty. | Call service.getBookingOptions(O1, V1). Inspect the returned object and record calls on the two fakes. Also read the two service fields with reflection. | Returns a BookingOptions object with the same three lists. Gateway getBookingOptions(V1) was called once. Repository had no calls. The fields appointmentRepository and scheduleGateway refer to the injected fakes. |
| UT-SVC-02 | getBookingOptions - empty result boundary | ownerId=O1, vehicleId=V2. Gateway stub returns empty options fixture. | Call getBookingOptions(O1, V2). Check returned object with isEmpty() and inspect gateway calls. | Returns non-null empty BookingOptions. isEmpty() is true. Gateway was called once for V2. No exception. |
| UT-SVC-03 | bookAppointment(...)<br>available slot success | Valid request fixture. Gateway stub reserveSlot returns the successful ReservationResult fixture. Repository fake is empty and records saved objects. | Call bookAppointment(request). Record return value and collaborator calls. Inspect saved Appointment state with reflection or toConfirmation(). | Returns AppointmentConfirmation with status CONFIRMED, non-null appointmentId and the same serviceType/date/time as request. Request.validate() was true. Gateway reserveSlot was called once with the same request. Repository.save was called once. Saved Appointment is CONFIRMED and has reservationReference RES-9001. |
| UT-SVC-04 | bookAppointment - invalid request | Copy of valid request with serviceType="   ". Gateway stub is ready to confirm. Repository fake empty. | Call bookAppointment(request). Catch the exception. Check gateway and repository call logs. | Throws IllegalArgumentException with message INVALID_APPOINTMENT_REQUEST. Gateway.reserveSlot is never called. Repository.save is never called. No appointment object is returned. |
| UT-SVC-05 | bookAppointment - null request boundary | request = null. | Call bookAppointment(null). Catch the exception and inspect collaborator logs. | Throws IllegalArgumentException with message INVALID_APPOINTMENT_REQUEST. No collaborator is called. No saved appointment. |
| UT-SVC-06 | bookAppointment - slot unavailable | Valid request fixture. Gateway stub returns rejected ReservationResult: status REJECTED, errorCode SLOT_UNAVAILABLE, no reference. Repository fake empty. | Call bookAppointment(request). Catch the error. Check gateway was asked to reserve and check repository calls. | Throws IllegalStateException with message SLOT_UNAVAILABLE. No AppointmentConfirmation is returned. Repository.save is never called. Repository remains empty. |

### 4.3 AppointmentRepository

Use fresh repository instances. Fixtures A1 and A2 belong to O1, and A3 belongs to O2. Their appointmentIds are A-ID-1, A-ID-2 and A-ID-3. These are test UUIDs.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-REP-01 | save(appointment) - new record | Empty repository. Appointment A1 with id A-ID-1 and owner O1. | Call save(A1). Check returned object, then call findById(A-ID-1). Read the private appointments map size with reflection. | Returned reference is A1. findById returns Optional containing the same A1. The map has one entry. |
| UT-REP-02 | save - update existing record | Repository already contains A1. Build A1b with the same id A-ID-1 and owner O1 but serviceType="Brake inspection" and status CONFIRMED. | Call save(A1b). Check returned value and query by id and owner. Check map size. | Returns A1b. findById returns A1b, not the old object. findByOwner(O1) has one record with the new service type. Map size stays 1. |
| UT-REP-03 | save - null argument error | Empty repository; appointment=null. | Call save(null). Catch the exception. Check repository size. | Throws IllegalArgumentException. No entry is added. Repository size remains 0. |
| UT-REP-04 | findById - existing id | Repository preloaded with A1 and A2. | Call findById(A-ID-1). | Returns Optional containing A1. |
| UT-REP-05 | findById - missing id | Repository preloaded with A1 only. Use a random UUID that is not stored. | Call findById(unknownId). | Returns Optional.empty(), not null. |
| UT-REP-06 | findById - null id boundary | Repository preloaded with A1. | Call findById(null). | Returns Optional.empty(). No exception and no change to stored records. |
| UT-REP-07 | findByOwner - several records for one owner | Repository contains A1 (O1), A2 (O1), A3 (O2). | Call findByOwner(O1). Compare returned set with expected ids. | Returns exactly A1 and A2. A3 is not included. List size is 2. |
| UT-REP-08 | findByOwner - owner has no records | Repository contains A1 only (owner O1). Use O2 with no saved appointments. | Call findByOwner(O2). | Returns an empty list, not null. |
| UT-REP-09 | findByOwner - null owner boundary | Repository contains A1. | Call findByOwner(null). | Returns an empty list. Stored records are unchanged. |

### 4.4 Appointment

The fixture builder sets appointmentId=A-ID-9, ownerId=O1, vehicleId=V1, serviceType="Oil change", date=2027-01-15, time=10:00, reservationReference="RES-9001" and the stated initial status. Private fields are read with reflection only for checking.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-APT-01 | Initial attribute state (all eight attributes) | Create Appointment APT with the fixture values above and initial status CANCELLED. | Read the eight private fields with reflection. Call isConfirmed(). | Fields equal appointmentId A-ID-9, ownerId O1, vehicleId V1, serviceType Oil change, date 2027-01-15, time 10:00, status CANCELLED, reservationReference RES-9001. isConfirmed() is false. |
| UT-APT-02 | confirm() - from CANCELLED | APT starts with status CANCELLED. | Call confirm(). Check isConfirmed() and read status and all other fields again. | isConfirmed() is true and status is CONFIRMED. The other seven fields are unchanged. |
| UT-APT-03 | confirm() - already CONFIRMED boundary | Fixture starts with status CONFIRMED. | Call confirm() a second time. Check state. | Status stays CONFIRMED. isConfirmed() remains true. No other field changes. |
| UT-APT-04 | cancel() - from CONFIRMED | Fixture starts with status CONFIRMED. | Call cancel(). Check isConfirmed(), status and other fields. | isConfirmed() is false and status is CANCELLED. Other seven fields are unchanged. |
| UT-APT-05 | cancel() - already CANCELLED boundary | Fixture starts with status CANCELLED. | Call cancel(). Check state. | Status stays CANCELLED. isConfirmed() remains false. No other field changes. |
| UT-APT-06 | toConfirmation() - confirmed appointment | Fixture starts with status CONFIRMED and all fields above. | Call toConfirmation(). Inspect the returned AppointmentConfirmation. | Returns non-null confirmation. appointmentId, serviceType, date and time equal APT fields. status is CONFIRMED. confirmation.isConfirmed() is true. |
| UT-APT-07 | toConfirmation() - cancelled appointment | Fixture starts with status CANCELLED. | Call toConfirmation(). Inspect returned object. | Returns non-null confirmation with same id, serviceType, date and time. status is CANCELLED and isConfirmed() is false. |

### 4.5 AppointmentStatus

Enumeration literals from the class diagram are CONFIRMED and CANCELLED.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-ENUM-01 | values() and valueOf() - valid literals | No special setup; AppointmentStatus enum loaded. | Call values(); check length and names. Call valueOf for each literal name. | values() has exactly two constants in order CONFIRMED, CANCELLED. valueOf("CONFIRMED") and valueOf("CANCELLED") return the matching constants. |
| UT-ENUM-02 | valueOf() - invalid literal error | No special setup. | Call AppointmentStatus.valueOf("PENDING"). Catch the exception. | Throws IllegalArgumentException. No third status value is accepted. |

### 4.6 AppointmentRequest

The fields are public in the class diagram. Start each case from the valid request fixture and change only the stated field. Expected rule: validate() is true only when ownerId and vehicleId are not null, serviceType is not null and not blank after trim, and date and time are not null.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-REQ-01 | validate() - all valid fields | ownerId=O1, vehicleId=V1, serviceType="Oil change", date=2027-01-15, time=10:00. | Call validate(). Read back all five public fields. | Returns true. The five fields still hold exactly the supplied values; validation does not modify the request. |
| UT-REQ-02 | validate() - missing ownerId | ownerId=null; other four fields valid. | Call validate(). | Returns false. |
| UT-REQ-03 | validate() - missing vehicleId | vehicleId=null; other fields valid. | Call validate(). | Returns false. |
| UT-REQ-04 | validate() - null serviceType | serviceType=null; other fields valid. | Call validate(). | Returns false. |
| UT-REQ-05 | validate() - empty serviceType boundary | serviceType=""; other fields valid. | Call validate(). | Returns false. |
| UT-REQ-06 | validate() - whitespace-only serviceType boundary | serviceType="   "; other fields valid. | Call validate(). | Returns false because the trimmed service type is empty. |
| UT-REQ-07 | validate() - missing date | date=null; other fields valid. | Call validate(). | Returns false. |
| UT-REQ-08 | validate() - missing time | time=null; other fields valid. | Call validate(). | Returns false. |
| UT-REQ-09 | validate() - all fields null boundary | All five fields null. | Call validate(). | Returns false. No NullPointerException escapes. |

### 4.7 BookingOptions

The three list fields are public in the class diagram. Expected rule: isEmpty() is true only when all three lists are empty. hasServiceType(x) returns true only if x is not null and equals an entry in serviceTypes.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-OPT-01 | isEmpty() - all lists empty boundary | options with serviceTypes=[], dates=[], times=[]. | Call isEmpty(). | Returns true. |
| UT-OPT-02 | isEmpty() - only service types present | serviceTypes=["Oil change"], dates=[], times=[]. | Call isEmpty(). | Returns false. |
| UT-OPT-03 | isEmpty() - only dates present | serviceTypes=[], dates=[2027-01-15], times=[]. | Call isEmpty(). | Returns false. |
| UT-OPT-04 | isEmpty() - only times present | serviceTypes=[], dates=[], times=[10:00]. | Call isEmpty(). | Returns false. |
| UT-OPT-05 | isEmpty() - full result and public attributes | Use full BookingOptions fixture. | Read the three list attributes and call isEmpty(). | Lists equal the fixture values and their sizes are 2, 2 and 3. isEmpty() returns false. |
| UT-OPT-06 | hasServiceType() - present | Full fixture; serviceTypes contains "Oil change". | Call hasServiceType("Oil change"). | Returns true. |
| UT-OPT-07 | hasServiceType() - absent | Full fixture; type is not offered. | Call hasServiceType("Brake inspection"). | Returns false. |
| UT-OPT-08 | hasServiceType() - different letter case boundary | Full fixture contains "Oil change" with capital O. | Call hasServiceType("oil change"). | Returns false because matching is case-sensitive. |
| UT-OPT-09 | hasServiceType() - null argument boundary | Full fixture. | Call hasServiceType(null). | Returns false. No NullPointerException escapes. |
| UT-OPT-10 | hasServiceType() - empty string boundary | Full fixture. | Call hasServiceType(""). | Returns false. |

### 4.8 AppointmentConfirmation

Set the five public fields directly to controlled fixture values. Expected rule: isConfirmed() is true only when status is the enum constant AppointmentStatus.CONFIRMED.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-CONF-01 | isConfirmed() - confirmed | appointmentId=A-ID-9, serviceType="Oil change", date=2027-01-15, time=10:00, status=CONFIRMED. | Call isConfirmed(). Read back all five public fields. | Returns true. All five field values are unchanged and equal the fixture. |
| UT-CONF-02 | isConfirmed() - cancelled | Same fields but status=CANCELLED. | Call isConfirmed(). | Returns false. |
| UT-CONF-03 | isConfirmed() - null status boundary | Same fields but status=null. | Call isConfirmed(). | Returns false. No NullPointerException. |

### 4.9 ScheduleGateway

serviceDeskUrl is configured to a local stub HTTP endpoint. The stub records each request and returns controlled responses. This is the only unit with an external-style call; no real ServiceDesk or network service is used.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-GW-01 | getBookingOptions(...)<br>normal | serviceDeskUrl points to local stub. vehicleId=V1. Stub replies with full BookingOptions fixture. | Build gateway with stub URL. Call getBookingOptions(V1). Check returned lists and stub request log. Read private serviceDeskUrl with reflection. | Returned BookingOptions contains the stub values. Stub received one availability request for V1. serviceDeskUrl equals the local stub URL. |
| UT-GW-02 | getBookingOptions(...)<br>empty options boundary | vehicleId=V1. Stub returns three empty lists. | Call getBookingOptions(V1). Call isEmpty() on result. | Returns non-null empty BookingOptions. isEmpty() is true. |
| UT-GW-03 | getBookingOptions - vehicle not found error | vehicleId=V2 (not registered in stub dataset). Stub replies with error code VEHICLE_NOT_FOUND. | Call getBookingOptions(V2). Catch the exception. | Throws IllegalStateException with message VEHICLE_NOT_FOUND. No options object is returned. |
| UT-GW-04 | getBookingOptions - provider unavailable error | vehicleId=V1. Stub is stopped or configured to return HTTP 503 / timeout. | Call getBookingOptions(V1). Catch the exception. | Throws IllegalStateException with message SCHEDULING_SERVICE_UNAVAILABLE. |
| UT-GW-05 | reserveSlot(request) - confirmed | Valid AppointmentRequest fixture. Stub replies with successful ReservationResult fixture. | Call reserveSlot(request). Inspect returned ReservationResult and stub log. | Returns non-null result with status CONFIRMED, reservationReference RES-9001, errorCode null and isConfirmed() true. Stub saw one reserve request with matching serviceType/date/time. |
| UT-GW-06 | reserveSlot(request) - unavailable | Valid AppointmentRequest fixture. Stub replies status REJECTED, errorCode SLOT_UNAVAILABLE, no reference. | Call reserveSlot(request). Inspect returned result. | Returns result with status REJECTED and errorCode SLOT_UNAVAILABLE. reservationReference is null. isConfirmed() is false. |
| UT-GW-07 | reserveSlot - null request error boundary | request=null. Stub is running and records nothing. | Call reserveSlot(null). Catch the exception. Check stub log. | Throws IllegalArgumentException with message INVALID_APPOINTMENT_REQUEST. Stub receives no reserve request. |

### 4.10 ReservationResult

The three fields are public in the class diagram. Expected rule: isConfirmed() returns true only when status is exactly the upper-case string CONFIRMED.

| ID | Method under test | Test data and setup | Steps / checks | Expected result |
|---|---|---|---|---|
| UT-RES-01 | isConfirmed() - confirmed | reservationReference="RES-9001", status="CONFIRMED", errorCode=null. | Call isConfirmed(). Read back the three public fields. | Returns true. Field values are unchanged. |
| UT-RES-02 | isConfirmed() - rejected | reservationReference=null, status="REJECTED", errorCode="SLOT_UNAVAILABLE". | Call isConfirmed(). Read back fields. | Returns false. errorCode is SLOT_UNAVAILABLE and reference is null. |
| UT-RES-03 | isConfirmed() - null status boundary | status=null, other fields as rejected fixture. | Call isConfirmed(). | Returns false. No NullPointerException. |
| UT-RES-04 | isConfirmed() - lower-case status boundary | status="confirmed", reservationReference="RES-9001", errorCode=null. | Call isConfirmed(). | Returns false because the method expects the exact enum-like string CONFIRMED. |
| UT-RES-05 | isConfirmed() - trailing space boundary | status="CONFIRMED ", reservationReference="RES-9001", errorCode=null. | Call isConfirmed(). | Returns false. The trailing space makes the status invalid. |

## 5. Coverage checklist

This table is the link back to the class diagram. Every class, operation, attribute and enumeration literal shown there is listed below with at least one planned test.

| Class / type | Elements in the class diagram | Covered by |
|---|---|---|
| IBooking | Methods: getBookingOptions, bookAppointment; no attributes. | UT-IF-01 checks the contract; behaviour is covered through UT-SVC-01 to UT-SVC-06. |
| AppointmentService | Attributes: appointmentRepository, scheduleGateway. Methods: getBookingOptions, bookAppointment. | Attributes and getBookingOptions: UT-SVC-01, UT-SVC-02. bookAppointment normal and error paths: UT-SVC-03 to UT-SVC-06. |
| AppointmentRepository | Attribute: appointments. Methods: save, findById, findByOwner. | appointments and save: UT-REP-01 to UT-REP-03. findById: UT-REP-04 to UT-REP-06. findByOwner: UT-REP-07 to UT-REP-09. |
| Appointment | Attributes: appointmentId, ownerId, vehicleId, serviceType, date, time, status, reservationReference. Methods: confirm, cancel, isConfirmed, toConfirmation. | All attributes: UT-APT-01 and state rechecks in UT-APT-02 to UT-APT-05. confirm: UT-APT-02, UT-APT-03. cancel: UT-APT-04, UT-APT-05. isConfirmed: UT-APT-01 to UT-APT-05. toConfirmation: UT-APT-06, UT-APT-07. |
| AppointmentStatus | Literals: CONFIRMED, CANCELLED. | UT-ENUM-01 checks both literals and valueOf. UT-ENUM-02 checks the invalid-name error. |
| AppointmentRequest | Attributes: ownerId, vehicleId, serviceType, date, time. Method: validate. | All attributes are set and read in UT-REQ-01. Each mandatory field is made null or blank in UT-REQ-02 to UT-REQ-09. Only UT-REQ-01 should return true. |
| BookingOptions | Attributes: serviceTypes, dates, times. Methods: isEmpty, hasServiceType. | Attributes and isEmpty: UT-OPT-01 to UT-OPT-05. hasServiceType true, false, null and empty-string cases: UT-OPT-06 to UT-OPT-10. |
| AppointmentConfirmation | Attributes: appointmentId, serviceType, date, time, status. Method: isConfirmed. | All fields are set and checked in UT-CONF-01. isConfirmed true, false and null-status cases: UT-CONF-01 to UT-CONF-03. |
| ScheduleGateway | Attribute: serviceDeskUrl. Methods: getBookingOptions, reserveSlot. | serviceDeskUrl: UT-GW-01. getBookingOptions normal, empty and two provider errors: UT-GW-01 to UT-GW-04. reserveSlot confirmed, unavailable and null request: UT-GW-05 to UT-GW-07. |
| ReservationResult | Attributes: reservationReference, status, errorCode. Method: isConfirmed. | All fields: UT-RES-01 and UT-RES-02. isConfirmed true, rejected, null, lower-case and trailing-space cases: UT-RES-01 to UT-RES-05. |

## 6. Entry, exit and execution records

Entry criteria: the classes are compiled, the test doubles implement the same interfaces as the real collaborators and the local ScheduleGateway stub is running. Each case must start from a fresh fixture.

Exit criteria: all 59 planned cases have been run. All normal and boundary cases pass. No test may end in an unexpected exception or leave data in another test. A failure is recorded with the test ID, input, expected result, actual result and a pointer to the suspected class or method.

For each execution the tester records Actual result, Pass/Fail and evidence (assertion log or screenshot). For a failed test, a short defect note should say which class, method, input and expected rule were violated. We do not mark a test as passed just because the program did not crash.
