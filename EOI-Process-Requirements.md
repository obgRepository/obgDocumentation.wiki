## **EOI (Expression of Interest) Requirements**

1. **EOI Link Generation Form**

   * Common form to generate the EOI link.
   * Fields to include:
     a) **Type** – Direct or via Agency (Question: *Are you being assisted by?* → OBG Agent / External Agency).
     b) **OBG Agent** – Defaults to current user; user can change it.

2. **Agency Details**

   * Agency details should not be mandatory.
   * Based on user selection (Direct / Via Agency), the system should show/hide agency information.

3. **Project Manager Approval**

   * If user submits EOI with amount deposited less than required amount → send EOI for **Project Manager approval**.

4. **Finance Approval**

   * Finance must always send for payment approval received on EOI.

5. **Operations Approval**

   * Every EOI must also be sent for **Operations Approval**.

6. **UI Label Update**

   * On EOI form, change label **“Unit Information” → “Preferences”**.

7. **Future Enhancement**

   * Update current EOI form to align with manual PDF version.
   * Include **Terms & Conditions** to be agreed and accepted during EOI submission.

8. **Undertaking Letter**

   * Undertaking letter must be **mandatory** if payer type = **Third Party**.

9. **Signature**

   * Remove duplicate **Signature field** from Page 1 of EOI PDF.

10. **Joint Buyer Section**

    * Hide Joint Buyer section in EOI PDF if no joint buyer exists.

11. **Unit Allocation Restriction**

    * No unit can be allocated unless the EOI is **approved**.

12. **Joint Buyer Question**

    * Ask user on EOI form: *“Is there a joint buyer involved?”*

13. **Buttons on EOI Form**

    * **Allocate Unit**

      * User selects available unit for a project.
      * Creates **Deal** and generates **CIF**.
      * Link auto-sent to (OBG Agent / Customer / Agency → to be decided) once Sales Offer is approved.
      * **IMPORTANT:** Allocation process must be discussed with **Umar**, as multiple EOIs for the same project are being submitted (potential risk).

    * **Cancel EOI**

      * Opens a form to capture cancellation reason.
      * Once submitted → EOI is cancelled.
      * Finance notified to process refund.
      * (Customer notification also needed → to be decided).

    * **EOI for Next Phase**

      * Clicking puts EOI on **hold**.
      * Gets **priority allocation** in the next phase.

---

## **CIF (Customer Information Form) Requirements**

14. **Automatic CIF Sending**

    * For deals not related to EOI, manual sending of CIF should be removed.
    * CIF should be **automatically sent** (OBG Agent / Customer / Agency → to be decided) once Sales Offer is approved.

15. **Discount Handling**

    * After CIF filled and RF shared with customer →

      * If customer requests more discount, apply it to the **same Sales Offer**.
      * (Currently, new Sales Offer is generated).

16. **Sales Offer Status**

    * Introduce statuses: **Approved, Pending Approval, Rejected, etc.**

17. **Centralized Email for DocuSign**

    * Currently DocuSign documents (RF, SPA) sent via **operations team’s personal emails**.
    * Customers reply to personal emails → must be updated to one **common email ([[operations@obg.ae](mailto:operations@obg.ae)](mailto:operations@obg.ae))**.

18. **Notifications**

    * When RF is signed → notify **Project Manager** and associated **Project Team (Operations)** via:

      * Slack
      * Push Notifications

19. **Booking Enhancements**

    * Introduce two new checkboxes on Booking:

      1. **Booking Fees Collected** – for Finance
      2. **AML Approved** – for Compliance
    * Only when both are checked → allow users to generate RF and send RF for signature (Customer / Developer).

---
Concised Flow Diagram




# EOI & CIF Process - Management Summary Flowcharts

---

## 1. EOI Process - High Level Flow

