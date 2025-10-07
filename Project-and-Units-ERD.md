# OBG Real Estate - Data Model Entity Relationship Diagram

## Overview
This document contains the Entity Relationship Diagram (ERD) showing the main Salesforce objects and their relationships in the OBG Real Estate system.

---

## Complete Data Model - Entity Relationship Diagram

```mermaid
erDiagram
    Developer__c ||--o{ Project__c : "has"
    Project__c ||--o{ Tower__c : "has"
    Project__c ||--o{ Account_Master__c : "has"
    Tower__c ||--o{ Unit__c : "has"
    Tower__c ||--o{ Property_Media__c : "has"
    Unit__c ||--o{ EOI__c : "allocated"
    Unit__c ||--o{ Booking__c : "booked"
    EOI__c ||--o| Deal__c : "converts"
    Deal__c ||--o| Booking__c : "creates"
    Booking__c ||--o| Quotation__c : "has"
    Booking__c ||--o{ Payment_Transaction__c : "has"
    Account_Master__c ||--o{ Payment_Transaction__c : "receives"
    
    Developer__c {
        Id Id PK
        string Name
        string Developer_Id__c
        string RERA_Registration__c
        string Trade_License__c
        string Representative_Name__c
    }
    
    Project__c {
        Id Id PK
        string Name
        lookup Developer__c FK
        string Project_Code__c
        string Status__c
        string Property_Type__c
    }
    
    Tower__c {
        Id Id PK
        string Name
        lookup Project__c FK
        string Emirates__c
        date Completion_Date__c
        decimal No_of_Units__c
    }
    
    Account_Master__c {
        Id Id PK
        string Name
        lookup Project__c FK
        string Account_Number__c
        string Account_Type__c
        string Bank_Name__c
        string IBAN__c
    }
    
    Unit__c {
        Id Id PK
        string Name
        lookup Tower__c FK
        string Unit_Status__c
        string Unit_Type__c
        decimal Purchase_Price__c
    }
    
    Property_Media__c {
        Id Id PK
        string Name
        lookup Project_Tower__c FK
        string Document_url__c
        string Picture_type__c
        decimal Image_Order__c
    }
    
    EOI__c {
        Id Id PK
        string Name
        lookup Project_of_Interest__c FK
        lookup Allocated_Unit__c FK
        string Status__c
        string Type__c
        decimal Deposit_Amount__c
    }
    
    Deal__c {
        Id Id PK
        string Name
        lookup Agent_1__c FK
        date Deal_Agreed_Date__c
        decimal Total_Commissions__c
        string Status__c
    }
    
    Booking__c {
        Id Id PK
        string Name
        lookup Unit__c FK
        lookup Project__c FK
        string Status__c
        string Stage_of_Booking__c
        decimal Purchase_Price_Inc_VAT__c
    }
    
    Quotation__c {
        Id Id PK
        string Name
        lookup Unit__c FK
        decimal Actual_Purchase_Price__c
        decimal Total_Discount__c
        string Status__c
    }
    
    Payment_Transaction__c {
        Id Id PK
        string Name
        lookup Booking__c FK
        lookup Account_Master__c FK
        decimal Amount__c
        string Mode__c
        string Status__c
    }
```

---

## Object Relationships Summary

### Core Hierarchy
```
Developer__c
    └── Project__c
            ├── Tower__c
            │     └── Unit__c
            ├── Floor__c
            │     └── Unit__c
            └── Account_Master__c
```

### Sales Flow
```
EOI__c (Expression of Interest)
    └── Unit__c (Allocated)
          └── Deal__c
                └── Booking__c
                      └── Payment_Transaction__c
```

### Media & Assets
```
Tower__c / Unit__c
    └── Property_Media__c (Images, Documents, Floor Plans)
```

---

## Key Relationships Explained

### 1. **Developer → Project → Tower → Unit**
- **Developer__c** creates multiple **Project__c** records
- Each **Project__c** can have multiple **Tower__c** (buildings/phases)
- Each **Tower__c** contains multiple **Unit__c** (apartments/properties)

### 2. **Project → Floor → Unit**
- **Project__c** has multiple **Floor__c** records
- Each **Floor__c** contains multiple **Unit__c**
- Units are linked to both Tower and Floor

### 3. **EOI → Deal → Booking**
- **EOI__c** (Expression of Interest) is the initial customer interest
- Once approved and unit allocated, converts to **Deal__c**
- **Deal__c** progresses to **Booking__c** after agreements
- **Booking__c** tracks RF (Reservation Form) and SPA (Sale Purchase Agreement)

### 4. **Account Master → Payments**
- **Account_Master__c** stores bank account details per project
- **Payment_Transaction__c** records all payments linked to bookings
- Payments are allocated to specific account masters

