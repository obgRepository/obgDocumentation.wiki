# EOI to Booking Process - Flowchart Diagram

## How to Use This Diagram

This file contains a **Mermaid diagram** that can be:
1. **Viewed directly** in GitHub, GitLab, or any Mermaid-compatible markdown viewer
2. **Imported into LucidChart** using the Mermaid import feature
3. **Converted to image** using online tools like https://mermaid.live
4. **Embedded in Confluence** or other documentation platforms

---

## Complete EOI to Booking Process Flow

```mermaid
flowchart TD
    Start([Start: Generate EOI Link]) --> EOIGen[EOI Link Generation Form]
    
    EOIGen --> TypeQ{Type Selection}
    TypeQ --> |Direct| AgentField[OBG Agent Auto-populated]
    TypeQ --> |OBG Agent| AgentField
    TypeQ --> |External Agency| AgentField
    
    AgentField --> ShowAgency{Type = External Agency?}
    ShowAgency --> |Yes| AgencyFields[Show Agency Fields - Mandatory]
    ShowAgency --> |No| HideAgency[Hide Agency Fields]
    
    AgencyFields --> LinkGen[Generate Unique EOI Link]
    HideAgency --> LinkGen
    
    LinkGen --> SendLink[Send Link to Customer]
    SendLink --> CustFill[Customer Fills EOI Form]
    
    CustFill --> JointBuyer{Joint Buyer Involved?}
    JointBuyer --> |Yes| ShowJoint[Show Joint Buyer Section]
    JointBuyer --> |No| HideJoint[Hide Joint Buyer Section]
    
    ShowJoint --> PayerType{Payer Type?}
    HideJoint --> PayerType
    
    PayerType --> |Third Party| UndertakingReq[Undertaking Letter - MANDATORY]
    PayerType --> |Self/Joint| NoUndertaking[No Undertaking Required]
    
    UndertakingReq --> EOISubmit[EOI Submitted]
    NoUndertaking --> EOISubmit
    
    EOISubmit --> StartApproval[Start Approval Process]
    
    %% Approval Process
    StartApproval --> FinanceApproval[Finance Approval Process]
    
    FinanceApproval --> FinanceReview{Finance Reviews Payment}
    FinanceReview --> |Approved| OpsApproval[Operations Approval Process]
    FinanceReview --> |Rejected| FinanceReject[EOI Rejected by Finance]
    
    FinanceReject --> NotifyCustReject1[Notify Customer - Rejection]
    NotifyCustReject1 --> End1([End: EOI Rejected])
    
    OpsApproval --> OpsReview{Operations Reviews Details}
    OpsReview --> |Approved| CheckAmount{Amount Deposited < EOI Required?}
    OpsReview --> |Rejected| OpsReject[EOI Rejected by Operations]
    
    OpsReject --> NotifyCustReject2[Notify Customer - Rejection]
    NotifyCustReject2 --> End2([End: EOI Rejected])
    
    CheckAmount --> |Yes - Short Payment| PMApproval[Project Manager Approval Required]
    CheckAmount --> |No - Full Payment| EOIApproved[EOI FULLY APPROVED]
    
    PMApproval --> PMReview{PM Reviews & Decides}
    PMReview --> |Approved| EOIApproved
    PMReview --> |Rejected| PMReject[EOI Rejected by PM]
    
    PMReject --> NotifyCustReject3[Notify Customer - Rejection]
    NotifyCustReject3 --> End3([End: EOI Rejected])
    
    %% Post Approval Actions
    EOIApproved --> EnableButtons[Enable Action Buttons]
    
    EnableButtons --> UserAction{User Selects Action}
    
    UserAction --> |Allocate Unit| AllocateFlow[Allocate Unit Process]
    UserAction --> |Cancel EOI| CancelFlow[Cancel EOI Process]
    UserAction --> |Next Phase| NextPhaseFlow[EOI for Next Phase]
    
    %% Cancel Flow
    CancelFlow --> CancelForm[Fill Cancellation Form]
    CancelForm --> CancelSubmit[Submit Cancellation]
    CancelSubmit --> UpdateEOICancel[Update EOI Status: Cancelled]
    UpdateEOICancel --> NotifyFinanceRefund[Notify Finance Team for Refund]
    NotifyFinanceRefund --> ReleaseUnit{Unit Allocated?}
    ReleaseUnit --> |Yes| ReleaseUnitAction[Release Unit]
    ReleaseUnit --> |No| SkipRelease[No Unit to Release]
    ReleaseUnitAction --> EndCancel([End: EOI Cancelled])
    SkipRelease --> EndCancel
    
    %% Next Phase Flow
    NextPhaseFlow --> UpdateEOIHold[Update EOI Status: On Hold - Next Phase]
    UpdateEOIHold --> SetPriority[Set Priority Flag for Next Phase]
    SetPriority --> NotifyStakeholders[Notify Stakeholders]
    NotifyStakeholders --> EndNextPhase([End: EOI On Hold for Next Phase])
    
    %% Allocate Unit Flow
    AllocateFlow --> SelectUnit[User Selects Available Unit]
    SelectUnit --> CreateDeal[Create Deal Record]
    CreateDeal --> LinkDealEOI[Link Deal to EOI]
    LinkDealEOI --> UpdateUnitStatus[Update Unit Status]
    UpdateUnitStatus --> GenerateCIF[Auto-Generate CIF]
    GenerateCIF --> WaitSO[Wait for Sales Offer Approval]
    
    WaitSO --> SOApprovalCheck{Sales Offer Approved?}
    SOApprovalCheck --> |Yes| SendCIF[Auto-Send CIF Link]
    SOApprovalCheck --> |No| WaitSO
    
    SendCIF --> CIFRecipient{Send To: Agent/Customer/Agency}
    CIFRecipient --> NotifyCIF[Email Notification with CIF Link]
    
    NotifyCIF --> CustomerCIF[Customer Fills CIF]
    CustomerCIF --> CIFSubmitted[CIF Submitted]
    
    %% CIF Verification
    CIFSubmitted --> OpsVerify[Operations Verifies]
    OpsVerify --> VerifyPayment[Verify Payment]
    VerifyPayment --> VerifyDetails[Verify Details]
    VerifyDetails --> CIFVerified{CIF Verified?}
    
    CIFVerified --> |Yes| CheckDiscount{Customer Requests Additional Discount?}
    CIFVerified --> |No| RequestCorrection[Request Corrections]
    
    RequestCorrection --> CustomerCIF
    
    CheckDiscount --> |Yes| UpdateSameSO[Update SAME Sales Offer with New Discount]
    CheckDiscount --> |No| ProceedBooking[Proceed to Booking]
    
    UpdateSameSO --> SOReApproval[Sales Offer Re-Approval]
    SOReApproval --> SOReApprovalCheck{Approved?}
    SOReApprovalCheck --> |Yes| UpdateSOStatus[Update SO Status: Approved - Revised]
    SOReApprovalCheck --> |No| SOReject[Sales Offer Rejected]
    
    SOReject --> Renegotiate{Renegotiate?}
    Renegotiate --> |Yes| UpdateSameSO
    Renegotiate --> |No| EndSOReject([End: Deal Not Proceeding])
    
    UpdateSOStatus --> NotifyCustUpdatedSO[Notify Customer - Updated Offer]
    NotifyCustUpdatedSO --> ProceedBooking
    
    %% Booking Process
    ProceedBooking --> CreateBooking[Operations Creates Booking]
    CreateBooking --> BookingCreated[Booking Record Created]
    
    BookingCreated --> FinanceCheck[Finance Team Reviews]
    FinanceCheck --> CollectBookingFees{Booking Fees Collected?}
    
    CollectBookingFees --> |Yes| CheckFinance[✓ Booking Fees Collected]
    CollectBookingFees --> |No| WaitFinance[Wait for Payment]
    WaitFinance --> FinanceCheck
    
    CheckFinance --> ComplianceCheck[Compliance Team Reviews]
    ComplianceCheck --> AMLCheck{AML Approved?}
    
    AMLCheck --> |Yes| CheckCompliance[✓ AML Approved]
    AMLCheck --> |No| WaitCompliance[Wait for AML Clearance]
    WaitCompliance --> ComplianceCheck
    
    CheckCompliance --> BothChecked{Both Checkboxes Checked?}
    
    BothChecked --> |Yes| EnableRF[Enable Generate RF Button]
    BothChecked --> |No| BlockRF[Block RF Generation]
    
    BlockRF --> DisplayMsg[Display: Complete Requirements First]
    DisplayMsg --> CheckFinance
    
    EnableRF --> GenerateRF[Operations Generates RF]
    GenerateRF --> SendRFDocusign[Send RF via DocuSign]
    
    SendRFDocusign --> CentralEmail[From: operations@obg.ae]
    CentralEmail --> RFSentCustomer[RF Sent to Customer/Developer]
    
    RFSentCustomer --> WaitSignature[Wait for Signature]
    WaitSignature --> RFSigned{RF Signed?}
    
    RFSigned --> |Yes| TriggerNotifications[Trigger Notifications]
    RFSigned --> |No| FollowUp[Follow-up with Customer]
    
    FollowUp --> WaitSignature
    
    TriggerNotifications --> SlackNotif[Slack Notification to Team]
    SlackNotif --> PushNotif[Push Notification to PM & Ops Team]
    PushNotif --> EmailNotif[Email Notification with Details]
    
    EmailNotif --> UpdateRecords[Update All Records]
    UpdateRecords --> ProcessComplete([End: RF Signed - Process Complete])
    
    %% Styling
    classDef approvalStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:2px
    classDef rejectionStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    classDef successStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    classDef decisionStyle fill:#DDA0DD,stroke:#8B008B,stroke-width:2px
    
    class FinanceApproval,OpsApproval,PMApproval,FinanceCheck,ComplianceCheck approvalStyle
    class FinanceReject,OpsReject,PMReject,SOReject,NotifyCustReject1,NotifyCustReject2,NotifyCustReject3 rejectionStyle
    class EOIApproved,ProcessComplete,CIFVerified,EnableRF successStyle
    class EOIGen,CustFill,CreateDeal,GenerateCIF,CreateBooking,GenerateRF processStyle
    class TypeQ,ShowAgency,JointBuyer,PayerType,FinanceReview,OpsReview,CheckAmount,PMReview,UserAction decisionStyle
```