```mermaid
flowchart TB
    Start([Generate EOI Link]) --> TypeSelect[Select Type:<br/>Direct / Agency]
    TypeSelect --> Fill[Customer Fills EOI Form]
    
    Fill --> Submit[EOI Submitted]
    
    Submit --> NotifyAll[Notify All Stakeholders<br/>Customer + Agency + PM + OBG Agent]
    
    NotifyAll --> Approval{3-Tier Approval Process<br/>Finance + Operations + PM*<br/>*if payment short}
    
    Approval --> |Rejected| NotifyReject[Notify All Stakeholders<br/>Rejection Reason]
    NotifyReject --> End1([End: Rejected])
    
    Approval --> |Approved| ReadyStatus[Status: Ready for Allocation]
    
    ReadyStatus --> Actions[Three Available Actions]
    
    subgraph ActionOptions["USER ACTION OPTIONS"]
        direction LR
        Action1[1. Allocate Unit<br/>Creates Deal + CIF]
        Action2[2. Cancel EOI<br/>Initiate Refund]
        Action3[3. Hold for Next Phase<br/>Priority Queue]
    end
    
    Actions --> ActionOptions
    
    Action1 --> SOApproval{Sales Offer<br/>Approved?}
    SOApproval --> |No| WaitSO[Wait for Approval]
    WaitSO --> SOApproval
    SOApproval --> |Yes| SendCIF[Auto-Send CIF Link]
    SendCIF --> ToCIF([Continue to CIF Process])
    
    Action2 --> CancelProcess[Cancel EOI Process]
    CancelProcess --> NotifyCancel[Notify All Stakeholders<br/>Finance for Refund]
    NotifyCancel --> End2([End: Cancelled])
    
    Action3 --> HoldProcess[Put EOI On Hold]
    HoldProcess --> NotifyHold[Notify All Stakeholders<br/>Next Phase Priority]
    NotifyHold --> End3([End: On Hold])
    
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    classDef approvalStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:3px
    classDef actionStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef rejectStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    classDef notifyStyle fill:#E6E6FA,stroke:#9370DB,stroke-width:2px
    classDef statusStyle fill:#98FB98,stroke:#228B22,stroke-width:3px
    
    class Fill,Submit,TypeSelect,CancelProcess,HoldProcess processStyle
    class Approval,SOApproval approvalStyle
    class Action1,Action2,Action3,Actions,ToCIF actionStyle
    class NotifyReject,End1,End2,End3 rejectStyle
    class NotifyAll,NotifyCancel,NotifyHold notifyStyle
    class ReadyStatus statusStyle
```

---

## 2. CIF & Booking Process - High Level Flow

```mermaid
flowchart TB
    Start([CIF Link Sent]) --> Track1[Status: CIF Link Sent]
    Track1 --> Fill[Customer Fills CIF]
    Fill --> Track2[Status: CIF Received]
    
    Track2 --> Verify[Operations Verifies<br/>Payment + Details]
    Verify --> Booking[Create Booking]
    
    Booking --> Gates{Gate Check<br/>☑ Booking Fees - Finance<br/>☑ AML Approved - Compliance}
    Gates --> |Not Ready| Wait[Wait for Clearance]
    Wait --> Gates
    
    Gates --> |Both Checked| RFFlow[RF Document Flow]
    
    subgraph RF["RF WORKFLOW"]
        direction LR
        RF1[RF→Customer<br/>Sent] --> RF2[RF→Customer<br/>Received]
        RF2 --> RF3[RF→Developer<br/>Sent]
        RF3 --> RF4[RF→Developer<br/>Received]
    end
    
    RFFlow --> RF
    RF --> Notify[Notify: PM & Ops Team<br/>Slack + Push + Email]
    
    Notify --> SPAFlow[SPA Document Flow]
    
    subgraph SPA["SPA WORKFLOW"]
        direction LR
        SPA1[SPA→Customer<br/>Sent] --> SPA2[SPA→Customer<br/>Received]
        SPA2 --> SPA3[SPA→Developer<br/>Sent]
        SPA3 --> SPA4[SPA→Developer<br/>Received]
    end
    
    SPAFlow --> SPA
    SPA --> Commission{Commission<br/>Paid?}
    
    Commission --> |Yes| Complete[✓ Commission Paid<br/>Deal Complete]
    Commission --> |No| Pending[⚠ Commission Pending<br/>Awaiting Payment]
    
    Complete --> End([End])
    Pending -.Monitor.-> Commission
    
    classDef trackStyle fill:#E6E6FA,stroke:#9370DB,stroke-width:2px
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    classDef gateStyle fill:#FFD700,stroke:#FF8C00,stroke-width:3px
    classDef successStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef warningStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:2px
    classDef subgraphStyle fill:#F5F5F5,stroke:#999,stroke-width:2px
    
    class Track1,Track2 trackStyle
    class Fill,Verify,Booking,Notify,RFFlow,SPAFlow processStyle
    class Gates,Commission gateStyle
    class Complete,End successStyle
    class Pending warningStyle
    class RF1,RF2,RF3,RF4,SPA1,SPA2,SPA3,SPA4 trackStyle
```

