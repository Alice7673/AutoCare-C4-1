## 2.2 Component Specification

AutoCare-Inventory subsystem architecture

The subsystem uses a layered service architecture exposed through
REST/HTTPS. The presentation/API layer authenticates requests and
validates input. Application services coordinate use cases. Domain
objects contain inventory rules. Repositories isolate persistence. An
event/audit adapter records important changes and an integration adapter
communicates with Workshop and external suppliers.

**Components**

**Inventory API**

| Component | Inventory API |
|----|----|
| Description | REST/HTTPS boundary for authentication, role checks, request validation and routing. |
| Type | Application/API component |
| Required Interfaces | Catalogue, request and processing services |
| Provided Interfaces | IInventoryCatalogue; IPartsRequest |

**Catalogue Service**

| Component | Catalogue Service |
|----|----|
| Description | Maintains and searches unique PartID and PartName catalogue data. |
| Type | Application service component |
| Required Interfaces | Inventory Repository |
| Provided Interfaces | IInventoryCatalogue |

**Parts Request Service**

| Component | Parts Request Service |
|----|----|
| Description | Validates, persists and acknowledges Workshop submissions, and manages the request lifecycle. |
| Type | Application service component |
| Required Interfaces | Inventory Repository; Audit/Event Service |
| Provided Interfaces | IPartsRequest |

**Stock Processing Service**

| Component | Inventory Processing Service |
|----|----|
| Description | Handles later approval, stock reservation, stock issue and insufficient-stock replenishment processing. |
| Type | Application service component |
| Required Interfaces | Inventory Repository; Audit/Event Service |
| Provided Interfaces | IInventoryProcessing |

**Supplier Order Service**

| Component | Supplier Order Service |
|----|----|
| Description | Manages replenishment purchase orders and delivery tracking. |
| Type | Application service component |
| Required Interfaces | Inventory Repository; Audit/Event Service; Supplier Integration Adapter |
| Provided Interfaces | ISupplierOrder |

**Inventory Repository**

| Component | Inventory Repository |
|----|----|
| Description | Provides durable storage and transaction management for inventory data. |
| Type | Repository component |
| Required Interfaces | Inventory Database |
| Provided Interfaces | IInventoryRepository |

**Audit/Event Service**

| Component | Audit/Event Service |
|----|----|
| Description | Records immutable audit events for request, stock and supplier-order state changes. |
| Type | Audit/event component |
| Required Interfaces | Audit event storage |
| Provided Interfaces | IAuditEventPublisher |

**Workshop Integration Adapter**

| Component | Workshop Integration Adapter |
|----|----|
| Description | Exchanges catalogue and parts-request messages between Workshop and the Inventory subsystem. |
| Type | Integration adapter component |
| Required Interfaces | Inventory API |
| Provided Interfaces | IInventoryCatalogue; IPartsRequest |

**Supplier Integration Adapter**

| Component | Supplier Integration Adapter |
|----|----|
| Description | Sends replenishment purchase orders and receives delivery notices from the external supplier. |
| Type | Integration adapter component |
| Required Interfaces | External Supplier endpoint |
| Provided Interfaces | ISupplierPort |

**Notes**

- Inventory owns the catalogue, stock, formal parts requests,
  reservations and supplier-order data. Workshop owns mechanics, repair
  tasks, and its local submission form and submission status.

- A successful RECEIVED response acknowledges durable receipt only. It
  does not imply approval, reservation, stock issue or replenishment.

- A valid parts request is received even when stock is insufficient. An
  unknown PartID or invalid quantity causes the request to fail without
  creating a formal request.
