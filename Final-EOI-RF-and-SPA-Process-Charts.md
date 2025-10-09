# EOI , RF and SPA Process - Flowcharts

## Overview
This document contains high-level, executive summary flowcharts for management meetings. Detailed technical specifications are available in the comprehensive documentation files.

---

## 1. EOI Process - Project Pre Launch Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'1.3rem', 'fontFamily': 'Arial, sans-serif'}, 'flowchart': {'nodeSpacing': 80, 'rankSpacing': 120, 'curve': 'basis', 'useMaxWidth': true, 'htmlLabels': true, 'padding': 15}}}%%
flowchart LR
    Start([<b>Generate<br/>EOI Link</b>])
    
    Start --> |1| Opt1[<b>Type of EOI Links</b><br/><b>1. Project Specific<br/>2. Agent Specific<br/>3. Company Level</b>]

    Opt1 --> Fill[<b>Customer Fills Form<br/>and submits Payment<br/>details & Documents</b>]
   
    Fill --> NotifyAll[<b>Notify All</b><br/>1. Customer<br/>2. Ext Agency<br/>3. Project Manager<br/>4. OBG Agent]

    Fill --> Approval[<b>3-Tier Approval</b><br/>✓ Finance For Payment<br/>✓ Operations for Customer<br/>details & docs<br/>✓ Project Manager<br/>if payment < EOI amount]

    
    Approval -->  ReadyStatus[<b>Status:<br/>Ready for<br/>Allocation</b>]
    
    ReadyStatus --> Actions{<b>Select<br/>Action</b>}
    
    %% AML Notification Block (Side Reference)
    AMLNotifyBlock[<b>📧 AML Notification</b><br/>Automatic Email to AML<br/>with buyer details &<br/>Passport to initiate Screening]
    
    %% AML Notification Connection (Dotted line to show it's a side process)
    ReadyStatus -.-> AMLNotifyBlock
    
    Actions --> |1| AllocatePath[<b>Allocate<br/>Unit</b>]
    Actions --> |2| CancelPath[<b>Cancel<br/>EOI</b>]
    Actions --> |3| HoldPath[<b>Allocate for<br/>Next Phase</b>]
    
    AllocatePath --> DiscountCheck{<b>Discount<br/>During<br/>Allocation?</b>}
    
    DiscountCheck --> |No Discount| Action1[<b>Create Deal<br/>Create Sales Offer<br/>Send CIF</b>]
    
    DiscountCheck --> |Discount > 0| DiscountApproval{<b>Authorized<br/>Approval ℹ️</b>}
    DiscountApproval --> |Rejected| RejectionOptions[<b>⚠️ Discount Rejected</b><br/>• No Deal<br/>• Discount Negotiation<br/>• Deal Accepted<br/>without Discount]
    DiscountApproval --> |Approved| ApplyDiscount[<b>Apply Discount<br/>on Unit</b>]
    ApplyDiscount --> Action1
    
    Action1 --> End1([<b>End</b>])
    CancelPath --> Action2[<b>Fill Cancellation<br/>Form</b>]
    Action2 --> InitiateRefund[<b>Finance to Initiate<br/>Refund</b>]
    InitiateRefund --> End2([<b>End</b>])
    
    HoldPath --> Action3[<b>Hold for<br/>Next Phase</b>]
    
    %% Notification Block (Side Reference)
    NotifyBlock[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    
    %% Notification Connections (Dotted lines to show it's a side process)
    Action2 -.-> NotifyBlock
    Action3 -.-> NotifyBlock
  
    
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:3px
    classDef approvalStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:3px
    classDef actionStyle fill:#90EE90,stroke:#228B22,stroke-width:3px
    classDef rejectStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:3px
    classDef notifyStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px,stroke-dasharray: 5 5
    classDef statusStyle fill:#98FB98,stroke:#228B22,stroke-width:3px
    classDef optionsStyle fill:#FFF8DC,stroke:#DAA520,stroke-width:3px
    
    class Fill,Opt1,AllocatePath,CancelPath,HoldPath,Action2,Action3,ApplyDiscount,InitiateRefund processStyle
    class Approval,Actions,DiscountCheck,DiscountApproval approvalStyle
    class Action1,ReadyStatus actionStyle
    class End1,End2,End3 rejectStyle
    class NotifyBlock,AMLNotifyBlock,NotifyAll notifyStyle
    class RejectionOptions optionsStyle
```

<div align="right">
<small style="font-size: 0.5rem;">

**📊 Flowchart Legend**
| Shape | Meaning |
|-------|---------|
| 🔵 **Stadium** | **Start/End Point** |
| 🟦 **Rectangle** | **Process/Action** |
| 🔶 **Diamond** | **Decision Point** |
| ➡️ **Arrow** | **Flow Direction** |
| 🏷️ **Label** | **Condition/Choice** |

</small>
</div>

---

### 📋 **Department Sign-Off & Approval**

<table style="width: 100%; display: inline-table; min-width: 1400px; border-collapse: collapse; border: 2px solid #333; table-layout: fixed; margin: 0; padding: 0;">
<tr style="background-color: #f0f0f0;">
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👨‍💼 **General Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👔 **COO**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🏗️ **Project Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">⚙️ **Operations**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">💰 **Finance**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🔍 **AML**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">📋 **Ownership & Execution**</th>
</tr>
<tr style="height: 150px;">
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
</tr>
</table>

<div style="margin: 10px 0; padding: 8px; background-color: #f0f8ff; border-left: 4px solid #007acc; font-size: 0.9rem;">
<strong>ℹ️ Note:</strong> As per Internal Approval Matrix for the project
</div>

---

## 2. CIF to RF Process Flow (On Post Launc)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'1.3rem', 'fontFamily': 'Arial, sans-serif', 'primaryColor': '#ffffff', 'primaryTextColor': '#000000'}, 'flowchart': {'nodeSpacing': 90, 'rankSpacing': 130, 'curve': 'basis', 'useMaxWidth': true, 'htmlLabels': true, 'padding': 15}}}%%
flowchart LR
    Start([CIF Link Sent<br/>with Pre-Populated info]) --> Fill[Customer<br/>Submits CIF Form]
    Fill --> Gate1{✓ Operations<br/>Verifies details}
    Gate1 --> Booking[Create<br/>Booking]
   
    Booking --> RF1[<b>RF Sent to:</b><br/>• Customer<br/>• OBG Agent<br/>• Ext Agency]
    RF1 --> Gate2{<b>✓ Compliance</b><br/>AML Check<br/><b>✓ Finance</b><br/>Payment Check}
    Gate2 --> RF2[<b>RF Sent to</b><br/><b>Developer</b>]
    
    RF2 --> RFReceived[<b>Signed RF<br/>Received</b>]
    RFReceived --> SPAStart[SPA Process]
    
    %% Notification Blocks (Side References)
    NotifyBlock1[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
  
    
    NotifyBlock3[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]

    
    NotifyBlock5[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    
    NotifyBlock6[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    
    %% Notification Connections (Dotted lines to show they're side processes)
    Start -.-> NotifyBlock1
    Fill -.-> NotifyBlock1
    Booking -.-> NotifyBlock3
    RF1 -.-> NotifyBlock3
    RF2 -.-> NotifyBlock5
    RFReceived -.-> NotifyBlock6
 
    
    classDef trackStyle fill:#E6E6FA,stroke:#9370DB,stroke-width:2px
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:2px
    classDef gateStyle fill:#FFD700,stroke:#FF8C00,stroke-width:3px
    classDef successStyle fill:#90EE90,stroke:#228B22,stroke-width:2px
    classDef warningStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:2px
    classDef notifyStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px,stroke-dasharray: 5 5
    
    class RF1,RF2 trackStyle
    class Fill,Booking,RFReceived,SPAStart processStyle
    class Gate1,Gate2 gateStyle
    class Start successStyle
    class Complete,End successStyle
    class Pending warningStyle
    class NotifyBlock1,NotifyBlock3,NotifyBlock5,NotifyBlock6 notifyStyle
```

<div align="right">
<small style="font-size: 0.5rem;">

**📊 Flowchart Legend**
| Shape | Meaning |
|-------|---------|
| 🔵 **Stadium** | **Start/End Point** |
| 🟦 **Rectangle** | **Process/Action** |
| 🔶 **Diamond** | **Decision Point** |
| ➡️ **Arrow** | **Flow Direction** |
| 🏷️ **Label** | **Condition/Choice** |

</small>
</div>

---

### 📋 **Department Sign-Off & Approval**

<table style="width: 100%; display: inline-table; min-width: 1400px; border-collapse: collapse; border: 2px solid #333; table-layout: fixed; margin: 0; padding: 0;">
<tr style="background-color: #f0f0f0;">
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👨‍💼 **General Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👔 **COO**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🏗️ **Project Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">⚙️ **Operations**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">💰 **Finance**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🔍 **AML**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">📋 **Ownership & Execution**</th>
</tr>
<tr style="height: 150px;">
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
</tr>
</table>

---

## 3. SPA Process Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'1.3rem', 'fontFamily': 'Arial, sans-serif'}, 'flowchart': {'nodeSpacing': 80, 'rankSpacing': 120, 'curve': 'basis', 'useMaxWidth': true, 'htmlLabels': true, 'padding': 15}}}%%
flowchart LR
    Start([SPA Process]) --> SPA1[SPA Sent to Customer<br/>Soft or Hard Copy<br/>for Signing <br/> & Payment]
    SPA1 --> SPA2[Signed SPA Received<br/>from Customer]
    SPA2 --> SPA3[Finance Confirms<br/>Payment Clearance]
    SPA3 --> SPA4[SPA Sent to<br/>Developer for Signing]
    SPA4 --> SPA5[Signed SPA Received<br/>from Developer]
    SPA5 --> SPA6[Commission Received<br/>& Updated by <br/>Finance]
    SPA6 --> SPA7[Commission Paid]
    
    SPA7 --> End([End])
    
    %% Notification Blocks (Side References)
    NotifyBlock1[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    NotifyBlock2[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    NotifyBlock3[<b>📧 Notify All</b><br/>• Customer<br/>• Ext Agency<br/>• Project Manager<br/>• OBG Agent]
    
    %% Notification Connections (Dotted lines to show they're side processes)
    SPA1 -.-> NotifyBlock1
    SPA2 -.-> NotifyBlock1
    SPA4 -.-> NotifyBlock2
    SPA5 -.-> NotifyBlock3
    
    classDef processStyle fill:#87CEEB,stroke:#4682B4,stroke-width:3px
    classDef approvalStyle fill:#FFE5B4,stroke:#FF8C00,stroke-width:3px
    classDef actionStyle fill:#90EE90,stroke:#228B22,stroke-width:3px
    classDef rejectStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:3px
    classDef notifyStyle fill:#FFB6C1,stroke:#DC143C,stroke-width:2px,stroke-dasharray: 5 5
    classDef statusStyle fill:#98FB98,stroke:#228B22,stroke-width:3px
    classDef optionsStyle fill:#FFF8DC,stroke:#DAA520,stroke-width:3px
    
    class SPA1,SPA2,SPA3,SPA4,SPA5,SPA6,SPA7 processStyle
    class Start actionStyle
    class End actionStyle
    class NotifyBlock1,NotifyBlock2,NotifyBlock3 notifyStyle
```

<div align="right">
<small style="font-size: 0.5rem;">

**📊 Flowchart Legend**
| Shape | Meaning |
|-------|---------|
| 🔵 **Stadium** | **Start/End Point** |
| 🟦 **Rectangle** | **Process/Action** |
| 🔶 **Diamond** | **Decision Point** |
| ➡️ **Arrow** | **Flow Direction** |
| 🏷️ **Label** | **Condition/Choice** |

</small>
</div>

---

### 📋 **Department Sign-Off & Approval**

<table style="width: 100%; display: inline-table; min-width: 1400px; border-collapse: collapse; border: 2px solid #333; table-layout: fixed; margin: 0; padding: 0;">
<tr style="background-color: #f0f0f0;">
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👨‍💼 **General Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">👔 **COO**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🏗️ **Project Manager**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">⚙️ **Operations**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">💰 **Finance**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">🔍 **AML**</th>
<th style="border: 1px solid #333; padding: 12px; text-align: center; width: 14.28%; font-size: 14px;">📋 **Ownership & Execution**</th>
</tr>
<tr style="height: 150px;">
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
<td style="border: 1px solid #333; padding: 20px; vertical-align: top; width: 14.28%;">
<strong>Name:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Date:</strong><br/>
<div style="border-bottom: 2px solid #666; height: 30px; margin: 8px 0; width: 100%;"></div>
<strong>Signature:</strong><br/>
<div style="border: 2px solid #666; height: 50px; margin: 8px 0; width: 100%;"></div>
</td>
</tr>
</table>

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

<div style="margin: 20px 0; padding: 15px; background-color: #f8f9fa; border: 2px solid #007acc; border-radius: 8px; text-align: center;">
<strong style="font-size: 1.1rem; color: #007acc;">📊 After all steps we should be able to generate an EOI report which is currently used by Sabha in Google sheet</strong>
</div>

---