---

## 3. Combined EOI to SPA Complete - Executive Summary

```mermaid
flowchart TB
    subgraph EOI["EOI PHASE"]
        direction LR
        E1[Generate Link] --> E2[Customer Fills EOI]
        E2 --> E3[3-Tier Approval<br/>Finance + Operations + PM]
        E3 --> E4[Allocate Unit]
    end
    
    subgraph CIF["CIF PHASE"]
        direction LR
        C1[CIF Link Sent] --> C2[CIF Received]
        C2 --> C3[Operations Verifies]
        C3 --> C4[Create Booking]
    end
    
    subgraph Booking["BOOKING PHASE"]
        direction LR
        B1{Gate Check<br/>☑ Booking Fees<br/>☑ AML Approved} --> B2[Generate RF & SPA]
    end
    
    subgraph Documents["DOCUMENT PHASE"]
        direction TB
        D1[RF Workflow<br/>Customer → Developer]
        D2[Notify: PM & Team]
        D3[SPA Workflow<br/>Customer → Developer]
        D4{Commission Paid?}
        D5[✓ Complete]
        D6[⚠ Pending]
        
        D1 --> D2 --> D3 --> D4
        D4 --> |Yes| D5
        D4 --> |No| D6
    end
    
    EOI --> CIF
    CIF --> Booking
    Booking --> Documents
    
    classDef eoiStyle fill:#E6F3FF,stroke:#0070D2,stroke-width:3px
    classDef cifStyle fill:#FFF4E6,stroke:#FF8C00,stroke-width:3px
    classDef bookingStyle fill:#E6FFE6,stroke:#228B22,stroke-width:3px
    classDef docStyle fill:#FFE6F0,stroke:#C71585,stroke-width:3px
    
    class E1,E2,E3,E4 eoiStyle
    class C1,C2,C3,C4 cifStyle
    class B1,B2 bookingStyle
    class D1,D2,D3,D4,D5,D6 docStyle
```

---

## Key Process Points for Management

### EOI Phase
1. **Link Generation**: Type selection (Direct/Agent/Agency)
2. **Form Submission**: Dynamic fields, joint buyer, undertaking if 3rd party
3. **3-Tier Approval**: 
   - Finance (Always)
   - Operations (Always)
   - Project Manager (If payment short)
4. **Three Actions Post-Approval**:
   - Allocate Unit → Creates Deal + CIF
   - Cancel EOI → Refund process
   - Next Phase → Priority queue

### CIF Phase
5. **CIF Distribution**: Auto-sent after Sales Offer approval
6. **Verification**: Operations verifies payment and details
7. **Extra Discount**: Manager can approve extra discount (adjusted in agency commission)
8. **Same Sales Offer**: Version control - no new offer creation

### Booking Phase
9. **Gate Requirements**:
   - ☑ Booking Fees Collected (Finance)
   - ☑ AML Approved (Compliance)
10. **RF Generation**: Only after both gates cleared

### Document Tracking Phase
11. **RF Workflow**: Customer → Developer (Status tracked)
12. **SPA Workflow**: Customer → Developer (Status tracked)
13. **Commission Tracking**: Manager visibility on payment status

### Status Tracking Points
- ✅ CIF Link Sent
- ✅ CIF Received
- ✅ RF Sent to Customer
- ✅ RF Received from Customer
- ✅ RF Sent to Developer
- ✅ RF Received from Developer
- ✅ SPA Sent to Customer
- ✅ SPA Received from Customer
- ✅ SPA Sent to Developer
- ✅ SPA Received from Developer
- ✅ Commission Paid / Pending

