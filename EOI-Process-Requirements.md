# **EOI & CIF Process Requirements**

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

✅ This version is **well-structured, grouped by EOI & CIF**, and easy to understand.

Would you like me to also create a **visual flow diagram** (Mermaid or Lucidchart style) for the EOI process (submission → approvals → unit allocation) so your team can see the process flow at a glance?