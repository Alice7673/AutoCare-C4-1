## 4.1Unit Test Plan

AutoCare-Inventory · Parts Request Service · T04-A

<img src="media/media/image1.emf"
style="width:7.31111in;height:3.41667in" />**1. Testing Scope and
Reference basis**

**2. Test Strategy and Execution Guidelines**

Tests use isolated cases, fresh fixtures, and controlled repository and
interface doubles. Each test checks returned values, persisted state,
and audit events.

The Workshop searches the catalogue and submits the selected partId. A
part name entered by a mechanic cannot replace the required partId. Each
submission represents one part; requests for multiple parts must be
submitted separately, with a separate RequestID for each.

After a request is successfully received, its initial Inventory status
is RECEIVED. Later statuses, including PROCESSING, APPROVED, REJECTED,
ISSUED, and CANCELLED, represent subsequent Inventory processing. A
receipt response of accepted = true and result = RECEIVED confirms that
Inventory has persisted the formal request; it does not mean the part
has been approved, reserved, or issued.

If submission clearly fails, Inventory returns FAILED, and Workshop may
retry. If no response is received, Workshop keeps its local submission
status as PENDING. A retry must reuse the same payload and
ClientRequestID. Inventory returns the original RequestID and receipt
without creating a duplicate request; reuse of the ClientRequestID with
a different payload is rejected as a conflict. When Workshop receives a
receipt, it stores the RequestID and changes the local status to
RECEIVED. Its local statuses are PENDING when receipt is unconfirmed,
RECEIVED when Inventory confirms receipt with a RequestID, and FAILED
when Inventory explicitly reports submission failure and retry is
permitted.

## 3. Common test fixtures

Use synthetic MechanicID, RepairTaskID, and catalogue PartID values.
Test positive, zero, and negative quantities; known, unknown, and
inactive parts; sufficient and insufficient stock; and cases where no
response is received. Each submission represents one part, so requests
for multiple parts must be submitted separately and receive separate
RequestID values.

A response of accepted = true and result = RECEIVED confirms that
Inventory has persisted the formal request; it does not mean that the
part has been approved, reserved, or issued. If submission clearly
fails, Inventory returns FAILED and Workshop may retry. If no response
is received, Workshop keeps its local submission status as PENDING. It
may retry the same logical submission using the same payload and the
same ClientRequestID. Inventory returns the original RequestID and
receipt for the repeated identical submission without creating a
duplicate. A different payload with the same ClientRequestID is rejected
as a conflict.

## 4.1 IPartsRequest contract

searchParts(criteria) returns active catalogue items containing PartID
and PartName. Stock availability is not a condition for selecting a
part.

Submit (request: PartsRequestSubmission): PartsRequestReceipt validates
all four fields, requires quantity \> 0, and checks that partId exists
in the Inventory catalogue. It creates and persists a formal request
even if stock is insufficient, then returns a generated requestId and
receipt result. An unknown part or invalid quantity results in a
validation failure.

getReceiptStatus(requestId) indicates whether the formal request with
the specified RequestID was received and returns its current
receipt/request status. Workshop may use this operation after it has
obtained the RequestID. If the original response is missing and no
RequestID is available, Workshop resubmits the same payload with the
same ClientRequestID. Inventory uses the persisted ClientRequestID
mapping to return the original RequestID and receipt without creating a
duplicate.

getStatus(requestId) returns the current Inventory processing status. A
RECEIVED status confirms receipt only; it does not confirm fulfilment.

<img src="media/media/image2.emf"
style="width:8.14792in;height:0.91111in" />**4.2 Interface contract**

## <img src="media/media/image3.emf"
style="width:8.09931in;height:1.43889in" />4.3 Parts Request Service

Check required submission fields, positive quantity, one part per
submission, generated RequestID, persisted RECEIVED status and FAILED
response without a formal record.

<img src="media/media/image4.emf"
style="width:8.18333in;height:1.56667in" />**4.4 InventoryRepository**

Check persistence and retrieval, receipt reconciliation, duplicate
handling, transaction failure/rollback and test isolation.

<img src="media/media/image5.emf"
style="width:8.14514in;height:1.33889in" />**4.5 PartsRequest Domain
Object**

Check later approval/rejection, sufficient/insufficient-stock handling,
reservation, issue and replenishment transitions independently of
initial receipt.

<img src="media/media/image6.emf"
style="width:8.15486in;height:1.47778in" />**4.6 Catalogue and Inventory
Record**

Check auditable actor, timestamp, action, entity and state changes for
request, catalogue and stock writes.

<img src="media/media/image7.emf"
style="width:8.08681in;height:1.87778in" />**4.7 Inventory Processing**

<img src="media/media/image8.emf"
style="width:8.16528in;height:1.55556in" />**4.8 Audit and Supplier
Interfaces**

## 5. Coverage checklist

Use the Inventory test-plan cases to cover each selected component
operation, state, boundary and error branch. Record execution evidence
separately; a planned case is not a passed case.

**6. Entry, exit and execution records**

Entry: build and test doubles are ready, interfaces are agreed,
synthetic fixtures are available and each test begins from a known
state. Execute planned tests and record actual result, pass/fail and
evidence. Verify receipt follows persistence, invalid input creates no
request, reconciliation avoids duplicates and stock invariants hold. Do
not mark unexecuted tests as passed.
