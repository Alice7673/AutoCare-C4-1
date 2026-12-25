# Interface Specification

This document describes the interfaces between the components in `SubsystemArchitecture.drawio`. For each operation, it lists the request parameters, the possible responses and what the operation is expected to do. The aim is to make the interface clear enough to be implemented later and to stay consistent with the component diagram.

### IAccount

| Field | Description |
|---|---|
| Interface Name | IAccount |
| Provider | AccountService |
| Consumer | OwnerClient |
| Category | Internal provided interface |
| Related requirements | Covers FR-VO-1 (owner account details and login credentials) and FR-VO-6. |

#### Operation: `registerOwner`

- **Request parameters:** request: OwnerRegistration { fullName: String, address: String, email: String, phone: String, password: String }
- **Response:** Success: ownerId: UUID, status: REGISTERED.<br>Failure: errorCode such as INVALID_INPUT or EMAIL_ALREADY_REGISTERED.
- **Function:** Check the details, make sure the email has not been used, save the owner record with a hashed password and return the new ownerId. During registration the client also collects the vehicle details and saves them by calling IVehicleProfile.addVehicle.

#### Operation: `login`

- **Request parameters:** email: String, password: String
- **Response:** Success: ownerId: UUID, accessToken: String, expiresAt: DateTime.<br>Failure: errorCode INVALID_CREDENTIALS.
- **Function:** Check the email and password against the stored account. If they match, create a session token and return it together with the ownerId. Otherwise return INVALID_CREDENTIALS and do not create a session.

#### Operation: `logout`

- **Request parameters:** accessToken: String
- **Response:** Success: status: LOGGED_OUT.<br>Failure: errorCode INVALID_SESSION.
- **Function:** End the session for this accessToken. After logout, the token should no longer be accepted for protected operations.

### IVehicleProfile

| Field | Description |
|---|---|
| Interface Name | IVehicleProfile |
| Provider | VehicleService |
| Consumer | OwnerClient |
| Category | Internal provided interface |
| Related requirements | Covers FR-VO-2 and supplies vehicle details collected for FR-VO-1. |

#### Operation: `addVehicle`

- **Request parameters:** ownerId: UUID, vehicle: VehicleDetails { registrationNumber: String, make: String, model: String, yearOfManufacture: int }
- **Response:** Success: vehicleId: UUID.<br>Failure: errorCode INVALID_VEHICLE_DATA or DUPLICATE_REGISTRATION_NUMBER.
- **Function:** Check the vehicle fields and save the vehicle under this owner. Return the new vehicleId so that it can be used in a later appointment.

#### Operation: `updateVehicle`

- **Request parameters:** ownerId: UUID, vehicleId: UUID, updatedVehicle: VehicleDetails
- **Response:** Success: status: UPDATED.<br>Failure: errorCode NOT_FOUND or NOT_OWNED_BY_OWNER.
- **Function:** Check that the vehicle exists and belongs to this owner, then save the new vehicle details.

#### Operation: `removeVehicle`

- **Request parameters:** ownerId: UUID, vehicleId: UUID
- **Response:** Success: status: REMOVED.<br>Failure: errorCode NOT_FOUND or NOT_OWNED_BY_OWNER.
- **Function:** Check that the vehicle belongs to this owner and then delete it from the owner's profile.

#### Operation: `listVehicles`

- **Request parameters:** ownerId: UUID
- **Response:** Success: vehicles: List<VehicleDetails>.<br>Failure: errorCode INVALID_OWNER.
- **Function:** Return all vehicles kept for this owner so that the client can display them and the owner can choose one when making a booking.

### IBooking

| Field | Description |
|---|---|
| Interface Name | IBooking |
| Provider | AppointmentService |
| Consumer | OwnerClient |
| Category | Internal provided interface |
| Related requirements | Covers FR-VO-3. |

#### Operation: `getBookingOptions`

- **Request parameters:** ownerId: UUID, vehicleId: UUID
- **Response:** Success: options: BookingOptions { serviceTypes: List<String>, dates: List<LocalDate>, times: List<LocalTime> }.<br>Failure: errorCode VEHICLE_NOT_FOUND or SCHEDULING_SERVICE_UNAVAILABLE.
- **Function:** Return the service types, dates and times that the owner can choose for this vehicle. AppointmentService gets the current scheduling information from AutoCare-ServiceDesk through IScheduleCoordination.

#### Operation: `bookAppointment`

- **Request parameters:** request: AppointmentRequest { ownerId: UUID, vehicleId: UUID, serviceType: String, date: LocalDate, time: LocalTime }
- **Response:** Success: confirmation: AppointmentConfirmation { appointmentId: UUID, serviceType: String, date: LocalDate, time: LocalTime, status: CONFIRMED }.<br>Failure: errorCode SLOT_UNAVAILABLE or INVALID_APPOINTMENT_REQUEST.
- **Function:** Check the selected service type, date and time, then call IScheduleCoordination.reserveSlot. If the slot is reserved, save the appointment and return a CONFIRMED confirmation. If not, return SLOT_UNAVAILABLE and do not create an appointment.

### IServiceStatus

| Field | Description |
|---|---|
| Interface Name | IServiceStatus |
| Provider | ServiceStatusService |
| Consumer | OwnerClient |
| Category | Internal provided interface |
| Related requirements | Covers FR-VO-4 including the real-time update requirement. |

#### Operation: `getServiceStatus`

