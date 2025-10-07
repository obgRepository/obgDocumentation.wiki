# OBG Real Estate - Project Launch Readiness Flow

**Document Version:** 1.0  
**Created:** 2025-10-07  



## Project Launch Readiness - Data Flow Diagram 1

```mermaid
flowchart LR
    Start([<b>New Project<br/>Launch</b>]) --> ProjectSetup
    
    subgraph ProjectSetup[<b>1. PROJECT SETUP</b>]
        direction TB
        PD[<b>Project Details</b><br/>━━━━━━━━━━━━━━━<br/>• Project Name & Code<br/>• Developer Information<br/>• Location & Emirates<br/>• Property Type<br/>• Completion Date<br/>• Master Community<br/>• Project Stage/Status]
        
        PI[<b>Project Images</b><br/>━━━━━━━━━━━━━━━<br/>• Master Plan<br/>• Exterior Views<br/>• Amenities Photos<br/>• Location Map<br/>• Aerial Views<br/>• 360° Virtual Tours]
        
        PD --> PI
    end
    
    ProjectSetup --> InventorySetup
    
    subgraph InventorySetup[<b>2. INVENTORY SETUP</b>]
        direction TB
        TD[<b>Tower/Building Details</b><br/>━━━━━━━━━━━━━━━<br/>• Tower Name & Number<br/>• Total Floors<br/>• Total Units<br/>• Minimum EOI Amount<br/>• Handover Date]
        
        UD[<b>Unit Details</b><br/>━━━━━━━━━━━━━━━<br/>• Unit Numbers<br/>• Unit Types 1BR, 2BR, 3BR<br/>• Purchase Prices<br/>• Saleable Area Sq.Ft/Sq.M<br/>• View Type Sea/City/Garden<br/>• Floor Level<br/>• Unit Status Available]
        
        TD --> UD
    end
    
    InventorySetup --> MarketingSetup
    
    subgraph MarketingSetup[<b>3. MARKETING COLLATERAL</b>]
        direction TB
        BR[<b>Brochures & Documents</b><br/>━━━━━━━━━━━━━━━<br/>• Project Brochure PDF<br/>• Unit Type Brochures<br/>• Fact Sheet<br/>• Feature List<br/>• Terms & Conditions]
        
        FP[<b>Floor Plans & Images</b><br/>━━━━━━━━━━━━━━━<br/>• Floor Plans per Unit Type<br/>• 3D Renders<br/>• Interior Design Images<br/>• Lifestyle Images<br/>• Watermarked Images]
        
        ET[<b>Email Templates</b><br/>━━━━━━━━━━━━━━━<br/>• Project Specific Header<br/>• Project Specific Footer<br/>• Email Signature<br/>• Logo & Brand Assets<br/>• Custom Email Content]
        
        BR --> FP
        FP --> ET
    end
    
    MarketingSetup --> FinancialSetup
    
    subgraph FinancialSetup[<b>4. FINANCIAL SETUP</b>]
        direction TB
        PP[<b>Default Payment Plan</b><br/>━━━━━━━━━━━━━━━<br/>• Payment Milestones<br/>• Percentage Breakdown<br/>• Due Dates/Triggers<br/>• DLD Fees Structure<br/>• Oqood Fees<br/>• Admin Fees]
        
        BA[<b>Bank Accounts</b><br/>━━━━━━━━━━━━━━━<br/>• Escrow Account Details<br/>• Corporate Account Details<br/>• Account Numbers & IBAN<br/>• Bank Name & Branch<br/>• SWIFT Code<br/>• Account Currency]
        
        PP --> BA
    end
    
    FinancialSetup --> LegalSetup
    
    subgraph LegalSetup[<b>5. LEGAL DOCUMENTS</b>]
        direction TB
        RF[<b>Reservation Form RF</b><br/>━━━━━━━━━━━━━━━<br/>• Project Specific RF Template<br/>• Terms & Conditions<br/>• Payment Schedule<br/>• Cancellation Policy<br/>• Developer Details<br/>• DocuSign Integration]
        
        SPA[<b>Sale & Purchase Agreement</b><br/>━━━━━━━━━━━━━━━<br/>• Project Specific SPA Template<br/>• Legal Terms & Clauses<br/>• Unit Specifications<br/>• Handover Terms<br/>• Developer Obligations<br/>• DocuSign Integration]
        
        OD[<b>Other Documents</b><br/>━━━━━━━━━━━━━━━<br/>• EOI Form Template<br/>• CIF Form Template<br/>• Undertaking Letter<br/>• NOC Templates<br/>• Cancellation Forms]
        
        RF --> SPA
        SPA --> OD
    end
    
    LegalSetup --> ValidationGate
    
    ValidationGate{<b>All Prerequisites<br/>Complete?</b>}
    
    ValidationGate -->|No| Incomplete[<b>Missing Items</b><br/>━━━━━━━━━━━━━━━<br/>Review & Complete<br/>Missing Components]
    
    Incomplete -.->|Return| Start
    
    ValidationGate -->|Yes| LaunchReady
    
    LaunchReady([<b>✓ PROJECT READY<br/>FOR LAUNCH</b>])
    
    LaunchReady --> Operations
    
    subgraph Operations[<b>6. GO-LIVE OPERATIONS</b>]
        direction TB
        EOI[<b>Generate EOI Links</b>]
        INV[<b>Activate Inventory</b>]
        SALES[<b>Enable Sales Team</b>]
        
        EOI --> INV
        INV --> SALES
    end
    
    style Start fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
    style LaunchReady fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
    style ValidationGate fill:#FF9800,stroke:#F57C00,stroke-width:3px,color:#fff
    style Incomplete fill:#F44336,stroke:#C62828,stroke-width:3px,color:#fff
    style ProjectSetup fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style InventorySetup fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style MarketingSetup fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    style FinancialSetup fill:#E8F5E9,stroke:#388E3C,stroke-width:2px
    style LegalSetup fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Operations fill:#E0F2F1,stroke:#00796B,stroke-width:2px
```