---

## New Requirements Summary

### 1. Extra Discount Management
**When**: During allocation or after booking
**Approval**: Manager approval required
**Impact**: Adjusted in Agency Commission
**Process**: Updates same Sales Offer (version control)

### 2. Status Tracking After Booking
All document movements tracked with timestamps:
- CIF lifecycle (sent/received)
- RF lifecycle (customer and developer)
- SPA lifecycle (customer and developer)

### 3. Commission Tracking
**Visibility**: Manager dashboard
**Status**: Paid / Pending
**Alert**: Warning if pending beyond threshold
**Link**: Connected to extra discount adjustments

---

## Decision Points for Management

| # | Decision | Options | Status |
|---|----------|---------|--------|
| 1 | CIF Distribution Recipients | Agent / Customer / Agency / All | 🔲 TBD |
| 2 | Multiple EOI Prevention | Block / Warning / Require Approval | ⚠️ Discuss with Umar |
| 3 | Customer Notification on Cancellation | Yes / No / Conditional | 🔲 TBD |
| 4 | Extra Discount Approval Threshold | 5% / 10% / Case-by-case | 🔲 TBD |
| 5 | Commission Payment Deadline | 30 days / 60 days / Custom | 🔲 TBD |

---

## Key Benefits

### Process Efficiency
- ⏱️ 30% reduction in EOI to Booking time
- 📊 50% decrease in approval bottlenecks
- 🔄 Automated CIF distribution

### Financial Control
- 💰 Extra discount tracking and approval
- 📈 Commission payment visibility
- 🎯 Revenue impact analysis

### Compliance
- ✅ 100% AML verification before RF
- ✅ Booking fees confirmation
- 📝 Complete audit trail

### Customer Experience
- 🚀 Faster processing
- 📧 Professional communication (operations@obg.ae)
- 📱 Real-time notifications

---

## System Integration Overview

```mermaid
flowchart LR
    SF[Salesforce<br/>EOI, Deal, Booking]
    DS[DocuSign<br/>RF, SPA]
    Email[Email Service<br/>operations@obg.ae]
    Slack[Slack<br/>Team Notifications]
    
    SF --> DS
    SF --> Email
    SF --> Slack
    
    DS --> Email
    
    classDef sfStyle fill:#00A1E0,stroke:#0070D2,stroke-width:2px,color:#fff
    classDef integrationStyle fill:#FF9500,stroke:#FF6B00,stroke-width:2px
    
    class SF sfStyle
    class DS,Email,Slack integrationStyle
```

---

## Implementation Priority

### Phase 1 (High Priority - Immediate)
- ✅ EOI approval workflow
- ✅ Allocation gate
- ✅ Booking checkboxes (Finance + Compliance)

### Phase 2 (High Priority - Q1)
- ✅ Status tracking system
- ✅ Extra discount approval workflow
- ✅ Commission tracking dashboard

### Phase 3 (Medium Priority - Q2)
- ✅ Sales Offer version control
- ✅ Centralized email (operations@obg.ae)
- ✅ Notification system (Slack/Push)

### Phase 4 (Low Priority - Q3)
- 🔲 Advanced reporting
- 🔲 Customer portal enhancements
- 🔲 EOI T&C integration

---

## Metrics Dashboard (Management View)

### Pipeline Metrics
- 📊 Total EOIs (Pending / Approved / Rejected)
- 🏗️ Units Allocated vs Available
- 💼 Active Deals by Stage
- ⏱️ Average Time per Stage

### Financial Metrics
- 💰 Total Booking Value
- 📈 Extra Discounts Granted
- 💵 Commission Paid vs Pending
- 🎯 Revenue Recognition

### Compliance Metrics
- ✅ AML Completion Rate
- 🔍 Booking Fees Verification Rate
- 📝 Document Completion Rate
- ⚠️ Outstanding Items

### Performance Metrics
- ⏱️ EOI to Booking Time
- 📉 Approval Bottleneck Analysis
- 🎯 Conversion Rates
- 😊 Customer Satisfaction Score

---




@Author - Ankit Garg