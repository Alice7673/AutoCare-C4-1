## 2.3Interface Specification

AutoCare-Inventory subsystem architecture

The following interfaces and contracts are taken from the Inventory
subsystem and Workshop–Inventory shared specification. Receipt, request
status and subsequent processing are separate responsibilities.

**IInventoryCatalogue**

| Interface Name | IInventoryCatalogue |
|----|----|
| Provider | Inventory Catalogue Service |
| Consumer | Workshop Integration Adapter through the Inventory API |
| Purpose | Allows Workshop to search available catalogue parts and retrieve details for a known PartID. |
| Data exchanged | PartID, PartName, catalogue criteria and catalogue result |
| Preconditions | The request is authenticated and the catalogue service is available. |
| Postconditions | The result contains matching catalogue entries or a clear not-found result. |
| Failure behaviour | Invalid search criteria are rejected. An unknown PartID returns a not-found result. No parts request is created by a catalogue lookup. |

<img src="media/image1.emf" style="width:8.14028in;height:1.36111in" />**Operations**

<img src="media/image2.emf" style="width:8.04931in;height:1.50556in" />

**IPartsRequest**

| Interface Name | IPartsRequest |
|----|----|
| Provider | Parts Request Service |
| Consumer | Workshop Integration Adapter |
| Purpose | Receives one-part inventory requests from Workshop and returns a durable receipt result. |
| Data exchanged | MechanicID, RepairTaskID, PartID, positive-integer Quantity, ClientRequestID, RequestID, request status and receipt result |
| Preconditions | The caller is authenticated. The request contains exactly one part and a positive quantity. |
| Postconditions | For a valid existing PartID, Inventory persists the request, generates a RequestID and returns a receipt after persistence. The first valid submission persists the ClientRequestID-to-RequestID mapping. A repeated submission with the same ClientRequestID and identical payload returns the original RequestID and receipt without creating a duplicate. The same ClientRequestID with a different payload is rejected as a conflict. |
| Receipt meaning | RECEIVED means the request was received and persisted. It does not mean approved, reserved or issued. |
| Failure behaviour | An unknown PartID, missing quantity, zero quantity or negative quantity returns a failure result. No formal request is created and no stock is issued. |

<img src="media/image3.emf" style="width:8.125in;height:1.23333in" />**Operations**

<img src="media/image4.emf" style="width:8.10903in;height:1.06111in" />

<img src="media/image5.emf" style="width:8.10903in;height:1.06111in" />

**IInventoryProcessing**

| Interface Name | IInventoryProcessing |
|----|----|
| Provider | Inventory Processing Service |
| Consumer | Inventory API and authorised Inventory processing actor |
| Purpose | Performs the later processing of a previously received parts request. |
| Data exchanged | RequestID, approval or rejection decision, rejection reason, reservation result, issue result, stock version and audit information |
| Preconditions | The request already exists and is in a processable state. The caller is authorised. |
| Postconditions | The request and stock state are updated consistently, and the state-changing operation is audited. |
| Transaction rule | Stock-changing operations use a transaction with a version check to prevent two concurrent requests from issuing the same stock. |

**Operations**

<img src="media/image6.emf" style="width:8.09722in;height:1.27222in" /><img src="media/image7.emf" style="width:8.10764in;height:0.93333in" /><img src="media/image8.emf" style="width:8.15556in;height:0.93889in" />

<img src="media/image9.emf" style="width:8.04167in;height:1.08889in" />**ISupplierOrder**

| Interface Name | ISupplierOrder |
|----|----|
| Provider | Supplier Order Service |
| Consumer | Inventory Processing Service and authorised Inventory staff |
| Purpose | Manages replenishment purchase orders and delivery tracking when stock is insufficient. |
| Data exchanged | Purchase-order ID, PartID, requested quantity, supplier information, order status and delivery information |
| Preconditions | A replenishment need has been identified and the caller is authorised. |
| Postconditions | The purchase order or delivery record is persisted and the change is audited. |
| Failure behaviour | Invalid order data or an unavailable supplier integration returns a failure result without creating a false delivery record. |

**Operations**

<img src="media/image10.emf" style="width:8.05139in;height:1.34444in" /><img src="media/image11.emf" style="width:8.11806in;height:1.35556in" />

<img src="media/image12.emf" style="width:8.01736in;height:1.33889in" />**IInventoryRepository**

| Interface Name | IInventoryRepository |
|----|----|
| Provider | Inventory Repository |
| Consumer | Catalogue Service, Parts Request Service, Inventory Processing Service and Supplier Order Service |
| Purpose | Isolates durable storage and transactional access to Inventory data. |
| Data managed | Catalogue parts, stock quantities, stock versions, parts requests, reservations, supplier orders and delivery records |
| Transaction rule | Stock-changing operations must commit atomically and verify the current stock version. |
| Failure behaviour | A failed transaction rolls back the related state changes and must not leave a partial request, reservation or issue record. |

**Operations**

<img src="media/image13.emf" style="width:8.03056in;height:1.53542in" /><img src="media/image14.emf" style="width:8.10556in;height:1.55in" />

<img src="media/image15.emf" style="width:7.9375in;height:1.51736in" /><img src="media/image16.emf" style="width:7.98958in;height:1.52778in" />**IAuditEventPublisher**

| Interface Name | IAuditEventPublisher |
|----|----|
| Provider | Audit/Event Service |
| Consumer | Parts Request Service, Inventory Processing Service and Supplier Order Service |
| Purpose | Publishes immutable audit events for important request, stock and supplier-order changes. |
| Event data | Actor, timestamp, action, entity ID, previous status and new status |
| Required events | Request received, request rejected, request approved, stock reserved, stock issued, purchase order created and delivery recorded |
| Failure behaviour | A state-changing operation must not be reported as successfully completed if its required audit record cannot be created according to the transaction policy. |

<img src="media/image17.emf" style="width:8.15556in;height:1.35in" />**Operations**

<img src="media/image18.emf" style="width:8.08819in;height:1.33889in" />**ISupplierPort**

| Interface Name | ISupplierPort |
|----|----|
| Provider | Supplier Integration Adapter |
| Consumer | External Supplier |
| Purpose | Provides the authenticated integration boundary for sending replenishment orders and receiving delivery notices. |
| Data exchanged | Purchase-order data, supplier response, delivery reference, delivered PartID and delivered quantity |
| Preconditions | The supplier endpoint is authenticated and available. |
| Failure behaviour | Supplier communication failure is returned to Supplier Order Service. No delivery is recorded until a valid delivery notice is received. |

**Operations**

<img src="media/image19.emf" style="width:8.09653in;height:0.86667in" /><img src="media/image20.emf" style="width:8.12083in;height:1.02222in" />

**Notes**

- A positive receipt is returned only after the formal request is
  persisted; it is not an approval or issue.

- Quantity is a positive integer. PartID is an Inventory-owned catalogue
  identifier; one submission contains one part.

- If no confirmation is received, Workshop keeps the submission PENDING
  and resubmits the same payload using the same ClientRequestID.
  Inventory returns the original RequestID and receipt for a repeated
  submission with the same ClientRequestID and identical payload,
  without creating a duplicate request. Reuse of the same
  ClientRequestID with a different payload is rejected as a conflict.
  Insufficient stock does not reject a valid submission; the request is
  received and remains available for later fulfilment or replenishment
  processing.