---

## Approval Workflow - Detailed View

```mermaid
flowchart TD
    Start([EOI Submitted]) --> Parallel[Parallel Approval Process Starts]
    
    Parallel --> Finance[Finance Approval]
    Parallel --> Operations[Operations Approval]
    
    Finance --> F1[Review Payment Receipt]
    F1 --> F2[Verify Amount]
    F2 --> F3[Confirm Payment Method]
    F3 --> F4[Validate Bank Details]
    F4 --> FDecision{Approve?}
    
    FDecision --> |Yes| FApproved[✓ Finance Approved]
    FDecision --> |No| FReject[✗ Finance Rejected]
    
    Operations --> O1[Verify Details]
    O1 --> O2[Check Documentation]
    O2 --> O3[Validate Data Accuracy]
    O3 --> O4[Confirm Compliance]
    O4 --> ODecision{Approve?}
    
    ODecision --> |Yes| OApproved[✓ Operations Approved]
    ODecision --> |No| OReject[✗ Operations Rejected]
    
    FApproved --> CheckBoth{Both Approved?}
    OApproved --> CheckBoth
    
    FReject --> Rejected[EOI Rejected]
    OReject --> Rejected
    
    CheckBoth --> |Yes| CheckAmount{Amount < Required?}
    CheckBoth --> |No| Rejected
    
    CheckAmount --> |Yes| PMApproval[Project Manager Approval Required]
    CheckAmount --> |No| FullyApproved[EOI Fully Approved]
    
    PMApproval --> PM1[Review Payment Shortfall]
    PM1 --> PM2[Assess Customer Commitment]
    PM2 --> PM3[Evaluate Risk]
    PM3 --> PMDecision{Approve?}
    
    PMDecision --> |Yes| FullyApproved
    PMDecision --> |No| Rejected
    
    FullyApproved --> End([EOI Ready for Allocation])
    Rejected --> End2([EOI Process Stopped])
    
    classDef approvalStyle fill:#90EE90,stroke:#228B22,stroke-width:3px
    classDef rejectionStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:3px
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    
    class FApproved,OApproved,FullyApproved,End approvalStyle
    class FReject,OReject,Rejected,End2 rejectionStyle
    class Finance,Operations,PMApproval processStyle
```

