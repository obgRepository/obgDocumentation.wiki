Welcome to the obgDocumentation wiki!# EOI and CIF Process - Requirements and Flow Documentation

## Document Overview
This document outlines the comprehensive requirements for the Expression of Interest (EOI) and Customer Information Form (CIF) processes, including approval workflows, validation rules, and system automation requirements.

---

## Table of Contents
1. [Process Flow Overview](#process-flow-overview)
2. [EOI Link Generation](#eoi-link-generation)
3. [EOI Form Submission](#eoi-form-submission)
4. [EOI Approval Workflow](#eoi-approval-workflow)
5. [Unit Allocation Process](#unit-allocation-process)
6. [CIF and Deal Management](#cif-and-deal-management)
7. [Booking and RF Generation](#booking-and-rf-generation)
8. [Technical Requirements](#technical-requirements)

---

## Process Flow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EOI TO BOOKING PROCESS FLOW                        │
└─────────────────────────────────────────────────────────────────────────────┘

PHASE 1: EOI GENERATION AND SUBMISSION
┌──────────────────┐
│ Generate EOI Link│
│                  │
│ Type Selection:  │
│ • Direct         │
│ • Via Agency     │
│                  │
│ OBG Agent:       │
│ (Auto-populated) │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Customer Fills  │
│    EOI Form      │
│                  │
│ • Preferences    │
│ • Joint Buyer?   │
│ • Payment Info   │
│ • Agency (if req)│
│ • Undertaking    │
│   (if 3rd party) │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  EOI Submitted   │
└────────┬─────────┘
         │
         ↓

PHASE 2: APPROVAL WORKFLOW (Parallel Processing)
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐     │
│  │     FINANCE      │    │   OPERATIONS     │    │ PROJECT MANAGER  │     │
│  │     APPROVAL     │    │     APPROVAL     │    │    APPROVAL      │     │
│  │                  │    │                  │    │                  │     │
│  │ • Payment        │    │ • Details        │    │ • Required ONLY  │     │
│  │   Verification   │    │   Verification   │    │   if Amount <    │     │
│  │ • Always         │    │ • Always         │    │   EOI Required   │     │
│  │   Required       │    │   Required       │    │   Amount         │     │
│  └────────┬─────────┘    └────────┬─────────┘    └────────┬─────────┘     │
│           │                       │                       │                │
│           └───────────────────────┴───────────────────────┘                │
│                                   │                                        │
└───────────────────────────────────┼────────────────────────────────────────┘
                                    ↓
                          ┌──────────────────┐
                          │   ALL APPROVALS  │
                          │     RECEIVED     │
                          └────────┬─────────┘
                                   │
                                   ↓

PHASE 3: UNIT ALLOCATION
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                               │
│  User Actions Available on Approved EOI:                                     │
│                                                                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────┐        │
│  │ ALLOCATE UNIT   │  │   CANCEL EOI    │  │ EOI FOR NEXT PHASE   │        │
│  │                 │  │                 │  │                      │        │
│  │ • Select Unit   │  │ • Fill Form     │  │ • Put EOI on Hold    │        │
│  │ • Creates Deal  │  │ • Notify Finance│  │ • Priority for       │        │
│  │ • Generates CIF │  │   for Refund    │  │   Next Phase         │        │
│  └────────┬────────┘  └─────────────────┘  └──────────────────────┘        │
│           │                                                                  │
└───────────┼──────────────────────────────────────────────────────────────────┘
            │
            ↓
┌──────────────────┐
│  Deal Created    │
│  CIF Generated   │
└────────┬─────────┘
         │
         ↓

PHASE 4: CIF SUBMISSION AND VERIFICATION
┌──────────────────┐
│  Sales Offer     │
│    Approved      │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  CIF Link Sent   │
│  to Customer/    │
│  Agent/Agency    │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Customer Fills  │
│      CIF         │
└────────┬─────────┘
         │
         ↓
┌──────────────────┐
│  Operations      │
│  Verifies        │
│  • Payment       │
│  • Details       │
└────────┬─────────┘
         │
         ↓

PHASE 5: BOOKING AND RF GENERATION
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                               │
│  ┌──────────────────┐    ┌──────────────────┐                               │
│  │     FINANCE      │    │   COMPLIANCE     │                               │
│  │                  │    │                  │                               │
│  │ ☑ Booking Fees   │    │ ☑ AML Approved   │                               │
│  │   Collected      │    │                  │                               │
│  └────────┬─────────┘    └────────┬─────────┘                               │
│           │                       │                                          │
│           └───────────────────────┘                                          │
│                       │                                                      │
└───────────────────────┼──────────────────────────────────────────────────────┘
                        ↓
              ┌──────────────────┐
              │  Operations      │
              │  Creates Booking │
              └────────┬─────────┘
                       │
                       ↓
              ┌──────────────────┐
              │  Generate RF     │
              │  (Based on       │
              │   Conditions)    │
              └────────┬─────────┘
                       │
                       ↓
              ┌──────────────────┐
              │  RF Sent via     │
              │  operations@     │
              │  obg.ae          │
              │  (DocuSign)      │
              └────────┬─────────┘
                       │
                       ↓
              ┌──────────────────┐
              │  RF Signed       │
              │                  │
              │  Notify:         │
              │  • Project Mgr   │
              │  • Ops Team      │
              │    (Slack/Push)  │
              └──────────────────┘
```

---

## EOI Link Generation

### Requirement 1: Common EOI Link Generation Form

**Purpose:** Standardize the EOI link generation process with proper categorization.

**Fields Required:**

1. **Type Selection** (Mandatory)
   - Question: "Are you being assisted by?"
   - Options:
     - OBG Agent
     - External Agency
     - Direct (Self)

2. **OBG Agent Field**
   - Auto-populated with current user
   - Editable (user can change if needed)
   - Always visible

3. **Agency Information** (Conditional)
   - Show/Hide based on Type Selection
   - If "External Agency" selected → Show agency fields (Mandatory)
   - If "OBG Agent" or "Direct" → Hide agency fields

**Implementation Notes:**
- Form should be accessible from a central location
- Generate unique EOI link for tracking
- Link should include embedded information about type and agent

---

## EOI Form Submission

### Requirement 2: Dynamic Form Based on Type Selection

**Behavior:**
- Agency details should NOT be mandatory by default
- Form dynamically shows/hides fields based on link generation selection
- Clear indication of required vs optional fields

### Requirement 6: Updated Field Labels

**Changes:**
- ~~"Unit Information"~~ → **"Preferences"**
- This better reflects the nature of information being collected

### Requirement 10: Conditional Section Display

**Joint Buyer Section:**
- Only display if joint buyer is indicated
- Clean PDF generation without empty sections

### Requirement 12: Joint Buyer Question

**New Field:**
- "Is there a joint buyer involved?" (Yes/No)
- Drives conditional display of joint buyer section
- Impacts approval workflow if applicable

### Requirement 8: Undertaking Letter

**Conditional Mandatory Field:**
- **Trigger:** Payer Type = "Third Party"
- **Action:** Undertaking letter becomes mandatory
- **Validation:** Cannot submit EOI without undertaking if third party payer

### Requirement 9: PDF Generation - Signature Removal

**Changes to EOI PDF:**
- Remove duplicate signature field from Page 1
- Maintain signature requirements on appropriate pages only

### Requirement 7: Future Enhancement - Terms and Conditions

**Planned Update:**
- Update EOI form to match manual PDF format
- Include terms and conditions section
- Require acceptance/agreement during EOI submission
- Electronic signature capture

---

## EOI Approval Workflow

### Three-Tier Approval System

#### Requirement 4: Finance Approval (ALWAYS REQUIRED)

**Trigger:** Every EOI submission

**Validation Points:**
- Payment receipt verification
- Amount validation
- Payment method confirmation
- Bank details verification

**Outcome:**
- Approve: Moves to next step
- Reject: Returns to customer with reason

---

#### Requirement 5: Operations Approval (ALWAYS REQUIRED)

**Trigger:** Every EOI submission

**Validation Points:**
- Detail verification
- Documentation completeness
- Data accuracy
- Compliance with requirements

**Outcome:**
- Approve: Moves to next step
- Reject: Returns to customer with reason

---

#### Requirement 3: Project Manager Approval (CONDITIONAL)

**Trigger Condition:**
```
IF Amount Deposited < EOI Required Amount
THEN Project Manager Approval Required
ELSE Skip this step
```

**Validation Points:**
- Review payment shortfall
- Assess customer commitment
- Business decision on proceeding
- Risk evaluation

**Outcome:**
- Approve: Proceed with reduced amount
- Reject: Request full payment or reject EOI

---

### Approval Flow Logic

```
EOI Submitted
    ↓
Finance Approval (Always) → Approved? → No → Reject EOI
    ↓ Yes
Operations Approval (Always) → Approved? → No → Reject EOI
    ↓ Yes
Check Payment Amount
    ↓
Amount < Required? → Yes → Project Manager Approval → Approved? → No → Reject EOI
    ↓ No                                                    ↓ Yes
EOI FULLY APPROVED ←────────────────────────────────────────┘
```

---

## Unit Allocation Process

### Requirement 11: Allocation Gate

**Rule:** 
```
IF EOI.Status != "Approved"
THEN Block Unit Allocation
ELSE Allow Unit Allocation
```

**Enforcement:**
- Disable "Allocate Unit" button until approved
- System validation on allocation attempt
- Clear messaging to user about approval status

### Requirement 13.1: Allocate Unit Button

**Functionality:**

1. **Unit Selection**
   - Display available units for the specific project
   - Filter by preferences indicated in EOI
   - Show unit details (type, size, price, floor, etc.)
   - Allow selection of one unit

2. **Allocation Action**
   - Create Deal record
   - Link Deal to EOI
   - Link Deal to selected Unit
   - Update Unit status
   - Generate CIF automatically

3. **CIF Distribution** (After Sales Offer Approval)
   - Send link to: **[TO BE DECIDED]**
     - Option A: OBG Agent
     - Option B: Customer directly
     - Option C: External Agency
     - Option D: All of the above
   - Email notification with CIF link
   - Deadline for CIF completion

**Important Note - Requirement 13.1.1:**
> **ALLOCATION PROCESS DISCUSSION NEEDED WITH UMAR**
> 
> **Issue Identified:** Customers are submitting multiple EOIs for the same project
> 
> **Concerns:**
> - Potential for manipulation
> - Multiple EOIs blocking inventory
> - Unfair advantage scenarios
> - Resource wastage
> 
> **Discussion Points:**
> - Should system prevent multiple EOIs per customer per project?
> - Grace period for duplicate EOI detection?
> - Automatic merging/cancellation of duplicate EOIs?
> - Warning system for users?
> - Approval requirement for second EOI from same customer?

---

### Requirement 13.2: Cancel EOI Button

**Functionality:**

1. **Cancellation Form**
   - Reason for cancellation (dropdown + text)
   - Additional comments
   - Confirmation checkbox
   - Date of cancellation request

2. **Upon Submission**
   - Update EOI Status to "Cancelled"
   - Trigger notification to Finance team
   - Initiate refund process workflow
   - **[TO BE DECIDED]** Customer notification
   - Release any allocated unit (if applicable)
   - Audit trail of cancellation

3. **Refund Workflow**
   - Finance receives cancellation notification
   - Finance processes refund per company policy
   - Track refund status
   - Update EOI record with refund details

---

### Requirement 13.3: EOI for Next Phase Button

**Functionality:**

1. **Action**
   - Update EOI Status to "On Hold - Next Phase"
   - Add priority flag for next phase
   - Timestamp the request
   - Notify relevant stakeholders

2. **Next Phase Priority**
   - When next phase launches, system identifies priority EOIs
   - Automatic notification to customer
   - Priority allocation window
   - Maintained customer data for quick processing

3. **Benefits**
   - Customer retains interest without losing payment
   - Company maintains customer pipeline
   - Better phase planning and forecasting
   - Reduced cancellation requests

---

## CIF and Deal Management

### Requirement 14: Automated CIF Distribution

**Current State (To Remove):**
- Manual "Send CIF" option from Deal not related to EOI

**New State:**
- Automatic CIF distribution triggered by Sales Offer Approval
- No manual intervention required
- Consistent process for all deals

**Distribution Logic:**
```
IF Sales Offer Status = "Approved"
THEN
    Generate CIF Link
    Send to [TO BE DECIDED: OBG Agent/Customer/Agency]
    Log distribution
    Start tracking timer
    Set follow-up reminders
END IF
```

---

### Requirement 15: Sales Offer Discount Management

**Current Issue:**
- Customer requests additional discount after RF shared
- System generates NEW Sales Offer
- Customer confusion with multiple offers
- Version control issues

**New Requirement:**
- Apply new discount to SAME Sales Offer shared with customer
- Version control within same Sales Offer record
- Audit trail of discount changes
- Customer sees updated version of original offer

**Implementation:**
```
Sales Offer Record Structure:
- Original Discount
- Revised Discount (if any)
- Discount History (related list)
- Current Active Version
- Approval Status per Version
```

**Workflow:**
```
Customer requests discount
    ↓
Sales team updates SAME Sales Offer
    ↓
New approval process (if required)
    ↓
Customer receives updated version with same reference number
    ↓
Clear indication of "Revised Offer"
```

---

### Requirement 16: Sales Offer Status Field

**New Field:** Sales Offer Status (Picklist)

**Values:**
1. **Draft** - Being prepared
2. **Pending Approval** - Submitted for approval
3. **Approved** - Approved and active
4. **Rejected** - Approval rejected
5. **Revised** - Under revision
6. **Expired** - Validity period passed
7. **Superseded** - Replaced by new offer

**Status Transition Rules:**
```
Draft → Pending Approval → Approved → Active
             ↓                ↓
           Rejected        Revised → Pending Approval
                             ↓
                          Expired
```

**Benefits:**
- Clear visibility of offer lifecycle
- Reporting and analytics
- Workflow automation triggers
- Better customer communication

---

## Booking and RF Generation

### Requirement 17: Centralized Email for DocuSign

**Current Issue:**
- RF and SPA sent from personal email addresses
- Customer replies to personal emails
- Scattered communication
- Lack of centralization
- Knowledge loss when employee leaves

**New Requirement:**
- All DocuSign documents sent from: **operations@obg.ae**
- Customer replies come to central inbox
- Team visibility on all communications
- Better tracking and accountability

**Implementation Requirements:**
- Configure DocuSign integration with operations@obg.ae
- Set up email distribution for the team
- Create email response protocols
- Update email templates and signatures
- Train operations team

---

### Requirement 18: RF Signature Notifications

**Trigger:** RF is signed by customer

**Notifications Required:**

1. **Slack Notification**
   - Channel: #operations or project-specific channel
   - Message: "RF signed for [Customer Name] - [Unit Number] - [Project]"
   - Include link to record
   - Tag relevant team members

2. **Push Notification**
   - To: Project Manager
   - To: Associated Project Team Members (Operations)
   - Real-time alert
   - Action required notification

3. **Email Notification**
   - Formal notification
   - Detailed information
   - Attachments of signed documents

**Benefits:**
- Immediate awareness
- Faster processing
- Reduced delays
- Better customer experience
- Team alignment

---

### Requirement 19: Booking Checkboxes and RF Generation Gate

**New Fields on Booking Object:**

#### 19.1: Booking Fees Collected (Checkbox)
- **Owner:** Finance Team
- **Purpose:** Confirm booking fees payment received
- **Validation:** Payment receipt attached/referenced
- **Required for:** RF Generation

#### 19.2: AML Approved (Checkbox)
- **Owner:** Compliance Team
- **Purpose:** Confirm AML (Anti-Money Laundering) clearance
- **Validation:** Compliance checks completed
- **Required for:** RF Generation

**RF Generation Gate Logic:**
```
IF Booking_Fees_Collected = TRUE
   AND AML_Approved = TRUE
THEN
    Enable "Generate RF" button
    Allow RF to be sent to customer/developer
ELSE
    Disable "Generate RF" button
    Display message: "Complete Booking Fees Collection and AML Approval to proceed"
END IF
```

**Validation on RF Send:**
```
BEFORE RF Send:
    IF NOT (Booking_Fees_Collected AND AML_Approved)
    THEN
        Block sending
        Display error message
        Log attempt
    END IF
```

**Benefits:**
- Ensures compliance before RF generation
- Prevents premature document generation
- Clear accountability per department
- Audit trail
- Risk mitigation

---

## Technical Requirements

### System Integrations

1. **Email Integration**
   - Central email account (operations@obg.ae)
   - Email-to-case functionality
   - Automated email templates

2. **DocuSign Integration**
   - Configure sender email
   - Webhook for signature completion
   - Document storage post-signing

3. **Notification System**
   - Slack integration
   - Push notification service
   - Email service
   - In-app notifications

4. **Approval Workflow Engine**
   - Multi-tier approval routing
   - Conditional logic support
   - Email notifications
   - Escalation rules

### Data Model Updates

1. **EOI Object**
   - New fields: Type, Joint Buyer, Status transitions
   - New approval fields: Finance, Operations, PM
   - Enhanced tracking fields

2. **Sales Offer Object**
   - Status field (picklist)
   - Version control fields
   - Discount history related list

3. **Booking Object**
   - Booking Fees Collected (checkbox)
   - AML Approved (checkbox)
   - Validation rules

4. **Deal Object**
   - Enhanced EOI relationship
   - CIF status tracking

### Automation Requirements

1. **Process Builder / Flow**
   - EOI approval routing
   - Automatic CIF generation and distribution
   - Email notifications
   - Status updates

2. **Validation Rules**
   - RF generation gate
   - Mandatory field enforcement
   - Data quality checks

3. **Email Alerts**
   - Approval requests
   - Status changes
   - Document signatures
   - Cancellation notifications

### Reporting Requirements

1. **EOI Dashboard**
   - Pipeline by status
   - Approval bottlenecks
   - Time in each stage
   - Conversion rates

2. **Sales Offer Tracking**
   - Offers by status
   - Discount analysis
   - Approval time metrics

3. **Booking Metrics**
   - Time to booking completion
   - Bottleneck identification
   - Compliance metrics

---

## Implementation Phases

### Phase 1: EOI Enhancement (Priority: High)
- ✅ EOI link generation form
- ✅ Dynamic form based on type
- ✅ Joint buyer question
- ✅ Undertaking validation
- ✅ PDF updates (signature removal, conditional sections)

### Phase 2: Approval Workflow (Priority: High)
- ✅ Finance approval (always)
- ✅ Operations approval (always)
- ✅ PM approval (conditional)
- ✅ Approval routing logic
- ✅ Notification system

### Phase 3: Unit Allocation (Priority: High)
- ✅ Allocation gate enforcement
- ✅ Three button implementation
- ⚠️ Discuss with Umar: Multiple EOI issue
- ✅ CIF auto-generation
- 🔲 Decide CIF distribution recipients

### Phase 4: Sales Offer Enhancement (Priority: Medium)
- ✅ Status field implementation
- ✅ Discount management (same offer revision)
- ✅ Remove manual CIF sending
- ✅ Auto-distribution post approval

### Phase 5: Booking and RF (Priority: High)
- ✅ Booking checkboxes
- ✅ RF generation gate
- ✅ Central email configuration
- ✅ DocuSign integration update
- ✅ Notification system (Slack/Push)

### Phase 6: Future Enhancements (Priority: Low)
- 🔲 EOI form T&C integration
- 🔲 Enhanced reporting
- 🔲 Customer portal improvements

---

## Open Questions / To Be Decided

1. **CIF Distribution Recipients** (Req 13.1 & 14)
   - OBG Agent?
   - Customer directly?
   - External Agency?
   - All of the above?
   - **Decision needed:** ___________________

2. **Customer Notification on EOI Cancellation** (Req 13.2)
   - Should customer receive automatic notification?
   - What information should be included?
   - **Decision needed:** ___________________

3. **Multiple EOI Prevention** (Req 13.1.1)
   - System should block duplicate EOIs?
   - Warning only?
   - Approval required for second EOI?
   - **Requires discussion with Umar**

4. **Discount Approval Threshold** (Req 15)
   - What discount % requires new approval?
   - Who approves revised discounts?
   - **Decision needed:** ___________________

---

## Success Metrics

### Process Efficiency
- Reduce EOI to Booking time by 30%
- Decrease approval bottleneck time by 50%
- Eliminate manual CIF sending errors

### Compliance
- 100% AML check completion before RF
- 100% booking fees verification
- Complete audit trail for all transactions

### Customer Experience
- Faster response times
- Clearer communication
- Reduced confusion with single sales offer
- Professional communication via central email

### Data Quality
- Reduction in duplicate EOIs
- Complete and accurate information capture
- Better reporting and forecasting

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-03 | System Analyst | Initial draft with all requirements |

---

## Approval Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Operations Manager | | | |
| IT Manager | | | |
| Compliance Officer | | | |
| Finance Manager | | | |

---

**End of Document**


