# Interface Specification

**AutoCare-ServiceDesk · T02-B**

This document describes the interfaces shown in `SubsystemArchitecture.drawio`. For each operation it lists the request parameters, the possible responses and what the operation is expected to do. Operation names and parameters are consistent with the class diagram and sequence diagrams for BookingService (T03). Interfaces supplied by other subsystems are drafts for discussion and will be confirmed with the owning team members.

## 1. Internal provided interfaces

### IAuthentication

| Field | Description |
|---|---|
| Interface Name | IAuthentication |
| Provider | AccessService |
| Consumer | ServiceDeskPortal |
| Category | Internal provided interface |
| Related requirements | Covers FR-SA-5. |

#### Operation: `login`

- **Request parameters:** email: String, password: String
- **Response:** Success: session: AuthSession { advisorId: UUID, accessToken: String, expiresAt: DateTime }.<br>Failure: errorCode INVALID_CREDENTIALS.
- **Function:** Check the advisor's email and password. If they match, create a session token and return it with the advisorId. Otherwise return INVALID_CREDENTIALS and create no session.

#### Operation: `logout`

- **Request parameters:** accessToken: String
- **Response:** Success: status: LOGGED_OUT.<br>Failure: errorCode INVALID_SESSION.
- **Function:** End the session for this accessToken. The token is no longer accepted for protected operations afterwards.

#### Operation: `validateSession`

- **Request parameters:** accessToken: String
- **Response:** Success: session: AdvisorSession { advisorId: UUID, valid: Boolean }.<br>Failure: errorCode INVALID_SESSION.
- **Function:** Confirm that the token belongs to an open session and has not expired. The other ServiceDesk services call this check before protected operations.

### IBookingManagement

| Field | Description |
|---|---|
| Interface Name | IBookingManagement |
| Provider | BookingService |
| Consumer | ServiceDeskPortal |
| Category | Internal provided interface |
| Related requirements | Covers FR-SA-1 for creating, updating and cancelling service appointments. |

#### Operation: `createBooking`

- **Request parameters:** request: BookingRequest { advisorId: UUID, ownerId: UUID, vehicleId: UUID, serviceType: ServiceType, date: LocalDate, timeSlot: TimeSlot, notes: String }
- **Response:** Success: BookingResult { success = true, booking: BookingRecord, errorCode = null }.<br>Failure: BookingResult { success = false, booking = null, errorCode: INVALID_REQUEST | VEHICLE_NOT_FOUND | SLOT_UNAVAILABLE | RESERVATION_FAILED | INTERNAL_ERROR }.
- **Function:** Validate the request (BookingValidator.validateCreate), confirm the vehicle through IVehicleProfile, check the slot through IScheduling.checkAvailability and reserve it through IScheduling.reserveSlot. If the reservation succeeds, create the Booking with status CONFIRMED, save it in the BookingRepository, build a BookingRecord and send a confirmation through ICustomerCommunication. If saving fails after a reservation, release the reserved slot and return INTERNAL_ERROR. A notification failure is logged but does not cancel the booking.

#### Operation: `updateBooking`

- **Request parameters:** bookingId: UUID, changes: BookingUpdate { date: LocalDate, timeSlot: TimeSlot, serviceType: ServiceType, notes: String }
- **Response:** Success: BookingResult { success = true, booking: BookingRecord }.<br>Failure: errorCode BOOKING_NOT_FOUND | BOOKING_NOT_CANCELLABLE | INVALID_REQUEST | SLOT_UNAVAILABLE | RESERVATION_FAILED | INTERNAL_ERROR.
- **Function:** Find the booking. The booking can only be changed while it is still active (Booking.isCancellable()). Validate the update (BookingValidator.validateUpdate). If the change does not move the slot (changes.changesSlot() is false), update the details, save and send a reschedule notice. If the change moves the slot, check and reserve the new slot, reschedule the booking, save it, release the previous slot on a best-effort basis and send a reschedule notice. If the new slot cannot be reserved, keep the old slot and return the matching error.