---

## Unit Allocation - Three Actions View

```mermaid
flowchart TD
    Start([EOI Approved]) --> Display[Display Three Action Buttons]
    
    Display --> Action1[Button 1: Allocate Unit]
    Display --> Action2[Button 2: Cancel EOI]
    Display --> Action3[Button 3: EOI for Next Phase]
    
    %% Allocate Unit Path
    Action1 --> A1[Select Available Unit from Project]
    A1 --> A2[Display Unit Details]
    A2 --> A3[User Confirms Selection]
    A3 --> A4[Create Deal Record]
    A4 --> A5[Link: Deal ↔ EOI ↔ Unit]
    A5 --> A6[Update Unit Status: Allocated]
    A6 --> A7[Auto-Generate CIF]
    A7 --> A8[Wait for Sales Offer Approval]
    A8 --> A9{Sales Offer Approved?}
    A9 --> |Yes| A10[Auto-Send CIF Link]
    A9 --> |No| A8
    A10 --> A11[To: Agent/Customer/Agency]
    A11 --> EndA([Proceed to CIF Process])
    
    %% Cancel EOI Path
    Action2 --> B1[Open Cancellation Form]
    B1 --> B2[Select Reason for Cancellation]
    B2 --> B3[Add Comments]
    B3 --> B4[Confirm Cancellation]
    B4 --> B5[Update EOI Status: Cancelled]
    B5 --> B6[Notify Finance for Refund]
    B6 --> B7{Was Unit Allocated?}
    B7 --> |Yes| B8[Release Unit - Make Available]
    B7 --> |No| B9[No Unit to Release]
    B8 --> B10[Create Audit Trail]
    B9 --> B10
    B10 --> B11[Refund Process Initiated]
    B11 --> EndB([End: EOI Cancelled])
    
    %% Next Phase Path
    Action3 --> C1[Update EOI Status: On Hold]
    C1 --> C2[Add Status: Next Phase Priority]
    C2 --> C3[Timestamp Request]
    C3 --> C4[Set Priority Flag]
    C4 --> C5[Notify Project Manager]
    C5 --> C6[Notify Sales Team]
    C6 --> C7[Add to Next Phase Pipeline]
    C7 --> C8[Maintain Customer Data]
    C8 --> C9[When Next Phase Launches...]
    C9 --> C10[Auto-Notify Customer]
    C10 --> C11[Provide Priority Allocation]
    C11 --> EndC([End: Ready for Next Phase])
    
    classDef allocateStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef cancelStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    classDef nextPhaseStyle fill:#FFD700,stroke:#FF8C00,stroke-width:2px
    
    class Action1,A1,A2,A3,A4,A5,A6,A7,A10,EndA allocateStyle
    class Action2,B1,B2,B3,B4,B5,B6,B8,EndB cancelStyle
    class Action3,C1,C2,C3,C4,C5,C6,C7,C10,C11,EndC nextPhaseStyle
```

