## 4.2 System Test Plan

> **AutoCare-Inventory · Use case: Receive Parts Request · T04-B**

This report covers ST-01 to ST-08. These eight cases are the selected
system-test scope for the AutoCare-Inventory individual report. They
cover request receipt, validation, missing-response recovery, and later
processing. Additional concurrency and supplier-callback cases are
outside the scope of this report.

<img src="media/media/image1.emf"
style="width:8.18194in;height:1.09444in" />**1. Purpose and scope**

<img src="media/media/image2.emf"
style="width:8.20486in;height:2.16667in" />• **Test cases**

Use a controlled integration environment with synthetic data and
Workshop/supplier stubs; do not depend on production services.

<img src="media/media/image3.emf"
style="width:8.15972in;height:1.35833in" />**2. Test approach and
environment**

Exercise the public Workshop–Inventory interface and verify both
responses and persisted Workshop/Inventory state. Configure the
catalogue, stock, repository and integration stubs for each scenario. A
successful receipt means that the formal request is persisted and a
RequestID with RECEIVED is returned. It does not mean approval,
reservation or issue.

<img src="media/media/image4.emf"
style="width:8.14861in;height:1.14444in" />**3. Shared test data and
preconditions**

Workshop searches the catalogue and submits the selected partId. A part
name entered by a mechanic cannot be used as a substitute for partId.
Each submission represents one part, so multiple parts require separate
submissions and separate RequestID values. Workshop sends MechanicID,
RepairTaskID, PartID, and a positive Quantity for each request.

After successful receipt, the initial Inventory status is RECEIVED.
Later statuses such as PROCESSING, APPROVED, REJECTED, ISSUED, and
CANCELLED describe subsequent Inventory processing. A response of
accepted = true and result = RECEIVED confirms that Inventory has
persisted the formal request; it does not mean the part has been
approved, reserved, or issued.

Workshop stores the RequestID when it receives it and tracks the local
submission as PENDING, RECEIVED, or FAILED. PENDING means confirmation
is unavailable; RECEIVED means Inventory returned a receipt with a
RequestID; and FAILED means Inventory explicitly reported a submission
failure, so retry is permitted. If no response is received, Workshop
keeps the submission PENDING. It retries the same logical submission
using the same payload and ClientRequestID. Inventory returns the
original RequestID and receipt for the repeated identical submission
without creating a duplicate. A different payload with the same
ClientRequestID is rejected as a conflict.

<img src="media/media/image5.emf"
style="width:8.14792in;height:1.93889in" />**4. System test cases**

## <img src="media/media/image6.emf"
style="width:8.17292in;height:1.96111in" />ST-01 Valid request is received and persisted

**Test Data:**

- Authenticated test mechanic; known active PartID; positive quantity;
  known RepairTaskID; no duplicate prior submission.

- Expected: one durable formal request, generated RequestID and RECEIVED
  receipt. Workshop stores the RequestID; no approval or issue is
  implied.

- Search catalogue, select PartID, submit request, inspect receipt and
  verify persisted records.

<img src="media/media/image7.emf"
style="width:8.10903in;height:1.38889in" />**Test Process:**

## <img src="media/media/image8.emf"
style="width:8.10278in;height:1.73333in" />ST-02 Insufficient stock does not prevent receipt

**Test Data:**

- Known active PartID with insufficient available stock and positive
  quantity.

- Expected: request is persisted and acknowledged RECEIVED. Later
  processing handles waiting or replenishment separately.

- Submit and verify receipt/persistence; inspect subsequent fulfilment
  handling independently.

<img src="media/media/image9.emf"
style="width:8.12708in;height:1.13889in" />**Test Process:**

## <img src="media/media/image10.emf"
style="width:8.13542in;height:1.53889in" />ST-03 Unknown PartID is rejected

**Test Data:**

- Otherwise valid submission using an unknown PartID.

- Expected: not-found/FAILED response; no formal request and no stock
  change.

- Submit unknown ID and inspect response, request repository and stock.

<img src="media/media/image11.emf"
style="width:8.14653in;height:0.98333in" />**Test Process:**

## <img src="media/media/image12.emf"
style="width:7.38056in;height:1.7229in" />ST-04 Invalid quantity is rejected

**Test Data:**

- Missing, zero and negative quantities in separate requests.

- Expected: validation failure; no formal request or stock mutation.

- Submit each input and verify response and unchanged state.

<img src="media/media/image13.emf"
style="width:8.16111in;height:0.99444in" />**Test Process:**

## <img src="media/media/image14.emf"
style="width:8.13611in;height:1.63333in" />ST-05 Multiple parts use separate submissions

**Test Data:**

- Two distinct valid PartIDs requested for one repair task.

- Expected: separate requests and RequestIDs, one part per submission.

- Submit each part separately and inspect both receipts and records.

<img src="media/media/image15.emf"
style="width:8.10972in;height:1.16111in" />**Test Process:**

## <img src="media/media/image16.emf" style="width:8.125in;height:1.8in" />ST-06 Missing response is reconciled without duplicate

**Test Data**

- Deliver a valid submission but suppress its response.

- Expected: Workshop remains PENDING; it reconciles the original
  submission before retry; at most one formal request exists.

- Drop response, inspect Workshop status, reconcile and verify persisted
  request count.

<img src="media/media/image17.emf"
style="width:8.12917in;height:1.46111in" />**Test Process**

## <img src="media/media/image18.emf"
style="width:8.14514in;height:1.67986in" />ST-07 Received request is processed and issued later

**Test Data**

- Already RECEIVED request and sufficient stock; authorised processing
  actor.

- Expected: later approval, reservation and issue update request and
  stock consistently; audit is recorded.

- Verify receipt first, run separate processing, inspect status,
  reservation, stock and audit.

**Test Process:**

<img src="media/media/image19.emf"
style="width:8.07917in;height:1.56111in" />

## <img src="media/media/image20.emf"
style="width:8.17708in;height:1.77222in" />ST-08 Rejection does not issue stock

**Test Data**

- Already RECEIVED request with rejection reason.

- Expected: REJECTED with reason and audit; no issue or unintended stock
  change.

- Reject through later workflow; verify status, reason, audit and stock.

<img src="media/media/image21.emf"
style="width:8.17361in;height:1.32222in" />**Test Process**

## 5. Coverage of use case and design behaviour

The eight test cases cover valid request receipt and persistence,
receipt when stock is insufficient, rejection of an unknown PartID,
validation of missing or non-positive quantities, separate submissions
for multiple parts, recovery from a missing response without creating a
duplicate request, and later processing and rejection of received
requests. Together, they verify the main request-submission path, key
validation failures, Workshop–Inventory interaction, and the distinction
between receiving a request and processing it later.

## 6. Entry and exit criteria

**Entry criteria:** Inventory and Workshop test builds are available.
The test database, synthetic users, catalogue and stock fixtures are
prepared. Controlled integration stubs and the relevant request, stock
and audit logs are available. Reset the relevant test data before each
test case.

**Exit criteria:** Execute ST-01 to ST-08 and record the actual result,
Pass/Fail status and evidence for every test-process step. Verify
request persistence, receipt and error handling, missing-response
recovery, and stock invariants. Do not mark a planned test as passed
unless it has been executed. Record each failure with its test ID, step,
test data, actual result and evidence; after correction, rerun the
failed test and retain both results.
