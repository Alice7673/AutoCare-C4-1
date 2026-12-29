# Component Specification

**AutoCare-ServiceDesk · T02-A**

This document describes the components shown in `SubsystemArchitecture.drawio`. ServiceDeskPortal is the advisor-facing application. The four "microservice" components belong to AutoCare-ServiceDesk and are designed by us. AutoCare-Owner and AutoCare-Workshop are outside our subsystem; they only appear in the diagram because some ServiceDesk services depend on interfaces that those subsystems provide.

The diagram uses the Dependency Relation Notation required by the Week 10 material: a dashed arrow labelled «use» I points from the consumer component to the provider component and shows that the consumer requires interface I. Interfaces listed inside a component are provided by that component.

### ServiceDeskPortal

| Field | Description |
|---|---|
| Component | ServiceDeskPortal |
| Description | Advisor-facing web application. It takes the advisor's input, calls the ServiceDesk microservices and displays results such as available slots, booking records, daily schedules, mechanic assignments and customer messages. It keeps no business data of its own. |
| Type | Client-side application component (not a cloud microservice) |
| Required Interfaces | IAuthentication<br>IBookingManagement<br>IScheduling<br>ICustomerCommunication |
| Provided Interfaces | None. It only uses the interfaces offered by the ServiceDesk services. |

### AccessService

| Field | Description |
|---|---|
| Component | AccessService |
| Description | Cloud microservice for advisor authentication. It checks advisor credentials, creates a session token on login, closes the session on logout and confirms that a token is still valid for protected requests. |
| Type | Cloud microservice |
| Required Interfaces | None. It uses its own advisor account data. |
| Provided Interfaces | IAuthentication: login, logout, validateSession |

### BookingService

| Field | Description |
|---|---|
| Component | BookingService |
| Description | Cloud microservice for managing service appointments (FR-SA-1). It validates booking requests, checks that the vehicle exists, checks and reserves the time slot, creates, updates or cancels the appointment record and asks the communication service to notify the customer. It is the component selected for the detailed design (class and sequence diagrams) and the unit test plan. |
| Type | Cloud microservice |
| Required Interfaces | IScheduling (provided by SchedulingService)<br>ICustomerCommunication (provided by CustomerCommunicationService)<br>IVehicleProfile (provided by AutoCare-Owner; external) |
| Provided Interfaces | IBookingManagement: createBooking, updateBooking, cancelBooking, getBooking, listBookings |

### SchedulingService

| Field | Description |
|---|---|
| Component | SchedulingService |
| Description | Cloud microservice for slot availability and the daily service schedule (FR-SA-4, FR-SA-2). It answers availability queries, reserves and releases slots, keeps the daily workload and passes mechanic assignments and workload queries to the workshop. It also implements the IScheduleCoordination interface that AutoCare-Owner uses for online booking reservations (UC-9). |
| Type | Cloud microservice |
| Required Interfaces | IWorkshopAssignment (provided by AutoCare-Workshop; external, proposed name) |
| Provided Interfaces | IScheduling: checkAvailability, getAvailability, reserveSlot, releaseSlot<br>IScheduleCoordination: getAvailability, reserveSlot |

### CustomerCommunicationService

| Field | Description |
|---|---|
| Component | CustomerCommunicationService |
| Description | Cloud microservice for customer communication (FR-SA-3). It builds customer messages for confirmations, reschedules and cancellations and delivers them to the vehicle owner through the notification channel provided by AutoCare-Owner. |
| Type | Cloud microservice |
| Required Interfaces | ICustomerNotification (provided by AutoCare-Owner; external, proposed name) |
| Provided Interfaces | ICustomerCommunication: sendBookingConfirmation, sendRescheduleNotice, sendCancellationNotice |

### AutoCare-Owner (external)

| Field | Description |
|---|---|
| Component | AutoCare-Owner |
| Description | External subsystem designed by another team member (Erin). ServiceDesk only uses its interfaces; ServiceDesk does not own its components or data. |
| Type | External subsystem |
| Required Interfaces | IScheduleCoordination and IScheduling are used by AutoCare-Owner (AppointmentService and OwnerClient) to read availability and reserve slots in ServiceDesk. |
| Provided Interfaces | IVehicleProfile: listVehicles (existing Owner interface; our adapter also expects a single-vehicle lookup, see InterfaceSpecification)<br>ICustomerNotification: sendNotification (proposed name, to be confirmed) |

### AutoCare-Workshop (external)

| Field | Description |
|---|---|
| Component | AutoCare-Workshop |
| Description | External subsystem designed by another team member (Alice). ServiceDesk asks it to assign service jobs to mechanics and to report mechanic availability and daily workload. |
| Type | External subsystem |
| Required Interfaces | None towards ServiceDesk. |
| Provided Interfaces | IWorkshopAssignment: assignJob, checkMechanicAvailability, getDailyWorkload (proposed names, to be confirmed) |

## Notes

- AutoCare-Owner and AutoCare-Workshop do not belong to AutoCare-ServiceDesk. They are drawn only to show the external interfaces that our services depend on.
- The interface names provided by other subsystems (ICustomerNotification, IWorkshopAssignment) and the additional operations requested from them are our proposals. They must be agreed with the owning members before integration.
- IScheduleCoordination is already proposed by AutoCare-Owner in its Interface Specification (getAvailability and reserveSlot). We keep the same operation names so that the two subsystems fit together at integration.
- The service boundaries are our own design choice for FR-SA-1 to FR-SA-5. The case study does not fix them.