### 5. **Property Media**
- **Property_Media__c** stores images, documents, floor plans
- Linked to **Tower__c** for project-level media
- Can also link to specific units

---

## Field Descriptions by Object

### Developer__c (Master Developer Information)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Developer company name |
| Developer_Id__c | String | Unique developer identifier |
| Developer_RERA_Registration_Number__c | String | RERA registration number |
| Developer_Trade_License__c | String | Trade license number |
| Developer_Representative_Name__c | String | Primary contact person |
| Signining_Authority_Email__c | String | Email for document signing |
| Address__c | String | Developer office address |
| Master_Community_Developer__c | Boolean | Is master community developer |

### Project__c (Real Estate Projects)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Project name |
| Developer__c | Lookup | Link to Developer |
| Project_Code__c | String | Unique project code |
| Status__c | Picklist | Project status |
| Project_Stage__c | Picklist | Current stage (Planning, Construction, etc.) |
| Property_Type__c | Picklist | Residential/Commercial/Mixed |
| City__c | String | Project city |
| Master_Community__c | String | Community name |
| Max_Budget__c | Currency | Maximum unit price |
| Min_Budget__c | Currency | Minimum unit price |

### Tower__c (Buildings/Phases)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Tower/Building name |
| Project__c | Lookup | Link to Project |
| Project_Type__c | Picklist | Type of project |
| Emirates__c | Picklist | Dubai, Abu Dhabi, etc. |
| Location__c | String | Specific location |
| City__c | String | City name |
| Completion_Date__c | Date | Expected completion |
| No_of_Floors__c | Number | Total floors |
| No_of_Units__c | Number | Total units |
| Minimum_EOI_Amount__c | Currency | Minimum EOI deposit |

### Floor__c (Floor Information)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Floor identifier |
| Project__c | Lookup | Link to Project |
| Floor_Number__c | String | Floor number |
| Floor_Status__c | Picklist | Status of floor |
| No_of_Units__c | Number | Units on this floor |
| Area_Unit_SqFt__c | Number | Total area in sq ft |
| Area_Unit_SqM__c | Number | Total area in sq meters |
| Total_Floor_BUA_SqFt__c | Number | Built-up area |

### Unit__c (Individual Properties)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Unit number |
| Tower__c | Lookup | Link to Tower |
| Project__c | Lookup | Link to Project |
| Floor__c | Lookup | Link to Floor |
| Unit_Status__c | Picklist | Available, Reserved, Sold, etc. |
| Unit_Type__c | Picklist | Studio, 1BR, 2BR, etc. |
| Unit_Type_Code__c | String | Unit type code |
| Purchase_Price__c | Currency | Unit price |
| Total_Chargeable_area_Sq_ft__c | Number | Chargeable area |
| Saleable_Area_Sq_ft__c | Number | Saleable area |

### Account_Master__c (Bank Accounts)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Account name |
| Project__c | Lookup | Link to Project |
| Account_Number__c | String | Bank account number |
| Account_Type__c | Picklist | Escrow, Current, etc. |
| Bank_Name__c | String | Bank name |
| IBAN__c | String | IBAN number |
| SWIFT__c | String | SWIFT code |
| Account_Currency__c | Picklist | AED, USD, etc. |
| Bank_Branch_Address__c | String | Branch address |
| Primary_Account__c | Boolean | Is primary account |

### Property_Media__c (Media Files)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Media name |
| Project_Tower__c | Lookup | Link to Tower |
| Document_Name__c | String | File name |
| Document_url__c | URL | File URL |
| Picture_type__c | Picklist | Image, Video, Document, Floor Plan |
| Image_Order__c | Number | Display order |
| Is_External__c | Boolean | For external use |
| Is_Internal__c | Boolean | For internal use |
| IsWatermarkImage__c | Boolean | Has watermark |
| Listing_Ref_No__c | String | Listing reference |

### EOI__c (Expression of Interest)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | EOI number |
| Project_of_Interest__c | Lookup | Link to Project |
| Allocated_Unit__c | Lookup | Link to Unit (when allocated) |
| OBG_Agent__c | Lookup | Link to OBG Agent |
| Status__c | Picklist | Pending, Approved, Rejected |
| Type__c | Picklist | Direct, Agency |
| Buyer_type__c | Picklist | Individual, Corporate |
| Main_Buyer__c | String | Buyer name |
| Deposit_Amount__c | Currency | EOI deposit |
| Payment_Type__c | Picklist | Cash, Cheque, Transfer |
| Preference__c | Text | Unit preferences |