---

## Booking and RF Generation Gate

```mermaid
flowchart TD
    Start([CIF Verified & Approved]) --> CreateBooking[Operations Creates Booking]
    
    CreateBooking --> BookingRecord[Booking Record Created]
    
    BookingRecord --> ParallelChecks[Two Required Checks]
    
    ParallelChecks --> FinanceTrack[Finance Track]
    ParallelChecks --> ComplianceTrack[Compliance Track]
    
    %% Finance Track
    FinanceTrack --> F1[Finance Team Reviews]
    F1 --> F2[Verify Booking Fees Payment]
    F2 --> F3{Booking Fees Received?}
    F3 --> |Yes| F4[Attach Payment Receipt]
    F3 --> |No| F5[Wait for Payment]
    F5 --> F1
    F4 --> F6[Check Checkbox: Booking Fees Collected]
    F6 --> F7[✓ Finance Check Complete]
    
    %% Compliance Track
    ComplianceTrack --> C1[Compliance Team Reviews]
    C1 --> C2[Run AML Checks]
    C2 --> C3[Verify Customer Identity]
    C3 --> C4[Check Sanctions Lists]
    C4 --> C5{AML Clearance?}
    C5 --> |Yes| C6[Document Findings]
    C5 --> |No| C7[Request Additional Info]
    C7 --> C1
    C6 --> C8[Check Checkbox: AML Approved]
    C8 --> C9[✓ Compliance Check Complete]
    
    %% Gate Logic
    F7 --> Gate{Both Checkboxes Checked?}
    C9 --> Gate
    
    Gate --> |Yes - Both Checked| Unlock[🔓 Enable Generate RF Button]
    Gate --> |No - Missing Check| Lock[🔒 RF Button Disabled]
    
    Lock --> ShowMessage[Display: Cannot generate RF<br/>Complete all requirements]
    ShowMessage --> WaitForChecks[Wait for Missing Checks]
    WaitForChecks --> Gate
    
    Unlock --> ValidateAgain[System Validation]
    ValidateAgain --> OpGenerates[Operations User Clicks Generate RF]
    OpGenerates --> RFGenerated[RF Document Generated]
    
    RFGenerated --> SendViaDocusign[Send via DocuSign]
    SendViaDocusign --> CentralEmail[From: operations@obg.ae]
    CentralEmail --> Recipients[To: Customer & Developer]
    
    Recipients --> WaitSign[Wait for Signatures]
    WaitSign --> Signed{All Parties Signed?}
    
    Signed --> |No| FollowUp[Follow-up Reminders]
    FollowUp --> WaitSign
    
    Signed --> |Yes| TriggerNotif[Trigger Notifications]
    
    TriggerNotif --> Slack[📢 Slack Notification<br/>to Operations Channel]
    TriggerNotif --> Push[📱 Push Notification<br/>to PM & Ops Team]
    TriggerNotif --> Email[📧 Email Notification<br/>with Signed Documents]
    
    Slack --> UpdateAll[Update All Records]
    Push --> UpdateAll
    Email --> UpdateAll
    
    UpdateAll --> Complete[✓ RF Process Complete]
    Complete --> NextSteps([Proceed to SPA])
    
    classDef financeStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef complianceStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    classDef gateStyle fill:#FFD700,stroke:#FF8C00,stroke-width:3px
    classDef successStyle fill:#98FB98,stroke:#006400,stroke-width:3px
    classDef blockStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    
    class FinanceTrack,F1,F2,F4,F6,F7 financeStyle
    class ComplianceTrack,C1,C2,C3,C6,C8,C9 complianceStyle
    class Gate,ValidateAgain,Unlock gateStyle
    class Complete,NextSteps successStyle
    class Lock,ShowMessage blockStyle
```