---

## Project Launch Readiness - Data Flow Diagram 2

```mermaid
flowchart LR
    Start([<b>START</b>]) --> P1
    
    P1[<b>1. PROJECT</b><br/>• Name & Code<br/>• Developer<br/>• Location<br/>• Images] --> P2
    
    P2[<b>2. INVENTORY</b><br/>• Towers/Buildings<br/>• Units & Types<br/>• Prices & Areas<br/>• Views] --> P3
    
    P3[<b>3. MARKETING</b><br/>• Brochures<br/>• Floor Plans<br/>• Email Templates<br/>• Brand Assets] --> P4
    
    P4[<b>4. FINANCIAL</b><br/>• Payment Plan<br/>• Escrow Account<br/>• Corporate Account<br/>• Fee Structure] --> P5
    
    P5[<b>5. LEGAL DOCS</b><br/>• RF Template<br/>• SPA Template<br/>• EOI & CIF Forms<br/>• DocuSign Setup] --> Gate
    
    Gate{<b>Complete?</b>} -->|Yes| Ready
    Gate -->|No| P1
    
    Ready([<b>✓ LAUNCH</b>]) --> Ops
    
    Ops[<b>6. GO-LIVE</b><br/>• Generate EOI<br/>• Activate Units<br/>• Enable Sales]
    
    style Start fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
    style Ready fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
    style Gate fill:#FF9800,stroke:#F57C00,stroke-width:3px,color:#fff
    style P1 fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style P2 fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    style P3 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    style P4 fill:#E8F5E9,stroke:#388E3C,stroke-width:2px
    style P5 fill:#FCE4EC,stroke:#C2185B,stroke-width:2px
    style Ops fill:#E0F2F1,stroke:#00796B,stroke-width:2px
```

---







## Checklist Summary

### 1. Project Setup ✓
- [ ] Project details entered in system
- [ ] Developer information linked
- [ ] Project images uploaded
- [ ] Location and property type configured

### 2. Inventory Setup ✓
- [ ] Tower/Building created
- [ ] All units created with details
- [ ] Unit types configured (1BR, 2BR, 3BR, etc.)
- [ ] Prices and areas entered
- [ ] Views assigned to units

### 3. Marketing Collateral ✓
- [ ] Project brochure uploaded
- [ ] Floor plans for all unit types
- [ ] Marketing images uploaded
- [ ] Email header/footer designed
- [ ] Project-specific email template created

### 4. Financial Setup ✓
- [ ] Default payment plan configured
- [ ] Escrow account details entered
- [ ] Corporate account details entered
- [ ] DLD and Oqood fee structure set

### 5. Legal Documents ✓
- [ ] RF template customized for project
- [ ] SPA template customized for project
- [ ] EOI form template ready
- [ ] CIF form template ready
- [ ] All templates integrated with DocuSign

### 6. Go-Live Operations ✓
- [ ] EOI link generation enabled
- [ ] Inventory activated for allocation
- [ ] Sales team access granted
- [ ] Operations team trained

---

## Key Dependencies

| Component | Depends On | Impact |
|-----------|-----------|--------|
| Unit Details | Tower/Building Setup | Cannot create units without tower |
| Payment Plan | Unit Prices | Payment milestones based on prices |
| RF Template | Payment Plan + Bank Accounts | RF includes payment schedule and bank details |
| SPA Template | RF Template + Unit Specs | SPA references RF and unit specifications |
| EOI Generation | All Above | EOI requires complete project setup |

---

## Document Control

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-10-07 | Initial creation | System |