#### Operation: `cancelBooking`

- **Request parameters:** bookingId: UUID, reason: String
- **Response:** Success: BookingResult { success = true, booking: BookingRecord }.<br>Failure: errorCode BOOKING_NOT_FOUND | BOOKING_NOT_CANCELLABLE | INTERNAL_ERROR.
- **Function:** Find the booking and validate that it can be cancelled (BookingValidator.validateCancel). Cancel it with the reason, save it, release the slot on a best-effort basis, build the record and send a cancellation notice. If releasing the slot fails, the cancellation is still successful and a warning is logged.

#### Operation: `getBooking`

- **Request parameters:** bookingId: UUID
- **Response:** Success: BookingResult { success = true, booking: BookingRecord }.<br>Failure: errorCode BOOKING_NOT_FOUND.
- **Function:** Find the booking by id and return it as a BookingRecord in a successful BookingResult, or BOOKING_NOT_FOUND when it does not exist.

#### Operation: `listBookings`

- **Request parameters:** date: LocalDate
- **Response:** Success: records: List<BookingRecord>.<br>Failure: errorCode INVALID_REQUEST (date is null).
- **Function:** Return all bookings stored for the given date as BookingRecord objects so the portal can display the advisor's list for that day.

### IScheduling

| Field | Description |
|---|---|
| Interface Name | IScheduling |
| Provider | SchedulingService |
| Consumer | ServiceDeskPortal, BookingService |
| Category | Internal provided interface |
| Related requirements | Covers FR-SA-4 and supports FR-SA-1. |

#### Operation: `checkAvailability`

- **Request parameters:** serviceType: ServiceType, date: LocalDate, timeSlot: TimeSlot
- **Response:** Success: available: boolean.<br>Failure: errorCode INVALID_REQUEST.
- **Function:** Return true only when the slot can currently be booked for this service type. The check reads the slot data kept by SchedulingService.

#### Operation: `getAvailability`

- **Request parameters:** serviceType: ServiceType, date: LocalDate
- **Response:** Success: slots: List<ServiceSlot> { date: LocalDate, startTime: LocalTime, endTime: LocalTime, available: Boolean }.<br>Failure: errorCode INVALID_REQUEST.
- **Function:** Return the slots of the day with their availability. ServiceDeskPortal uses it to show alternative slots to the customer when the requested slot is not available.

#### Operation: `reserveSlot`

- **Request parameters:** vehicleId: UUID, serviceType: ServiceType, date: LocalDate, timeSlot: TimeSlot
- **Response:** Success: slotReference: String (reservation confirmed).<br>Failure: errorCode SLOT_UNAVAILABLE (an empty slotReference, or an exception that the BookingService adapter maps to RESERVATION_FAILED).
- **Function:** Try to reserve the slot. If the slot is free, mark it reserved and return a unique slotReference. Otherwise return SLOT_UNAVAILABLE. Two reservations for the same slot must not both succeed.

#### Operation: `releaseSlot`

- **Request parameters:** slotReference: String
- **Response:** Success: released: boolean (true when the slot is free again).<br>Failure: errorCode RESERVATION_NOT_FOUND.
- **Function:** Release a slot that was reserved earlier so that it becomes bookable again. BookingService calls this on cancellation and as a compensating action when saving fails after a reservation.

### ICustomerCommunication

| Field | Description |
|---|---|
| Interface Name | ICustomerCommunication |
| Provider | CustomerCommunicationService |
| Consumer | ServiceDeskPortal, BookingService |
| Category | Internal provided interface |
| Related requirements | Covers FR-SA-3. |

#### Operation: `sendBookingConfirmation`

