# Component Specification

This document describes the components in `SubsystemArchitecture.drawio`. OwnerClient is the application on the owner's device. The five cloud services belong to AutoCare-Owner and are designed by us. AutoCare-ServiceDesk, AutoCare-Workshop and PaymentGateway are outside our subsystem. They only appear in the diagram because some Owner services need to call them.

### OwnerClient

| Field | Description |
|---|---|
| Component | OwnerClient |
| Description | This is the web/mobile app that the vehicle owner uses. It takes the owner's input, sends requests to the cloud services and shows the results to the owner. The business data is kept by the cloud services, not by the client. |
| Type | Client-side application component (not a cloud microservice) |
| Required Interfaces | IAccount<br>IVehicleProfile<br>IBooking<br>IServiceStatus<br>IPayment |
| Provided Interfaces | None. It only uses the interfaces offered by the cloud services. |

### AccountService

| Field | Description |
|---|---|
| Component | AccountService |
| Description | Cloud microservice for owner registration and login/logout. It keeps the owner's account details and login credentials, creates a login session and closes the session when the owner logs out. |
| Type | Cloud microservice |
| Required Interfaces | None within the AutoCare-Owner subsystem. It uses its own account data. |
| Provided Interfaces | IAccount: registerOwner, login, logout |

### VehicleService

| Field | Description |
|---|---|
| Component | VehicleService |
| Description | Cloud microservice for managing the vehicles of an owner. It supports adding a vehicle, viewing the owner's vehicles, changing vehicle details and deleting a vehicle. |
| Type | Cloud microservice |
| Required Interfaces | None within the AutoCare-Owner subsystem. The ownerId is the one returned when the owner logs in through IAccount. |
| Provided Interfaces | IVehicleProfile: addVehicle, updateVehicle, removeVehicle, listVehicles |

### AppointmentService

| Field | Description |
|---|---|
| Component | AppointmentService |
| Description | Cloud microservice for booking a service appointment. It gets the booking options for the owner, checks the chosen service type, date and time, and asks the scheduling provider to reserve that slot. |
| Type | Cloud microservice |
| Required Interfaces | IScheduleCoordination (provided by AutoCare-ServiceDesk; proposed name, still to be confirmed) |
| Provided Interfaces | IBooking: getBookingOptions, bookAppointment |

### ServiceStatusService

| Field | Description |
|---|---|
| Component | ServiceStatusService |
| Description | Cloud microservice that lets the owner see the current servicing or repair progress. It can also send status updates to the client while the service is active. |
| Type | Cloud microservice |
| Required Interfaces | IWorkshopProgress (provided by AutoCare-Workshop; proposed name, still to be confirmed) |
| Provided Interfaces | IServiceStatus: getServiceStatus, subscribeToStatusUpdates |

### PaymentService

| Field | Description |
|---|---|
| Component | PaymentService |
| Description | Cloud microservice for paying service charges and parts charges online. It sends the payment request to the external payment provider and keeps the payment result. |
| Type | Cloud microservice |
| Required Interfaces | IPaymentAuthorization (provided by PaymentGateway) |
| Provided Interfaces | IPayment: makePayment |

## Notes

- AutoCare-ServiceDesk, AutoCare-Workshop and PaymentGateway do not belong to AutoCare-Owner. They are drawn only to show the interfaces that our services need from outside.
- The external interface names and who is responsible for them are still our proposals. They need to be agreed with the other teams before integration.
- The service names and boundaries are our own design choice for FR-VO-1 to FR-VO-6. They are not fixed by the case study.