### Deal__c (Sales Deals)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Deal number |
| Listings__c | Lookup | Link to Listing |
| Lead__c | Lookup | Link to Lead |
| Offer__c | Lookup | Link to Offer |
| Agent_1__c | Lookup | Primary agent |
| Agent_2__c | Lookup | Secondary agent |
| Deal_Agreed_Date__c | Date | Agreement date |
| Total_Commissions_Amount__c | Currency | Total commission |
| Status_Developer_Deal__c | Picklist | Deal status |
| New_Listing_is_Created__c | Boolean | Listing created flag |
| Deal_Submitted_To_Board_Date__c | Date | Board submission date |

### Booking__c (Property Bookings)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Booking number |
| Unit__c | Lookup | Link to Unit |
| Tower__c | Lookup | Link to Tower |
| Project__c | Lookup | Link to Project |
| Quotation__c | Lookup | Link to Quotation |
| Opportunity__c | Lookup | Link to Opportunity |
| Status__c | Picklist | Booking status |
| Stage_of_Booking__c | Picklist | Current stage |
| Purchase_Price_Inc_VAT__c | Currency | Price with VAT |
| RF_Sent_to_Developer_Date__c | Date | RF sent date |
| RF_Received_from_Developer_Date__c | Date | RF received date |
| SPA_Sent_to_Client_Date__c | Date | SPA sent to client |
| SPA_Sent_to_Developer_Date__c | Date | SPA sent to developer |
| SPA_Received_from_Developer_Date__c | Date | SPA received date |
| SPA_Status__c | Picklist | SPA status |

### Quotation__c (Sales Offers)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Quotation number |
| Reservation__c | Lookup | Link to Reservation/EOI |
| Unit__c | Lookup | Link to Unit |
| Tower__c | Lookup | Link to Tower |
| Project__c | Lookup | Link to Project |
| Actual_Purchase_Price__c | Currency | Final price |
| Total_Discount__c | Currency | Total discount |
| Status__c | Picklist | Quote status |
| Quotation_Date__c | Date | Quote date |
| VAT_Amount__c | Currency | VAT amount |
| Total_Amount__c | Currency | Total amount |

### Payment_Transaction__c (Payments/Receipts)
| Field | Type | Description |
|-------|------|-------------|
| Name | String | Receipt number |
| Booking__c | Lookup | Link to Booking |
| Account_Master__c | Lookup | Link to Account |
| Amount__c | Currency | Payment amount |
| Mode__c | Picklist | Cash, Cheque, Transfer |
| Receipt_Date__c | Date | Payment date |
| Status__c | Picklist | Cleared, Pending, Bounced |
| Amount_Towards__c | Picklist | Installment, Admin, DLD, etc. |
| Paid_Amount__c | Currency | Amount paid |
| Remaining_Amount__c | Currency | Balance amount |
| Payment_Towards__c | String | Payment description |

---

## Data Flow Diagrams

### EOI to Booking Flow

```mermaid
flowchart LR
    A[Customer Interest] --> B[EOI Created]
    B --> C{Approval Process}
    C -->|Approved| D[Unit Allocated]
    C -->|Rejected| E[EOI Rejected]
    D --> F[Deal Created]
    F --> G[Quotation Generated]
    G --> H[CIF Sent]
    H --> I[Booking Created]
    I --> J[RF Process]
    J --> K[SPA Process]
    K --> L[Payment Transactions]
    L --> M[Unit Handover]
    
    style B fill:#E6F3FF
    style D fill:#FFF4E6
    style I fill:#E6FFE6
    style M fill:#90EE90
```

### Payment Flow

```mermaid
flowchart TB
    A[Booking Created] --> B[Payment Plan Generated]
    B --> C[Invoices Created]
    C --> D[Customer Makes Payment]
    D --> E[Payment Transaction Recorded]
    E --> F[Allocated to Account Master]
    F --> G{Payment Type}
    G -->|Installment| H[Escrow Account]
    G -->|Admin/DLD| I[Current Account]
    H --> J[Track Payment Status]
    I --> J
    J --> K[Update Booking Status]
    
    style E fill:#E6E6FA
    style H fill:#FFE5B4
    style I fill:#FFE5B4
```

---

## Integration Points

### External Systems
- **DocuSign**: For RF and SPA document signing
- **Property Finder**: Property listing integration
- **Payment Gateways**: Online payment processing
- **Slack**: Team notifications
- **Email Service**: operations@obg.ae for centralized communication

### Key Processes
1. **EOI Submission**: Customer submits interest with payment
2. **Approval Workflow**: Finance → Operations → PM (if needed)
3. **Unit Allocation**: Assign available unit to approved EOI
4. **Deal Creation**: Convert EOI to Deal with quotation
5. **Booking Process**: Create booking, generate RF, process SPA
6. **Payment Tracking**: Record all transactions, track status
7. **Document Management**: Store and track all property media

---

**Document Version:** 1.0  
**Created:** 2025-10-07  