- **Request parameters:** record: BookingRecord
- **Response:** Success: delivered: boolean (true when the notification was accepted for delivery).<br>Failure: throws CommunicationException when the notification provider cannot be reached.
- **Function:** Build the confirmation message from the booking record (bookingId, customer, serviceType, date, timeSlot) and send it to the vehicle owner through ICustomerNotification.

#### Operation: `sendRescheduleNotice`

- **Request parameters:** record: BookingRecord
- **Response:** Success: delivered: boolean.<br>Failure: throws CommunicationException.
- **Function:** Send the owner a notice that the booking was changed, with the new service type, date and time slot.

#### Operation: `sendCancellationNotice`

- **Request parameters:** record: BookingRecord, reason: String
- **Response:** Success: delivered: boolean.<br>Failure: throws CommunicationException.
- **Function:** Send the owner a notice that the booking was cancelled, including the cancellation reason.

## 2. External required interfaces

### IVehicleProfile

| Field | Description |
|---|---|
| Interface Name | IVehicleProfile |
| Provider | AutoCare-Owner (VehicleService) |
| Consumer | BookingService through VehicleDirectoryClient |
| Category | External required interface (provided by AutoCare-Owner) |
| Related requirements | Supports FR-SA-1 (booking details must refer to a real vehicle of the owner). |

#### Operation: `listVehicles` (published by AutoCare-Owner)

- **Request parameters:** ownerId: UUID
- **Response:** Success: vehicles: List<VehicleDetails> { vehicleId: UUID, registrationNumber: String, make: String, model: String, yearOfManufacture: int }.<br>Failure: errorCode INVALID_OWNER.
- **Function:** Return all vehicles of the owner. VehicleDirectoryClient calls it and selects the entry whose vehicleId matches the request, then maps it to VehicleSummary. AutoCare-Owner's Interface Specification also defines addVehicle, updateVehicle and removeVehicle for the Owner client; ServiceDesk does not use them.

#### Operation: `getVehicle` (requested addition, to be confirmed)

- **Request parameters:** ownerId: UUID, vehicleId: UUID
- **Response:** Success: vehicle: VehicleDetails.<br>Failure: errorCode NOT_FOUND or NOT_OWNED_BY_OWNER.
- **Function:** Look up one vehicle directly. We propose this operation to avoid downloading the full list for every booking; if AutoCare-Owner does not provide it, VehicleDirectoryClient falls back to listVehicles and filters. Either way a vehicle that does not exist or does not belong to the owner is treated as VEHICLE_NOT_FOUND.

### ICustomerNotification

| Field | Description |
|---|---|
| Interface Name | ICustomerNotification |
| Provider | AutoCare-Owner (proposed) |
| Consumer | CustomerCommunicationService |
| Category | External required interface (proposed, to be confirmed with AutoCare-Owner) |
| Related requirements | Covers FR-SA-3. AutoCare-Owner's ServiceStatusService mentions sending status updates to the client, so a notification capability is expected to exist there. |

#### Operation: `sendNotification`

- **Request parameters:** message: NotificationMessage { recipientOwnerId: UUID, bookingId: UUID, channel: EMAIL | APP, subject: String, body: String }
- **Response:** Success: delivery: DeliveryResult { deliveryId: UUID, status: SENT | FAILED }.<br>Failure: throws NotificationException when the provider cannot be reached.
- **Function:** Deliver a message to the vehicle owner using the owner's contact details, which stay inside AutoCare-Owner. ServiceDesk never stores owner contact data. A failed or unreachable delivery is reported to CustomerCommunicationService, which returns false; BookingService logs a warning and keeps the booking unchanged.

### IWorkshopAssignment

| Field | Description |
|---|---|
| Interface Name | IWorkshopAssignment |
| Provider | AutoCare-Workshop (proposed) |
| Consumer | SchedulingService |
| Category | External required interface (proposed, to be confirmed with AutoCare-Workshop) |
| Related requirements | Covers FR-SA-2 and FR-SA-4. |

#### Operation: `checkMechanicAvailability`