- **Request parameters:** ownerId: UUID, vehicleId: UUID
- **Response:** Success: status: ServiceStatus { vehicleId: UUID, stage: String, description: String, lastUpdated: DateTime }.<br>Failure: errorCode NO_ACTIVE_SERVICE or NOT_OWNED_BY_OWNER.
- **Function:** Return the latest status known for the selected vehicle. The stage and description come from the workshop progress information.

#### Operation: `subscribeToStatusUpdates`

- **Request parameters:** ownerId: UUID, vehicleId: UUID
- **Response:** Success: subscriptionId: UUID, currentStatus: ServiceStatus.<br>Failure: errorCode NO_ACTIVE_SERVICE or NOT_OWNED_BY_OWNER.
- **Function:** Create a subscription for this owner and vehicle. When the workshop progress changes, ServiceStatusService pushes the new status to the client, so the status view can update without the owner refreshing it.

### IPayment

| Field | Description |
|---|---|
| Interface Name | IPayment |
| Provider | PaymentService |
| Consumer | OwnerClient |
| Category | Internal provided interface |
| Related requirements | Covers FR-VO-5 for both services and parts. |

#### Operation: `makePayment`

- **Request parameters:** request: PaymentRequest { ownerId: UUID, referenceId: UUID, paymentFor: SERVICE | PARTS, amount: Money { amount: Decimal, currency: String }, paymentToken: String }
- **Response:** Success: receipt: PaymentReceipt { paymentId: UUID, status: PAID, paidAt: DateTime }.<br>Failure: errorCode PAYMENT_DECLINED, PAYMENT_GATEWAY_TIMEOUT, INVALID_PAYMENT_DETAILS or AMOUNT_MISMATCH.
- **Function:** Check the request and call PaymentGateway.authorize with the amount and paymentToken. Record the payment as PAID only if authorization succeeds. If the gateway declines the payment or does not respond in time, return the matching error and do not create a PAID receipt.

### IScheduleCoordination

| Field | Description |
|---|---|
| Interface Name | IScheduleCoordination |
| Provider | AutoCare-ServiceDesk (proposed) |
| Consumer | AppointmentService |
| Category | External required interface (to be confirmed with the ServiceDesk owner) |
| Related requirements | Relates to FR-VO-3. The provider and interface names are our proposal for now. The parameters and whether ServiceDesk can offer these operations must be agreed with the ServiceDesk owner. |

#### Operation: `getAvailability`

- **Request parameters:** serviceType: String, fromDate: LocalDate, toDate: LocalDate
- **Response:** Success: slots: List<ServiceSlot> { date: LocalDate, time: LocalTime, available: Boolean }.<br>Failure: errorCode SCHEDULING_SERVICE_UNAVAILABLE.
- **Function:** Return the available slots for the requested service type between fromDate and toDate.

#### Operation: `reserveSlot`

- **Request parameters:** request: SlotReservation { requestId: UUID, vehicleId: UUID, serviceType: String, date: LocalDate, time: LocalTime }
- **Response:** Success: reservationReference: String, status: CONFIRMED.<br>Failure: errorCode SLOT_UNAVAILABLE.
- **Function:** Try to reserve the selected slot. Return a reservationReference only when the reservation succeeds. Otherwise return SLOT_UNAVAILABLE so the owner can choose another slot.

### IWorkshopProgress

| Field | Description |
|---|---|
| Interface Name | IWorkshopProgress |
| Provider | AutoCare-Workshop (proposed) |
| Consumer | ServiceStatusService |
| Category | External required interface (to be confirmed with the Workshop owner) |
| Related requirements | Relates to FR-VO-4. The diagram shows ServiceStatusService using this interface. In the final design the Workshop may send status updates to us as events instead, so the direction needs to be agreed with the Workshop owner. |

#### Operation: `getProgress`

- **Request parameters:** vehicleId: UUID, serviceReference: String
- **Response:** Success: progress: WorkshopProgress { stage: String, description: String, updatedAt: DateTime }.<br>Failure: errorCode PROGRESS_NOT_FOUND.
- **Function:** Return the workshop's current repair or servicing progress for the vehicle or its active service.

### IPaymentAuthorization

| Field | Description |
|---|---|
| Interface Name | IPaymentAuthorization |
| Provider | PaymentGateway |
| Consumer | PaymentService |
| Category | External required interface (external payment provider) |
| Related requirements | Relates to FR-VO-5. The interface name is our proposal. The exact message format of the gateway is outside the scope of this subsystem design. |

#### Operation: `authorize`

- **Request parameters:** request: PaymentAuthorizationRequest { merchantTransactionId: UUID, amount: Money, paymentToken: String }
- **Response:** Success: authorizationId: String, status: APPROVED or DECLINED, transactionTime: DateTime, message: String.<br>Failure/exception: PAYMENT_GATEWAY_TIMEOUT.
- **Function:** Ask PaymentGateway to approve or decline the requested amount using the tokenised payment details. AutoCare-Owner stores the payment result, not the actual card details.

## Notes

- The interfaces supplied by other teams are only drafts for discussion. The provider names, operation names, parameters and return values must be checked with the responsible members.
- `Money.amount` is a decimal value with a currency code, so that rounding does not change the amount paid.
- Failed operations must not be treated as successful. For example, an unconfirmed slot should not create a confirmed appointment, and a declined payment should not produce a PAID receipt.