---

## Sales Offer - Discount Management Flow

```mermaid
flowchart TD
    Start([CIF Submitted]) --> InitialSO[Sales Offer Created]
    
    InitialSO --> SetDiscount[Set Initial Discount]
    SetDiscount --> SOApproval[Sales Offer Approval]
    SOApproval --> SOApproved{Approved?}
    
    SOApproved --> |Yes| UpdateStatus1[Status: Approved]
    SOApproved --> |No| UpdateStatus2[Status: Rejected]
    
    UpdateStatus2 --> Revise{Revise Offer?}
    Revise --> |Yes| SetDiscount
    Revise --> |No| EndReject([End: Deal Not Proceeding])
    
    UpdateStatus1 --> SendToCustomer[Send to Customer]
    SendToCustomer --> ShareRF[Share RF with Customer]
    
    ShareRF --> CustReview[Customer Reviews]
    CustReview --> CustDecision{Customer Decision}
    
    CustDecision --> |Accept| ProceedBooking([Proceed to Booking])
    CustDecision --> |Request More Discount| DiscountRequest[Customer Requests Additional Discount]
    
    DiscountRequest --> IMPORTANT[❗ IMPORTANT: Update SAME Sales Offer]
    IMPORTANT --> SameSO[Use Existing Sales Offer Record]
    
    SameSO --> UpdateDiscount[Update Discount Field]
    UpdateDiscount --> VersionControl[Increment Version Number]
    VersionControl --> AuditTrail[Create Audit Trail Entry]
    
    AuditTrail --> DiscountHistory[Add to Discount History]
    DiscountHistory --> UpdateStatus3[Status: Revised - Pending Approval]
    
    UpdateStatus3 --> NewApproval[Submit for Re-Approval]
    NewApproval --> ApprovalCheck{Approved?}
    
    ApprovalCheck --> |Yes| UpdateStatus4[Status: Approved - Revised]
    ApprovalCheck --> |No| UpdateStatus5[Status: Rejected]
    
    UpdateStatus5 --> Negotiate{Continue Negotiation?}
    Negotiate --> |Yes| DiscountRequest
    Negotiate --> |No| EndReject2([End: Deal Not Proceeding])
    
    UpdateStatus4 --> SendUpdated[Send UPDATED Version to Customer]
    SendUpdated --> SameRefNumber[Same Reference Number]
    SameRefNumber --> ClearVersion[Clear Version Indicator: REVISED]
    
    ClearVersion --> CustReview2[Customer Reviews Updated Offer]
    CustReview2 --> FinalDecision{Accept?}
    
    FinalDecision --> |Yes| ProceedBooking
    FinalDecision --> |No - Want More Discount| DiscountRequest
    FinalDecision --> |No - Reject Deal| EndReject3([End: Deal Not Proceeding])
    
    %% Show Wrong Way
    DiscountRequest -.->|❌ OLD WAY - DON'T DO THIS| CreateNewSO[Create NEW Sales Offer]
    CreateNewSO -.-> Confusion[Customer Confusion<br/>Multiple Reference Numbers<br/>Version Control Issues]
    Confusion -.-> Problems[❌ PROBLEMS]
    
    classDef correctStyle fill:#90EE90,stroke:#228B22,stroke-width:3px
    classDef wrongStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:3px,stroke-dasharray: 5 5
    classDef importantStyle fill:#FFD700,stroke:#FF8C00,stroke-width:3px
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    
    class IMPORTANT,SameSO,UpdateDiscount,VersionControl importantStyle
    class UpdateStatus1,UpdateStatus4,ProceedBooking correctStyle
    class CreateNewSO,Confusion,Problems,EndReject,EndReject2,EndReject3 wrongStyle
    class InitialSO,SendToCustomer,ShareRF,NewApproval processStyle
```