- **Request parameters:** serviceType: ServiceType, date: LocalDate, timeSlot: TimeSlot
- **Response:** Success: mechanics: List<MechanicAvailability> { mechanicId: UUID, name: String, available: Boolean }.<br>Failure: errorCode WORKSHOP_UNAVAILABLE.
- **Function:** Return the mechanics of the workshop and whether each one is free for the requested service type and slot. SchedulingService uses it when an advisor assigns a job to a mechanic.

#### Operation: `assignJob`

- **Request parameters:** assignment: WorkAssignment { bookingId: UUID, vehicleId: UUID, serviceType: ServiceType, date: LocalDate, timeSlot: TimeSlot, notes: String }
- **Response:** Success: AssignmentResult { assignmentId: UUID, mechanicId: UUID, status: ASSIGNED }.<br>Failure: errorCode MECHANIC_NOT_AVAILABLE or INVALID_ASSIGNMENT.
- **Function:** Ask the workshop to assign the service job of a booking to an available mechanic. Only a confirmed assignment is shown as assigned on the daily schedule.

#### Operation: `getDailyWorkload`

- **Request parameters:** date: LocalDate
- **Response:** Success: workload: List<MechanicWorkload> { mechanicId: UUID, name: String, assignedJobs: int, capacity: int }.<br>Failure: errorCode WORKSHOP_UNAVAILABLE.
- **Function:** Return the workload of each mechanic for the given day so the advisor can view the daily schedule (UC-8).

## 3. External provided interface (used by AutoCare-Owner)

### IScheduleCoordination

| Field | Description |
|---|---|
| Interface Name | IScheduleCoordination |
| Provider | AutoCare-ServiceDesk (SchedulingService); name proposed by AutoCare-Owner |
| Consumer | AutoCare-Owner AppointmentService |
| Category | External provided interface (agreed name with AutoCare-Owner's Interface Specification draft) |
| Related requirements | Supports FR-SA-4 and FR-VO-3 (online booking by the vehicle owner). |

#### Operation: `getAvailability`

- **Request parameters:** serviceType: String, fromDate: LocalDate, toDate: LocalDate
- **Response:** Success: slots: List<ServiceSlot> { date: LocalDate, time: LocalTime, available: Boolean }.<br>Failure: errorCode SCHEDULING_SERVICE_UNAVAILABLE or INVALID_REQUEST (fromDate after toDate).
- **Function:** Return the available slots for the requested service type between fromDate and toDate. This matches the contract proposed in AutoCare-Owner's Interface Specification, and this interface is implemented by SchedulingService.

#### Operation: `reserveSlot`

- **Request parameters:** request: SlotReservation { requestId: UUID, vehicleId: UUID, serviceType: String, date: LocalDate, time: LocalTime }
- **Response:** Success: reservationReference: String, status: CONFIRMED.<br>Failure: errorCode SLOT_UNAVAILABLE.
- **Function:** Reserve the selected slot for the owner's online booking. Return a reservationReference only when the reservation succeeds; otherwise return SLOT_UNAVAILABLE so that the owner can choose another slot. The reserved slot is recorded as a service appointment in ServiceDesk (UC-9) and shown on the advisor's daily schedule.

## Notes

- Interfaces supplied by other subsystems are drafts. The provider names, operation names, parameters and return values must be checked with the responsible members before integration.
- Operation names and parameters in IBookingManagement, IScheduling and ICustomerCommunication match the class diagram and sequence diagrams for BookingService in T03.
- Failed operations must not be treated as successful: an unconfirmed reservation must not create a CONFIRMED booking, and a failed notification must not change the booking status.
- Error codes returned by BookingService come from the ErrorCode enumeration in the class diagram: INVALID_REQUEST, VEHICLE_NOT_FOUND, SLOT_UNAVAILABLE, RESERVATION_FAILED, BOOKING_NOT_FOUND, BOOKING_NOT_CANCELLABLE and INTERNAL_ERROR.