---

## System Integration Architecture

```mermaid
flowchart LR
    subgraph Salesforce[Salesforce Platform]
        EOI[(EOI Object)]
        Deal[(Deal Object)]
        Booking[(Booking Object)]
        SO[(Sales Offer Object)]
        
        PB[Process Builder / Flow]
        VR[Validation Rules]
        Apex[Apex Controllers]
    end
    
    subgraph External[External Systems]
        DocuSign[DocuSign API]
        Email[Email Service<br/>operations@obg.ae]
        Slack[Slack API]
        Push[Push Notification Service]
    end
    
    subgraph Users[User Groups]
        Cust[Customer]
        Agent[OBG Agent]
        Agency[External Agency]
        Ops[Operations Team]
        Finance[Finance Team]
        Compliance[Compliance Team]
        PM[Project Manager]
    end
    
    %% Salesforce Internal
    EOI --> PB
    Deal --> PB
    Booking --> PB
    SO --> PB
    
    PB --> VR
    VR --> Apex
    
    %% Salesforce to External
    Apex --> DocuSign
    Apex --> Email
    Apex --> Slack
    Apex --> Push
    
    %% External to Users
    DocuSign --> Cust
    DocuSign --> Ops
    Email --> Cust
    Email --> Agent
    Email --> Agency
    Email --> Ops
    Slack --> Ops
    Slack --> PM
    Push --> PM
    Push --> Ops
    
    %% User Actions Back
    Cust --> EOI
    Agent --> EOI
    Agency --> EOI
    Ops --> Booking
    Finance --> Booking
    Compliance --> Booking
    
    classDef salesforceStyle fill:#00A1E0,stroke:#0070D2,stroke-width:2px,color:#fff
    classDef externalStyle fill:#FF9500,stroke:#FF6B00,stroke-width:2px
    classDef userStyle fill:#34A853,stroke:#0F9D58,stroke-width:2px
    
    class EOI,Deal,Booking,SO,PB,VR,Apex salesforceStyle
    class DocuSign,Email,Slack,Push externalStyle
    class Cust,Agent,Agency,Ops,Finance,Compliance,PM userStyle
```

---

## How to Import into LucidChart

### Method 1: Direct Import
1. Go to LucidChart (https://www.lucidchart.com)
2. Create a new document
3. Click **Import** → **Import from Mermaid**
4. Copy and paste any of the diagrams above
5. Click **Import**
6. LucidChart will convert it to an editable diagram

### Method 2: Using Mermaid Live Editor
1. Go to https://mermaid.live
2. Paste any diagram code from above
3. Click **Export** → **PNG** or **SVG**
4. Import the image into LucidChart
5. Trace over it or use as reference

### Method 3: Manual Recreation
1. Use this document as a reference
2. Recreate the flow in LucidChart using their shapes
3. Follow the same structure and decision points
4. Apply colors as indicated in the class definitions

---

## Diagram Legend

### Colors and Meanings

- 🟢 **Green** - Approval/Success/Completion states
- 🔴 **Red** - Rejection/Cancellation/Error states
- 🟡 **Yellow/Gold** - Important decisions or gates
- 🔵 **Blue** - Process steps
- 🟣 **Purple** - Decision points
- 🟠 **Orange** - Approval processes

### Shape Meanings

- **Rectangle** - Process step
- **Diamond** - Decision point
- **Rounded Rectangle** - Start/End points
- **Parallelogram** - Input/Output
- **Cylinder** - Database/Object

---

## Editable Online Tools

1. **Mermaid Live Editor**: https://mermaid.live
2. **Draw.io / diagrams.net**: https://app.diagrams.net
3. **LucidChart**: https://www.lucidchart.com
4. **Figma**: https://www.figma.com (with Mermaid plugin)
5. **Excalidraw**: https://excalidraw.com

---

**Document Version:** 1.0  
**Created:** 2025-10-03  
**Format:** Mermaid Flowchart Syntax

